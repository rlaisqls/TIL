
Kargo는 Argo CD를 만든 Akuity가 오픈소스로 공개한 GitOps 프로모션 도구다. 같은 변경을 dev → staging → prod 순서로 옮기고, 각 단계를 통과하는 조건을 선언형으로 관리한다. 클러스터를 실제로 동기화하는 일은 그대로 Argo CD가 한다.

## 왜 필요한가

Argo CD는 Git에 적힌 상태를 클러스터에 맞출 뿐, Git에 커밋하지는 않는다. "staging에서 검증된 이미지 태그를 prod 매니페스트에 반영하는" 커밋은 CI 스크립트, Argo CD Image Updater, 사람 중 누군가가 따로 만들어야 한다. 이렇게 하면 어떤 버전이 어느 환경까지 검증됐는지, 무엇이 prod로 갈 자격이 있는지가 어디에도 기록되지 않는다.

Kargo는 이 프로모션 과정을 쿠버네티스 리소스로 정의해서 이력과 상태를 남긴다.

## 핵심 개념

모두 CRD라서 kubectl로도 다룰 수 있고, 전용 CLI와 UI도 있다.

| 리소스 | 역할 |
|---|---|
| Warehouse | 이미지·Git·Helm 차트 저장소를 구독하다가 새 리비전을 찾으면 Freight를 만든다. |
| Freight | 프로모션 단위. "이미지 v1.2.3 + config 커밋 abc123"처럼 함께 움직일 아티팩트 버전 묶음이며 불변이다. |
| Stage | 환경 하나(test, uat, prod…). Warehouse나 상위 Stage를 구독하므로 Stage들은 DAG를 이룬다. |
| Promotion | 특정 Freight를 특정 Stage로 옮기라는 요청. 리소스로 남기 때문에 이력이 된다. |
| PromotionTask | 프로모션 단계 목록을 재사용 가능한 템플릿으로 뗀 것. 변수를 받으므로 여러 서비스가 같은 정의를 쓴다. |

## 프로모션 실행 방식

Stage에 프로모션 단계(step)를 나열한다. 흔한 흐름은 다음과 같다.

```
git-clone
→ kustomize-set-image / helm-update-chart / yaml-update
→ kustomize-build / helm-template   (렌더링 결과를 커밋하는 경우)
→ git-commit
→ git-push  또는  git-open-pr → git-wait-for-pr
→ argocd-update
```

Helm values의 이미지 태그만 바꾸는 경우의 예시다.

```yaml
apiVersion: kargo.akuity.io/v1alpha1
kind: Stage
metadata:
  name: prod
  namespace: my-app
spec:
  requestedFreight:
    - origin:
        kind: Warehouse
        name: my-app
      sources:
        stages: [dev]          # dev를 통과한 Freight만 받는다
  promotionTemplate:
    spec:
      steps:
        - uses: git-clone
          config:
            repoURL: https://github.com/example/gitops.git
            checkout:
              - branch: main
                path: ./src
        - uses: yaml-update
          config:
            path: ./src/apps/my-app/prod/values.yaml
            updates:
              - key: imageTag
                value: ${{ imageFrom("ghcr.io/example/my-app").Tag }}
        - uses: git-commit
          config:
            path: ./src
            message: "promote my-app to prod"
        - uses: git-push
          config:
            path: ./src
        - uses: argocd-update
          config:
            apps:
              - name: my-app-prod
```

> 위 예시는 문서의 단계 이름과 표현식 문법을 바탕으로 직접 구성한 것이다. 실제로 쓸 때는 사용하는 버전의 레퍼런스와 대조해야 한다.

내장 단계는 59개(v1.12 기준)다. 오픈소스 버전에는 Git, Helm/Kustomize, YAML/JSON 편집, 파일, Argo CD, HTTP/OCI 관련 단계가 들어 있다. 승인 대기, 알림, GitHub Actions 호출, Terraform, Jira·ServiceNow 연동 단계는 Enterprise 전용 베타 기능이다.

### Verification

Stage를 통과했는지는 Verification으로 판정한다. Verification은 Argo Rollouts의 AnalysisTemplate을 재사용하며, 배포에 Rollouts를 쓰지 않아도 분석 기능만 가져다 쓸 수 있다. Verification을 따로 정의하지 않으면 `argocd-update` 단계가 Application이 Healthy가 되는지를 기본 검사로 등록한다.

검증을 통과한 Freight만 다음 Stage가 받을 수 있다. 그래서 test에서 실패한 이미지는 prod에 도달하지 못한다.

## 대표 패턴

Kargo 문서의 패턴 중 자주 쓰일 만한 것들이다.

- **Image Updater**: Warehouse가 이미지 저장소만 구독한다. Argo CD Image Updater와 역할이 같지만 Stage마다 검증 게이트가 생긴다.
- **Common Case**: Warehouse 하나가 이미지와 Git config를 함께 구독해 둘을 한 Freight로 옮긴다.
- **Grouped / Ordered Services**: 여러 서비스를 한 단위로 함께 옮기거나 정해진 순서대로 옮긴다.
- **Fan-out / Fan-in**: qa와 uat를 병렬로 돌리고, 둘 다 통과해야 prod로 간다.
- **Mixed Promotion Modes**: 어느 Stage까지는 자동 프로모션, prod부터는 수동 프로모션.
- **Gatekeeper Stage**: 맨 앞에 실패해도 되는 Stage를 두어 호환되지 않는 아티팩트 조합을 걸러 낸다.

저장소 구성은 Stage별 브랜치에 렌더링된 매니페스트(`helm template`, `kustomize build` 결과)를 쓰는 방식을 메인테이너가 권장한다. Argo CD Application을 직접 수정하는 방식(Pseudo-GitOps)은 운영 환경에 쓰지 말라고 문서에 명시돼 있다.

## 비교

Kargo처럼 환경 사이의 프로모션을 맡는 도구는 다음과 같다.

- **GitOps Promoter (argoproj-labs)**: 공통 base를 바꾸면 환경별 hydrated 매니페스트 브랜치로 PR을 열고, commit status 검사와 브랜치 보호 규칙을 통과하면 머지한다. 모델이 고정돼 단순하다. Kargo는 단계들을 DAG로 조립하는 툴킷이라 더 유연한 대신 설정할 것이 많다. Red Hat이 2026-11-17에 OpenShift GitOps의 Technology Preview로 포함했다([GitOps Promoter technology preview](https://developers.redhat.com/articles/2026/11/17/gitops-promoter-technology-preview)).
- **Telefonistka**: Wayfair Kubernetes 팀이 만든 GitHub 봇이다. 레포가 환경별 디렉터리로 나뉘어 있다는 전제에서, 한 환경에 머지된 변경을 다음 환경 디렉터리로 옮기는 PR을 연다. PR에 실제 클러스터 상태와의 diff를 코멘트로 단다. 웹훅 서버나 GitHub Action으로 실행한다([commercetools/telefonistka](https://github.com/commercetools/telefonistka)).
- **Codefresh GitOps**: 상용 제품이다. 기존 Argo CD 인스턴스 여러 개를 하나의 컨트롤 플레인에 연결하고, Environment와 Promotion Flow(순차 또는 병렬)를 정의해 테스트·정책 게이트를 통과한 변경만 다음 환경으로 보낸다. Runtime 0.13.4 이상이 필요하다([About promotions](https://codefresh.io/docs/docs/promotions/promotions-overview/)).
- **Octopus Deploy (Argo CD 연동)**: 상용 제품이다. Argo CD Application에 애너테이션으로 Octopus 프로젝트와 환경을 지정하면, Octopus가 릴리스를 승격하면서 대상 overlay에 이미지 태그를 커밋하고 Argo CD가 동기화한다. Argo CD를 쓰지 않는 배포도 같은 대시보드에서 본다. 2025-10 발표 당시 Octopus Cloud 고객 대상 EAP(Early Access Preview)였다([Argo CD deployments with Octopus](https://octopus.com/docs/argo-cd)).

역할이 일부만 겹치는 도구는 다음과 같다.

- **Argo CD Image Updater, Flux Image Automation**: 새 이미지 태그를 찾아 Git에 커밋하는 일만 한다. 환경 간 순서나 검증 게이트가 없다.
- **Argo Rollouts, Flagger**: 한 환경 안에서 canary·blue-green 배포를 한다. Kargo는 환경 사이를 옮기므로 범위가 겹치지 않고, 둘을 함께 쓰는 경우가 많다.

오픈소스 중에서는 GitOps Promoter와 Kargo가 주된 선택지다. 환경이 dev → staging → prod처럼 일렬이고 PR과 브랜치 보호 규칙으로 승인하는 것으로 충분하면 GitOps Promoter가 낫다. 설정할 것이 적고 승인 이력이 PR로 남기 때문이다. 이미지와 config를 한 Freight로 묶어 옮기거나, fan-in처럼 여러 Stage를 모두 통과해야 다음으로 가거나, AnalysisTemplate으로 검증해야 하면 Kargo가 맞다. 상용 제품은 여러 Argo CD 인스턴스를 한곳에서 관리하고 승인 워크플로를 바로 써야 할 때 고려한다.

## 구성

Kargo 구성 전 먼저 확인할 것은 **환경마다 이미지를 따로 빌드하는지**다. 태그가 `abc123-dev`, `abc123-prod`처럼 환경별로 다르면 dev에서 검증한 이미지와 prod에 배포되는 이미지가 서로 다른 아티팩트다. Kargo의 전제는 Freight 하나를 그대로 다음 Stage로 옮기는 것이므로, 이득을 보려면 다음 중 하나가 필요하다.

1. 이미지를 한 번만 빌드하고 환경 차이는 런타임 설정으로 옮긴다(build once, deploy many). Kargo가 의도한 방식이다.
2. 환경별 빌드를 유지한다면 Warehouse를 환경마다 두고 태그 패턴으로 구분한다. 이때 dev 통과가 prod 이미지의 품질을 보장하지 않으므로, Kargo는 순서와 승인을 기록하는 도구에 그친다.

그 밖에 확인할 점:

- 서비스 수가 많으면 Project/Stage/Warehouse 리소스도 서비스 수에 비례해 늘어난다. PromotionTask로 공통 단계를 묶고, 리소스 생성은 기존 `config.json` 같은 메타데이터에서 생성하는 방식을 고려한다.
- 배포 알림(Slack)을 지금 CI나 Argo CD Notifications가 보내고 있다면, 오픈소스 Kargo에는 메시지 전송 단계가 없다(Enterprise 전용). `http` 단계나 Custom Steps로 직접 붙여야 한다.

## 최근 동향 (2026-12 기준)

- v1.9 (2026-01): REST API, Verification 실시간 로그 스트리밍. `semverConstraint` 제거 → `constraint`.
- v1.10 (2026-04): Custom Steps, HTTP 알림. `freightMetadata`의 두 번째 인자 제거(하위 호환 깨짐).
- v1.11 (2026-07): 수동 프로모션 시 해당 출처의 자동 프로모션을 일시 정지(hold). PR 머지 등 이벤트가 나면 폴링을 기다리지 않고 프로모션을 이어 간다.
- v1.12.6 (2026-11-17): Warehouse 웹훅이 구독 설정을 스키마로 엄격하게 검증한다. 기존 Warehouse는 계속 동작하지만, 다음 spec 변경 때 잘못된 필드가 있으면 거부된다.
- v2.0 예정: v1.13은 없고 다음 마이너 릴리스가 v2.0이다. 상태 저장 방식과 변경 감지 방식을 바꿔 대규모 설치를 감당하는 것이 목적이고, 사용자 워크플로와 기존 리소스는 그대로 동작한다고 한다.
- Kargo Enterprise에 여러 클러스터에 같은 릴리스를 배포하는 Fleet Management가 private beta로 추가됐다(2026-10).

---
참고

- <https://kargo.akuity.io/concepts/>
- <https://docs.kargo.io/user-guide/patterns>
- <https://docs.kargo.io/user-guide/reference-docs/promotion-steps/>
- <https://docs.kargo.io/roadmap>
- <https://github.com/akuity/kargo/releases>
- <https://akuity.io/blog/promotion-made-easy-with-kargo>
- <https://akuity.io/blog/kargo-v1.11-auto-promotion-holds-freight-diffs-and-event-driven-promotions>
- <https://builder.aws.com/content/3DEuaC0VOnDij2o7iiguh5WgG2o/kargo-on-eks-a-deep-dive-into-gitops-continuous-promotion>
- <https://argo-gitops-promoter.readthedocs.io/en/latest/tool-comparison/>
- <https://developers.redhat.com/articles/2026/11/17/gitops-promoter-technology-preview>
- <https://github.com/commercetools/telefonistka>
- <https://codefresh.io/docs/docs/promotions/promotions-overview/>
- <https://octopus.com/docs/argo-cd>
- <https://octopus.com/blog/promote-release-with-argo-cd-and-octopus>
