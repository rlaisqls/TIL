Atlantis는 Pull Request 댓글로 Terraform과 OpenTofu의 `plan`·`apply`를 실행하고 결과를 다시 PR 댓글로 남기는 셀프 호스팅 서버이다. GitHub, GitLab, Gitea, Bitbucket, Azure DevOps의 webhook을 받아 동작한다. 2024-06-18에 CNCF Sandbox 프로젝트가 됐다([CNCF](https://www.cncf.io/projects/atlantis/)). 아래 설명은 v0.50.0 문서 기준이다.

## 배경

Terraform을 여러 사람이 각자 노트북에서 `apply`하면 세 가지 문제가 생긴다. 리뷰한 코드와 실제로 apply한 코드가 같다는 보장이 없고, apply한 사람 모두가 production 자격 증명을 가져야 하고, 누가 언제 무엇을 바꿨는지가 터미널 밖에 남지 않는다.

Atlantis는 실행을 서버 한 곳으로 모은다. 자격 증명은 Atlantis 서버만 갖고, 사람은 PR에 `atlantis plan`, `atlantis apply` 같은 댓글을 단다. plan 결과가 PR 댓글로 붙으므로 리뷰어는 코드 diff와 함께 실제 인프라에 생길 변경을 본다. apply 결과도 PR에 남아서 PR이 곧 변경 기록이 된다. Atlantis가 대신 실행하는 `plan`과 `apply` 자체의 동작은 [Terraform](./Terraform.md) 노트에 정리돼 있다.

## 동작 방식

1. PR이 열리거나 새 커밋이 올라오면 Atlantis가 바뀐 파일이 있는 디렉터리를 찾아 자동으로 `plan`을 실행한다([Autoplanning](https://www.runatlantis.io/docs/autoplanning)). 저장소 최상위 `modules/` 아래만 바뀌면 어느 프로젝트를 plan할지 알 수 없어서 건너뛴다. 이때는 `atlantis.yaml`의 `when_modified`로 의존 관계를 적어 준다.
2. plan 결과를 PR 댓글로 달고, 그 디렉터리와 workspace에 잠금을 건다.
3. 리뷰어가 plan을 보고 PR을 승인한다.
4. 누군가 `atlantis apply` 댓글을 달면 Atlantis가 apply 조건(`apply_requirements`)을 확인한 뒤 저장해 둔 plan을 apply한다.
5. PR을 merge하거나 닫으면 잠금이 풀린다. `automerge`를 켜면 모든 plan이 apply된 뒤 Atlantis가 직접 merge한다([Automerging](https://www.runatlantis.io/docs/automerging)).

apply 조건은 서버 쪽 `repos.yaml`이나 저장소의 `atlantis.yaml`에 적는다. 아래는 승인과 merge 가능 상태를 모두 요구하는 프로젝트 설정이다. 저장소가 이 키를 덮어쓰려면 서버 설정의 `allowed_overrides`에 `apply_requirements`가 있어야 한다.

```yaml
# atlantis.yaml
version: 3
projects:
- dir: envs/prod
  workspace: default
  terraform_distribution: opentofu
  apply_requirements: [approved, mergeable]
```

`terraform_distribution: opentofu`를 주면 Atlantis는 `required_version` 제약을 OpenTofu 버전으로 해석하고 `.tofu` 파일도 읽는다([Terraform Versions](https://www.runatlantis.io/docs/terraform-versions)). [OpenTofu](./OpenTofu.md)로 옮겨도 같은 흐름을 쓸 수 있다.

## 잠금

Atlantis의 잠금 단위는 저장소 전체가 아니라 "디렉터리 + Terraform workspace"이다([Locking](https://www.runatlantis.io/docs/locking)). PR A가 `envs/prod`를 plan하면, PR A가 merge되거나 닫히거나 plan을 버릴 때까지 다른 PR은 `envs/prod`를 plan하지 못하고 잠금을 가진 PR 링크를 받는다.

Terraform에도 state 잠금이 있지만 범위가 다르다. Terraform의 state 잠금은 명령이 실행되는 동안만 걸려서 두 `apply`가 동시에 state를 쓰는 것을 막는다. Atlantis 잠금은 plan부터 merge까지 PR 단위로 걸린다. 두 잠금은 서로 간섭하지 않고, Atlantis는 내부에서 그냥 `terraform plan`과 `apply`를 실행한다.

PR 단위 잠금이 필요한 이유는 문서가 두 가지로 설명한다.

- **main과 인프라의 어긋남** Atlantis는 merge 전에 apply하므로, apply 직후부터 merge 전까지는 main 브랜치가 실제 인프라를 나타내지 않는다. 이 사이에 다른 PR이 main 기준으로 plan하면 방금 apply한 변경을 되돌리는 plan이 나온다. 잠금은 merge될 때까지 다른 변경을 막는다.
- **낡은 plan** 다른 PR의 plan이 apply되면 내 plan은 이미 틀린 결과가 된다. 잠금이 있으면 리뷰어가 곧 무효가 될 plan을 보지 않는다.

잠금과 plan 파일은 기본적으로 서버 로컬 디스크(`--data-dir`, BoltDB)에 저장된다. 그래서 기본 구성에서는 Atlantis를 한 대만 띄운다. 여러 대를 띄우려면 잠금은 Redis(`--locking-db-type=redis`), plan 파일은 S3 호환 저장소(`--enable-external-stores`)로 옮긴다([FAQ](https://www.runatlantis.io/docs/faq)). 데이터를 잃어도 열린 PR에서 plan을 다시 돌리면 된다.

## merge 전 apply

일반적인 CI/CD는 merge 후에 배포한다. Atlantis가 merge 전에 apply하는 이유로 문서는 `apply`가 실패할 수 있다는 점을 든다. plan은 실제 리소스를 만들지 않으므로, 이름 충돌이나 권한 부족처럼 클라우드 API가 생성 요청을 받아야 드러나는 오류는 apply에서야 나온다(추론). merge 뒤에 apply가 실패하면 고치기 위해 새 PR을 만들어야 하고, 그동안 main에는 apply되지 않은 코드가 들어가 있다. merge 전에 apply하면 같은 PR에서 고치고 다시 plan·apply할 수 있다. 문서는 잠금과 브랜치 apply를 합쳐 "merge를 흉내 내면서 여러 번 다시 시도할 수 있는" 방식이라고 설명한다.

대가는 PR 댓글 하나가 production을 바꾼다는 점이다. 그래서 위험도 PR 쪽에서 들어온다([Security](https://www.runatlantis.io/docs/security)).

- **plan도 코드를 실행한다** `external` data source나 악성 provider는 `plan` 중에 실행된다. Atlantis는 PR이 열리면 자동으로 plan하므로, PR을 열 수 있는 사람은 승인 없이 Atlantis 서버의 자격 증명을 빼낼 수 있다. 문서는 provider를 이미지에 미리 넣고 외부 egress를 막거나, 내부 provider 레지스트리를 쓰라고 권한다.
- **PR 브랜치의 `atlantis.yaml`** Atlantis는 main이 아니라 PR 브랜치의 `atlantis.yaml`을 읽는다. 저장소가 자체 workflow를 정의할 수 있게 두면 PR 작성자가 임의 명령을 실행할 수 있다. `allow_custom_workflows`는 기본값이 `false`이고, workflow는 서버 쪽 설정에만 두는 것이 안전하다.
- **승인과 plan이 묶여 있지 않다** `approved` 조건은 apply 시점에 PR이 승인 상태인지만 본다. 승인 뒤에 커밋을 더 올려 plan이 바뀌어도 예전 승인으로 apply할 수 있다. GitHub·GitLab에서는 `--discard-approval-on-plan`으로 새 plan마다 승인을 지우거나, 브랜치 보호의 "push 시 기존 승인 무효화"를 켠다([Command Requirements](https://www.runatlantis.io/docs/command-requirements)).
- **public 저장소와 fork PR** 누구나 댓글을 달 수 있는 public 저장소에서는 쓰지 말고, `--allow-fork-prs`는 끈 채로 둔다. `--repo-allowlist`와 webhook secret으로 허용한 저장소의 요청만 받는다.

apply한 PR을 merge하지 않고 닫는 경우도 조심해야 한다. 닫으면 잠금이 풀리는데, 인프라에는 이미 변경이 반영돼 있고 main에는 그 코드가 없다. 다음 PR의 plan이 그 변경을 되돌리려 할 것이다(문서에서 다루지 않는 경우라 추론이다).

---
참고

- <https://www.runatlantis.io/docs/autoplanning>
- <https://www.runatlantis.io/docs/locking>
- <https://www.runatlantis.io/docs/command-requirements>
- <https://www.runatlantis.io/docs/automerging>
- <https://www.runatlantis.io/docs/security>
- <https://www.runatlantis.io/docs/terraform-versions>
- <https://www.runatlantis.io/docs/faq>
- <https://github.com/runatlantis/atlantis/tree/v0.50.0/runatlantis.io/docs>
- <https://www.cncf.io/projects/atlantis/>
