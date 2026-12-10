Renovate는 저장소에 적힌 의존성의 버전을 읽어 새 버전이 나오면 그 버전으로 올리는 브랜치와 PR을 자동으로 만들어 주는 봇이다. npm이나 Go 모듈 같은 패키지뿐 아니라 Dockerfile, 쿠버네티스 매니페스트의 이미지 태그, Helm 차트, `kustomization.yaml`도 다룬다. Mend가 관리하고 AGPL로 공개한다. 아래 내용은 v45.25.3의 문서와 소스 기준이다.

## 배경

[Kargo](../Kubernetes/tools/Argo/Kargo.md) 노트에서 짚었듯이 Argo CD는 Git에 적힌 상태를 클러스터에 맞출 뿐 Git에 커밋하지 않는다. 새 이미지 태그를 매니페스트에 반영하는 커밋은 누군가 따로 만들어야 한다. Renovate는 그 "누군가"를 클러스터와 상관없이 Git 저장소와 레지스트리만 보는 봇으로 둔다. 봇이 주기적으로 저장소를 훑어 새 버전을 찾아내고, 버전을 올리는 PR을 열어 준다. 사람이 리뷰해 머지하거나 CI가 통과하면 자동으로 머지되고, 머지되는 순간 GitOps 도구가 그 커밋을 클러스터에 반영해 준다. 버전이 언제 누구의 승인으로 바뀌었는지는 PR 이력에 남는다.

GitOps가 아니어도 문제는 같다. 의존성을 손으로 올리면 미루게 되고, 미룰수록 한 번에 올려야 할 버전 차이가 커져서 깨질 위험도 커진다. Renovate는 작은 업데이트를 자주, 같은 형식의 PR로 올려서 이 비용을 낮춘다.

## 동작 방식

Renovate는 한 번 실행될 때 저장소마다 다음을 한다([How Renovate works](https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/key-concepts/how-renovate-works.md)).

1. platform 모듈이 GitHub, GitLab 같은 Git 호스팅에서 저장소를 clone한다.
2. manager 모듈이 파일 이름 패턴(`managerFilePatterns`)으로 파일을 찾아 의존성을 뽑는다. 의존성마다 버전을 조회할 datasource가 정해진다.
3. datasource 모듈이 레지스트리에서 버전 목록을 가져온다.
4. versioning 모듈이 지금 쓰는 버전과 호환되는 다음 버전을 고른다.
5. 그룹 규칙을 적용하고, 업데이트마다 브랜치를 만들어 커밋하고 PR을 연다. 끝나면 더 필요 없는 브랜치를 정리한다.

Renovate는 실행될 때마다 레지스트리를 조회해 새 버전을 찾는다. Mend가 운영하는 GitHub 앱을 설치하거나, CLI, Docker 이미지, GitHub Action, GitLab Runner로 직접 돌린다. 그래서 새 버전이 나온 뒤 PR이 열리기까지의 지연은 실행 주기에 달려 있다. 레지스트리가 새 버전을 알려 주는 게 아니라 봇이 때마다 물어보러 가는 구조니까 말이다.

### GitOps 매니저

| 매니저 | 기본 파일 패턴 | 고치는 곳 |
|---|---|---|
| `kubernetes` | 없음 | 매니페스트의 `image` |
| `helm-values` | `values.yaml` | values 안의 이미지 저장소와 태그 |
| `helmv3` | `Chart.yaml` | 차트 의존성 버전 |
| `kustomize` | `kustomization.yaml` | `images`, 원격 resources, components, `helmCharts` |
| `argocd` | 없음 | Application의 `targetRevision`, `kustomize.images` |
| `flux` | `gotk-components.yaml` | `HelmRelease`, `GitRepository`, `OCIRepository`, Flux 자체 버전 |

`kubernetes`와 `argocd` 매니저에 기본 패턴이 없고 `flux` 매니저가 `flux bootstrap`이 만든 `gotk-components.yaml`만 보는 이유는 쿠버네티스 YAML에 정해진 파일 이름 규칙이 없기 때문이다. 기본값을 `*.yaml`로 두면 모든 저장소의 모든 YAML을 파싱해야 하므로, 사용자가 디렉터리를 직접 알려 주게 했다([kubernetes readme](https://github.com/renovatebot/renovate/blob/45.25.3/lib/modules/manager/kubernetes/readme.md), [flux readme](https://github.com/renovatebot/renovate/blob/45.25.3/lib/modules/manager/flux/readme.md)). 그래서 `HelmRelease`가 다른 파일에 있으면 `flux.managerFilePatterns`에 그 경로를 추가해야 한다. 어떤 매니저도 알아보지 못하는 파일은 `customManagers`에 정규식이나 JSONata로 추출 규칙을 적어 다룬다. `managerFilePatterns`는 예전 이름이 `fileMatch`였고, 지금은 정규식과 glob을 모두 받는다.

[Kustomize](../Kubernetes/tools/Kustomize.md) 노트의 base/overlay 구성에서, dev overlay의 이미지는 minor와 patch 업데이트를 자동 머지하고 prod overlay는 건드리지 않게 하는 설정이다.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "packageRules": [
    {
      "matchManagers": ["kustomize"],
      "matchFileNames": ["overlays/dev/**"],
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true
    },
    {
      "matchManagers": ["kustomize"],
      "matchFileNames": ["overlays/prod/**"],
      "enabled": false
    }
  ]
}
```

> 위 설정은 문서의 옵션 설명을 바탕으로 직접 구성한 것이고, `renovate-config-validator`로 검증하지는 않았다.

자동 머지는 기본적으로 PR을 만든 뒤 다음 실행에서 상태 검사가 모두 통과했으면 머지하는 방식(`automergeType: "pr"`)이다([configuration-options.md](https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/configuration-options.md)). 그러면 CI가 아예 없는 저장소에서는 어떻게 될까? 상태 검사가 하나도 없으면 `ignoreTests: true`를 주지 않는 한 머지해 주지 않는다. 그래서 gitops 저장소에 `kustomize build`나 스키마 검증 같은 CI를 걸어 두어야 자동 머지가 의미 있는 안전장치가 된다. `config:recommended`는 대기 중인 업데이트를 이슈 하나에 모아 보여 주는 Dependency Dashboard를 켠다. `minimumReleaseAge`를 주면 릴리스 후 정한 시간이 지날 때까지 업데이트를 보류한다. 공급망 공격에 대비해 보안 도구가 악성 릴리스를 찾아낼 시간을 벌어 주려는 옵션이고, datasource가 릴리스 시각을 알려 줄 때만 동작한다.

## 버전 갱신 주체

같은 질문에 도구마다 답이 다르다.

| 방식 | 커밋을 만드는 주체 | 실행 위치 | 다음 버전을 고르는 근거 |
|---|---|---|---|
| Renovate, Dependabot | 봇이 PR을 열고, 사람이나 자동 머지가 머지한다. | Git 호스팅이나 CI. 클러스터와 무관하다. | 레지스트리의 버전 목록과 설정 규칙 |
| Flux image automation | image-automation-controller가 직접 커밋하고 push한다. | 클러스터 안 | `ImagePolicy`(semver 범위 등) |
| Argo CD Image Updater | 기본(`argocd` write-back)은 Application 리소스를 직접 고치고 커밋하지 않는다. `git` write-back을 고르면 커밋한다. | 클러스터 안 | 업데이트 전략 |
| Kargo | Stage마다 Promotion 단계가 커밋한다. | 클러스터 안 | Warehouse가 찾은 Freight와 상위 Stage의 검증 결과 |

Argo CD Image Updater 문서는 기본 방식으로 고친 내용이 Application 리소스를 Git에서 다시 sync하면 사라진다고 적는다([update-methods.md, v1.2.4](https://github.com/argoproj-labs/argocd-image-updater/blob/v1.2.4/docs/basics/update-methods.md)). Flux의 방식은 [Flux](../Kubernetes/tools/Flux.md) 노트에 정리했다.

Renovate가 판단에 쓰는 입력은 레지스트리 정보와 설정뿐이고, 클러스터 상태나 다른 환경에서의 검증 결과를 읽는 기능은 문서에서 찾지 못했다. 그래서 Renovate는 "새 버전을 첫 환경에 들여오는" 데는 맞지만, "staging에서 검증된 버전만 prod로 보내는" 데는 맞지 않는다. 직접 빌드하는 애플리케이션 이미지는 Kargo Warehouse가 레지스트리를 구독해 환경 사이로 옮기고, Renovate는 ingress-nginx나 cert-manager 같은 외부 Helm 차트, 베이스 이미지, CI 액션 버전을 맡기는 식으로 나누는 편이 자연스럽다. 직접 빌드한 이미지는 검증 게이트가 필요하고, 외부 의존성은 PR 리뷰로 충분한 경우가 많기 때문이다(추론).

## Dependabot과 비교

Dependabot은 GitHub에 내장된 같은 종류의 봇이다. Renovate 문서의 비교표와 GitHub 문서를 기준으로 정리했다([Bot comparison](https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/bot-comparison.md), [Supported ecosystems](https://docs.github.com/en/code-security/dependabot/ecosystems-supported-by-dependabot/supported-ecosystems-and-repositories)).

| 기준 | Renovate | Dependabot |
|---|---|---|
| 설치 | 앱을 설치하거나 직접 호스팅한다. | GitHub에 내장돼 있다. |
| 공식 지원 플랫폼 | GitHub, GitLab, Bitbucket, Azure DevOps, Gitea, Forgejo 등 | GitHub, Azure DevOps |
| 쿠버네티스 | `kubernetes`, `helm-values`, `kustomize`, `argocd`, `flux` 매니저 | `docker` 생태계가 Deployment YAML과 Helm 차트 안의 이미지 태그를 올린다. 디렉터리마다 항목을 따로 적는다. `helm` 생태계도 있다. |
| 임의 파일 | `customManagers`로 추출 규칙을 정의한다. | 같은 기능을 문서에서 찾지 못했다. |
| 그룹화 | 커뮤니티 프리셋으로 흔한 묶음을 기본 제공한다. | `groups`를 직접 정의한다. |
| 자동 머지 | `automerge` 설정이 있다. | 설정 옵션이 없고, GitHub Actions 워크플로에서 `gh pr merge --auto`로 켠다([Automating Dependabot with GitHub Actions](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/automating-dependabot-with-github-actions)). |
| 대기 중인 업데이트 보기 | Dependency Dashboard 이슈 | 없다. |

GitHub만 쓰고 애플리케이션 패키지만 올리면 되는 저장소라면 설치할 것이 없는 Dependabot으로 충분하다. GitOps 저장소처럼 버전이 `kustomization.yaml`, Argo CD Application, Flux HelmRelease에 흩어져 있으면 Renovate가 맞다. GitHub 문서의 지원 생태계 목록에서 Kustomize, Argo CD, Flux 항목을 찾지 못했고, 문서에 적힌 쿠버네티스 지원은 매니페스트와 Helm 차트 안의 이미지 태그, 차트 버전이기 때문이다. 자동 머지도 Renovate는 설정 한 줄이지만 Dependabot은 워크플로를 따로 작성해야 한다.

---
참고

- <https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/key-concepts/how-renovate-works.md>
- <https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/configuration-options.md>
- <https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/key-concepts/automerge.md>
- <https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/key-concepts/minimum-release-age.md>
- <https://github.com/renovatebot/renovate/blob/45.25.3/docs/usage/bot-comparison.md>
- <https://github.com/renovatebot/renovate/tree/45.25.3/lib/modules/manager>
- <https://docs.github.com/en/code-security/dependabot/ecosystems-supported-by-dependabot/supported-ecosystems-and-repositories>
- <https://github.com/argoproj-labs/argocd-image-updater/blob/v1.2.4/docs/basics/update-methods.md>
