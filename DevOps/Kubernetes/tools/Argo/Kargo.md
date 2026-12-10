
Kargo는 Argo CD를 만든 Akuity가 오픈소스로 공개한 GitOps 프로모션 도구이다. 같은 변경을 dev → staging → prod 순서로 옮기고, 각 단계를 통과하는 조건을 선언형으로 관리한다. 클러스터를 실제로 동기화하는 일은 그대로 Argo CD가 한다.

## 왜 필요한가

Argo CD는 Git에 적힌 상태를 클러스터에 맞출 뿐, Git에 커밋하지는 않는다. "staging에서 검증된 이미지 태그를 prod 매니페스트에 반영하는" 커밋은 CI 스크립트, Argo CD Image Updater, 사람 중 누군가가 따로 만들어야 한다. 이렇게 하면 어떤 버전이 어느 환경까지 검증됐는지, 무엇이 prod로 갈 자격이 있는지가 어디에도 기록되지 않는다.

Kargo는 이 프로모션 과정을 쿠버네티스 리소스로 정의해서 이력과 상태를 남긴다.

## 핵심 개념

모두 CRD라서 kubectl로도 다룰 수 있고, 전용 CLI와 UI도 있다.

| 리소스 | 역할 |
|---|---|
| Warehouse | 이미지·Git·Helm 차트 저장소를 구독하다가 새 리비전을 찾으면 Freight를 만든다. |
| Freight | 프로모션 단위. "이미지 v1.2.3 + config 커밋 abc123"처럼 함께 움직일 아티팩트 버전 묶음이다. 이름이 내용의 해시라서 같은 조합은 같은 Freight이다. |
| Stage | 환경 하나(test, uat, prod…). Warehouse나 상위 Stage를 구독하므로 Stage들은 DAG를 이룬다. |
| Promotion | 특정 Freight를 특정 Stage로 옮기라는 요청. 리소스로 남기 때문에 이력이 된다. |
| PromotionTask | 프로모션 단계 목록을 재사용 가능한 템플릿으로 뗀 것. 변수를 받으므로 여러 서비스가 같은 정의를 사용한다. |
| Project / ProjectConfig | Project는 위 리소스들을 담는 테넌시 단위이고, ProjectConfig는 그 Project의 자동 프로모션 정책 같은 설정을 담는다. |

리소스 사이의 관계는 다음과 같다. Warehouse가 Freight를 만들고, 사용자나 자동 프로모션이 "이 Freight를 이 Stage로"라는 Promotion을 만들면, Promotion이 Stage에 적힌 단계를 실행한다. Stage에서 검증을 통과한 Freight는 그 Stage를 구독하는 다음 Stage로 갈 수 있게 된다. 아래 설명은 v1.12 문서 기준이다.

### Project와 ProjectConfig

Project는 클러스터 범위 리소스이고, 만들면 Kargo가 같은 이름의 Namespace를 만든 뒤 Project용 RBAC과 ServiceAccount까지 만들어 둔다. 나머지 리소스는 모두 이 Namespace 안에 둔다. Project를 지우면 Namespace가 지워지고, Namespace를 지우면 Project가 지워진다([Working with Projects](https://docs.kargo.io/user-guide/how-to-guides/working-with-projects)).

사용자에게 Namespace를 직접 만들게 하지 않고 Project를 거치게 한 이유는 권한 범위이다. Project 생성 권한만 주면 사용자는 Kargo용 Namespace만 만들 수 있고, 아무 Namespace나 만들 수는 없다. Kargo Project임을 표시하는 레이블을 빠뜨릴 일도 없다. 이미 있는 Namespace를 쓰려면 `kargo.akuity.io/project: "true"` 레이블을 미리 붙여 둬야 Project가 그 Namespace를 가져간다. 레이블을 요구하는 것은 남의 Namespace를 Project로 가로채지 못하게 하려는 것이다.

ProjectConfig는 Project마다 하나만 둘 수 있다. Project와 같은 이름으로 Project의 Namespace 안에 만들어야 하므로 두 번째 것을 만들 수 없다. 설정을 Project와 다른 리소스로 뗀 것도 권한 때문이다. Project 자체에는 손대지 못하는 사람에게 ProjectConfig 수정 권한만 줄 수 있다. ProjectConfig에 들어가는 설정은 다음과 같다.

- `promotionPolicies`: 어느 Stage에 자동 프로모션을 켤지 정한다. `stageSelector`로 Stage를 고르는데, 정확한 이름, `regex:`·`glob:` 패턴, 레이블 셀렉터를 쓸 수 있다. 정책은 위에서부터 평가하고 처음 맞은 정책 하나만 적용한다. 문서는 패턴과 레이블로 고르면 권한 있는 사용자가 이름이나 레이블을 맞춰 Stage를 만들어 정책을 우회할 수 있으므로 정확한 이름이 가장 안전하다고 경고한다.
- `autoRollback`: 검증이 실패하면 그 Stage에서 마지막으로 검증을 통과한 Freight(stable Freight)로 되돌리는 Promotion을 자동으로 만든다. Enterprise 전용이고 오픈소스에서는 무시된다.
- `promotionWindows`: Promotion을 만들 수 있는 시간대(allow)나 만들 수 없는 시간대(deny, 배포 동결)를 RRULE로 정한다. 문서에는 표시가 없지만 타입 정의 주석에 Enterprise 전용이라고 적혀 있다([project_config_types.go](https://github.com/akuity/kargo/blob/v1.12.6/api/v1alpha1/project_config_types.go)).
- `webhookReceivers`: GitHub 등에서 웹훅을 받으면 그 저장소를 구독하는 Warehouse의 탐색을 바로 시작한다. 폴링 주기를 기다리지 않아도 된다.

자동 프로모션을 켜는 스위치를 Stage가 아닌 ProjectConfig에 둔 이유를 문서는 이렇게 설명한다. Stage를 수정할 수 있는 사람이 prod의 자동 프로모션을 마음대로 켜지 못하게, 켜고 끄는 권한을 Project 관리자에게만 주려는 것이다.

### Warehouse

Warehouse는 `spec.subscriptions`에 컨테이너 이미지, Git, Helm 차트 저장소를 하나 이상 적고, 주기적으로 각 저장소를 조회해 새 리비전을 찾는다([Working with Warehouses](https://docs.kargo.io/user-guide/how-to-guides/working-with-warehouses)). 구독마다 조건에 맞는 후보를 기본 20개(`discoveryLimit`)까지 찾고, 그중 가장 알맞은 리비전 하나씩을 골라 Freight 하나로 묶는다.

- 조회 주기는 `spec.interval`과 시스템 전체 최솟값 중 큰 값이다. 즉 Warehouse마다 더 드물게 조회하게 할 수는 있어도 더 자주 조회하게 할 수는 없다. 레지스트리의 rate limit은 Warehouse 단위가 아니라 Kargo가 쓰는 IP나 자격 증명 단위로 걸리므로, Warehouse가 많으면 서로의 한도를 나눠 사용한다.
- `freightCreationPolicy: Manual`이면 새 리비전을 찾아도 Freight를 만들지 않고, 사람이 직접 만든다.
- `freightCreationCriteria.expression`으로 Freight를 만들 조건을 걸 수 있다. 문서 예시는 프런트엔드와 백엔드 이미지 태그가 같을 때만 Freight를 만든다. 두 저장소 중 한쪽만 먼저 빌드됐을 때 짝이 맞지 않는 조합이 Freight가 되는 것을 막는다.

### Freight

Freight는 Warehouse가 만드는 결과물이고, 이미지·Git 커밋·Helm 차트 버전의 묶음이다. 문서는 Freight를 택배 상자에 비유한다. 상자에 함께 담긴 물건은 배송 끝까지 함께 가듯이, 같은 Freight에 담긴 이미지와 설정 커밋은 파이프라인 끝까지 함께 이동한다.

Warehouse는 Freight를 만들 때 담긴 아티팩트 목록을 정규화한 표현으로 SHA-1 해시를 계산해 `metadata.name`으로 사용한다([Working with Freight](https://docs.kargo.io/user-guide/how-to-guides/working-with-freight)). 그래서 같은 조합은 언제 만들어도 같은 이름이 된다. Kubernetes는 `metadata.name`을 바꾸지 못하게 하므로 이름과 내용의 대응이 유지된다. spec 자체가 불변이라는 설명은 문서에서 찾지 못했다.

해시 이름은 사람이 읽기 어렵기 때문에 Warehouse는 `<형용사>-<동물>` 꼴의 별칭(alias)을 `kargo.akuity.io/alias` 레이블로 함께 붙인다. 이름을 바꿀 수 없으므로 별칭은 레이블에 둔다. 별칭은 사용자가 바꿀 수 있고, kargo CLI는 Freight 이름 대신 별칭을 받는다.

Freight의 `status`에는 이 Freight가 어느 Stage에서 검증됐는지와 어느 Stage로 수동 승인됐는지가 기록된다. 수동 승인은 핫픽스처럼 중간 Stage를 건너뛰어야 할 때 사용한다. test에서만 검증된 Freight를 prod로 승인하면 그 사이 Stage를 거치지 않고 prod로 프로모션할 수 있다. 승인은 검증 요구만 면제할 뿐이어서, 그 Freight를 만든 Warehouse를 구독하지 않는 Stage로는 승인할 수 없다. 승인한다고 Promotion이 만들어지지도 않으므로 프로모션은 따로 해야 한다.

### Stage

Stage는 프로모션 대상 하나이다. 보통 환경 하나에 대응하지만, 문서는 애플리케이션 전체, 마이크로서비스 몇 개, 클러스터 하나도 Stage가 될 수 있다고 설명한다([Working with Stages](https://docs.kargo.io/user-guide/how-to-guides/working-with-stages)). Stage spec은 세 부분으로 나뉜다.

1. `requestedFreight`: 어떤 Freight를 어디서 받을지 정한다. 항목마다 `origin`(지금은 Warehouse만 가능)과 `sources`를 적는다. `sources.direct: true`면 Warehouse가 만든 Freight를 곧바로 받고, `sources.stages`에 상위 Stage를 적으면 그 Stage에서 검증된 Freight만 받는다. 상위 Stage가 여럿이면 `availabilityStrategy`로 그중 하나에서만 검증되면 되는지, 모두에서 검증돼야 하는지를 정한다. Fan-in 패턴은 이 설정으로 만든다.
2. `promotionTemplate`: Freight를 이 Stage에 반영하는 단계 목록이다. Promotion이 만들어질 때 이 템플릿이 복사된다.
3. `verification`: 프로모션이 성공하고 Stage가 Healthy가 된 뒤에 돌릴 AnalysisTemplate을 적는다. [Verification](#verification)에서 자세히 다룬다.

`spec.vars`로 변수를 정의해 템플릿과 검증 설정 안의 표현식에서 쓸 수도 있다.

자동 프로모션이 켜진 Stage는 `requestedFreight` 항목마다 후보 Freight 하나를 골라 프로모션한다. 후보를 고르는 기준은 `sources.autoPromotionOptions.selectionPolicy`이다.

- `NewestFreight`(기본값): 받을 수 있는 Freight 중 가장 새것을 고른다.
- `MatchUpstream`: 바로 위 Stage가 지금 쓰고 있는 Freight를 고른다. 상위 Stage가 정확히 하나일 때만 쓸 수 있다. 새 Freight가 여럿 쌓여도 상위 Stage를 거친 순서대로만 내려오게 하고 싶을 때 사용한다.

자동 프로모션 중에 사람이 후보가 아닌 Freight를 프로모션하면(예: 문제가 생겨 예전 버전으로 고정) Kargo는 그 항목에 hold를 걸고 `status.autoPromotionHolds`에 기록한다. hold가 걸린 동안은 자동 프로모션이 그 버전을 덮어쓰지 않는다. 다시 후보를 프로모션하면 hold가 풀린다. 사용자가 만든 Promotion이 성공했을 때만 hold가 걸리거나 풀리고, 자동 프로모션이 만든 Promotion이나 실패한 Promotion은 hold에 영향을 주지 않는다.

`status`에는 Stage의 상태, 진행 중인 Promotion과 마지막 Promotion, 이 Stage에 배포됐던 Freight 이력과 각 검증 결과, 연결된 Argo CD Application의 health가 남는다.

### Promotion

Promotion은 "Freight X를 Stage Y로 옮겨라"라는 요청 하나를 나타내는 리소스이다. UI나 `kargo promote`로 만들거나, 자동 프로모션이나 auto-rollback이 만든다. 실행이 끝나도 리소스가 남으므로 누가 언제 어떤 Freight를 어느 Stage에 올렸는지가 기록이 된다.

다만 영원히 남지는 않는다. Kargo의 garbage collector가 매시 정각에 돌면서 오래된 Promotion을 지운다([values.yaml](https://github.com/akuity/kargo/blob/v1.12.6/charts/kargo/values.yaml)). Stage마다 아직 끝나지 않은 Promotion 중 가장 오래된 것보다 앞선 Promotion을 20개(`maxRetainedPromotions`)까지 남기고, 그보다 많으면 2주(`minPromotionDeletionAge: 336h`)가 지난 것부터 지운다. 2주가 안 된 Promotion은 20개를 넘어도 남는다. Freight도 같은 방식으로 Warehouse마다 20개, 2주 기준(`maxRetainedFreight`, `minFreightDeletionAge`)으로 지운다. Stage의 `status.freightHistory`는 최근 10개만 남긴다. 그래서 몇 달 치 배포 이력이 필요하면 Kargo 리소스만으로는 부족하고, Promotion 이벤트를 외부로 보내 쌓아 둬야 한다.

같은 Stage에 대한 Promotion은 한 번에 하나만 실행된다. 새 Promotion은 `Pending` 상태로 Stage별 큐에 들어가고 만들어진 순서대로 실행된다([promotion_types.go](https://github.com/akuity/kargo/blob/v1.12.4/api/v1alpha1/promotion_types.go)). 컨트롤러는 Stage가 현재 Promotion으로 지정한 것만 실행한다([promotion.go](https://github.com/akuity/kargo/blob/v1.12.4/pkg/api/promotion.go)). 같은 Git 저장소에 두 Promotion이 동시에 커밋하다 충돌하는 일을 이 직렬화로 막는다(추론).

Promotion은 `Pending` → `Running`을 거쳐 아래 종료 상태 중 하나로 끝난다.

| 상태 | 뜻 |
|---|---|
| `Succeeded` | 모든 단계가 성공했다. |
| `Failed` | 끝까지 실행됐고 결과가 부정적이었다. |
| `Errored` | 네트워크 타임아웃, Secret 누락, 잘못된 자격 증명처럼 기술적인 이유로 끝나지 못했다. |
| `Aborted` | 사용자가 중단했다. |

`Failed`와 `Errored`를 나눈 이유는 대응이 다르기 때문이다. `Errored`는 원인을 고친 뒤 같은 Freight로 다시 시도하면 성공할 수 있고, `Failed`는 Freight나 설정을 바꿔야 한다. auto-rollback이 기본값으로 프로모션 실패에는 반응하지 않는 것도 같은 이유이다. 자격 증명 만료처럼 Freight와 상관없는 이유로도 프로모션이 실패하기 때문이다.

### PromotionTask와 ClusterPromotionTask

PromotionTask는 Stage의 `promotionTemplate`에 반복해서 적던 단계 목록을 별도 리소스로 뗀 것이다([Promotion Tasks Reference](https://docs.kargo.io/user-guide/reference-docs/promotion-tasks)). 변수(`vars`)와 단계(`steps`)로 이루어지고, Stage는 단계 대신 `task`로 PromotionTask를 참조하면서 변수 값만 넘긴다. 서비스 수십 개가 "clone → values 수정 → commit → push → argocd-update"라는 같은 흐름을 사용한다면 흐름은 한 곳에 두고 Stage에는 저장소 경로와 Application 이름만 적으면 된다.

PromotionTask는 Project Namespace 안에서만 쓸 수 있다. 같은 정의를 모든 Project에서 쓰려면 Namespace가 없는 ClusterPromotionTask로 만들고, 참조할 때 `kind: ClusterPromotionTask`를 적는다. 조직 전체의 배포 흐름을 통일할 때 사용한다.

## Fleet Management 리소스

Enterprise의 Fleet Management, 즉 Stage 하나가 여러 클러스터에 같은 Freight를 배포하는 기능을 위해 생긴 리소스들이다. 버전마다 형태가 크게 다르다.

| 리소스 | v1.12 | main (2026-12-08, v2.0 예정) |
|---|---|---|
| Target | CRD | CRD에서 빠지고 Kargo 데이터베이스에 저장된다. |
| PromotionRequest | CRD | 삭제됐다. |
| PromotionRollout | 없음 | PromotionRequest를 대신한다. 데이터베이스에 저장된다. |

### Target

Target은 Stage가 Freight를 보내는 목적지 하나이다. 보통 클러스터 하나에 대응한다([target_types.go](https://github.com/akuity/kargo/blob/v1.12.6/api/v1alpha1/target_types.go)). Target에는 프로모션 단계도 Freight 출처도 없고, `spec.params`에 그 목적지에만 해당하는 값(브랜치, 리전, 클러스터 이름 등)만 담는다. 단계는 Stage의 `promotionTemplate`에 한 번만 적고, 단계 안에서 `target.params.branch`처럼 Target의 값을 꺼내 사용한다. 클러스터 50개에 같은 흐름을 적용할 때 Stage 50개를 만드는 대신 Stage 하나와 Target 50개를 두는 방식이다.

Stage에 `spec.targets.selectors`(레이블 셀렉터)를 적으면 그 Stage는 target-aware Stage가 되어, 셀렉터에 맞는 Target들에 Freight를 보낸다. 이 필드가 없는 Stage는 Target이 생기기 전과 똑같이 동작한다. Target의 `status`는 Stage별로 마지막으로 성공한 Freight, 그 Promotion이 남긴 health check, 현재 health를 기록한다. target-aware Stage는 스스로 health를 판정하지 않고, 자기가 다루는 모든 Target이 Healthy이고 최신 Freight일 때만 Healthy가 된다.

### PromotionRequest (v1.12)

PromotionRequest는 Freight 하나를 Stage가 다루는 Target들에 보내려는 요청이다([promotion_request_types.go](https://github.com/akuity/kargo/blob/v1.12.6/api/v1alpha1/promotion_request_types.go)). 만들 때 Stage의 셀렉터를 한 번 평가해 Target 이름 목록을 `spec.targets`에 고정해 둔다. 셀렉터를 그대로 들고 있으면 진행 도중 Target 레이블이 바뀔 때 성공·실패를 따지는 기준도 바뀌기 때문이다. 다만 진행 중에 새로 발견된 Target도 Freight를 받을 수 있도록 Stage가 목록에 Target을 추가하는 것은 허용한다.

PromotionRequest는 Target마다 자식 Promotion을 하나씩 만든다. 한 PromotionRequest의 자식들은 서로 다른 Target을 향하므로 동시에 실행되고, 다음 PromotionRequest의 자식들은 지금 PromotionRequest가 끝날 때까지 기다린다([promotion.go](https://github.com/akuity/kargo/blob/v1.12.4/pkg/api/promotion.go)). 오픈소스 Kargo도 PromotionRequest를 만들지만 Target으로 Freight를 보내는 기능은 Enterprise 전용이라서, 그 PromotionRequest는 `Errored`로 끝난다([stage_types.go](https://github.com/akuity/kargo/blob/v1.12.6/api/v1alpha1/stage_types.go)).

### main의 PromotionRollout과 데이터베이스 이동

main에서는 Target이 CRD에서 빠져 Kargo API 서버가 관리하는 데이터베이스로 옮겨졌다([#7436](https://github.com/akuity/kargo/pull/7436), 2026-10-20 머지). 차트를 업그레이드하면 `targets.kargo.akuity.io` CRD가 지워지고, 기존 Target CR은 데이터베이스로 옮겨지지 않는다. Target은 사람이 아니라 그 Target을 관리하는 컨트롤러가 만들고 고치므로, 기본 `kargo-admin` 역할에서도 Target 쓰기 권한이 빠졌다. 데이터베이스에는 watch가 없어서 UI는 Target 목록을 5초마다 다시 조회한다.

PromotionRequest는 PromotionRollout으로 바뀌었다([#8280](https://github.com/akuity/kargo/pull/8280), 2026-12-04 머지). PromotionRollout도 데이터베이스에 저장되고, Kubernetes 리소스와 같은 모양만 유지해서 클라이언트와 UI가 리소스처럼 다룰 수 있게 했다([promotion_rollout_types.go](https://github.com/akuity/kargo/blob/d35f3dfcc90014d0a709dd80ed04352a074d6765/api/v1alpha1/promotion_rollout_types.go)). PromotionRequest와 달리 Target 목록은 만든 뒤 바뀌지 않고, Stage마다 1부터 매기는 번호(`number`)가 있다. Stage의 `spec.targets.updateStrategy`로 배포 속도도 정할 수 있다([stage_types.go](https://github.com/akuity/kargo/blob/d35f3dfcc90014d0a709dd80ed04352a074d6765/api/v1alpha1/stage_types.go)).

- `maxConcurrent`: 동시에 프로모션할 Target 수이다. `5`처럼 숫자나 `10%`처럼 비율로 쓰고, 0이면 제한이 없다.
- `maxFailures`: 몇 개까지 실패해도 PromotionRollout 전체를 성공으로 볼지 정한다. N이면 N개 실패까지는 성공이고 N+1개부터 실패이다. 기본값은 0이다.

Target과 PromotionRollout을 etcd 대신 데이터베이스에 두는 것은 v2.0 로드맵의 "상태 저장 방식 변경"에 해당하는 것으로 보인다. Target 수천 개와 그만큼의 Promotion 진행 상태를 CR로 두면 etcd와 컨트롤러 watch에 부담이 커지기 때문이라고 추론한다. PR에서 이유를 직접 밝힌 문장은 찾지 못했다.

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

Helm values의 이미지 태그만 바꾸는 경우의 예시이다.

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

### 내장 단계

단계는 별도 Pod가 아니라 kargo-controller 프로세스 안에서 Go 코드로 실행된다. 그래서 `git-clone`부터 `argocd-update`까지 보통 10초 안에 끝나고, Git 자격 증명은 controller가 Project 네임스페이스의 Secret을 읽어서 사용한다. 내장 단계에 없는 명령을 실행하는 Custom Steps(사용자 이미지를 Pod로 띄워 명령 실행)는 Enterprise 전용 alpha 기능이다([Custom Steps, v1.12.8](https://github.com/akuity/kargo/blob/v1.12.8/docs/docs/50-user-guide/60-reference-docs/35-custom-steps/index.md)). 오픈소스에서는 임의의 명령이나 컨테이너를 단계로 실행할 수 없다.

v1.12.8 기준으로 내장 단계는 59개이다. 이 중 35개는 오픈소스에서 쓸 수 있고, 24개는 Enterprise(Akuity Platform의 Kargo)에서만 동작한다([promotion-steps 문서 디렉터리, v1.12.8](https://github.com/akuity/kargo/tree/v1.12.8/docs/docs/50-user-guide/60-reference-docs/30-promotion-steps)). 문서마다 "only available in Kargo on the Akuity Platform" 문구가 있는지로 나눴다.

오픈소스에서 쓸 수 있는 단계는 다음과 같다.

| 분류 | 단계 | 하는 일 |
|---|---|---|
| Git | `git-clone`, `git-commit`, `git-push`, `git-tag`, `git-clear` | 레포를 받아 고친 내용을 커밋하고 push한다. `git-clear`는 작업 트리를 비운다. |
| | `git-open-pr`, `git-wait-for-pr`, `git-merge-pr` | gitops 레포에 PR을 열고, 머지될 때까지 기다리거나 바로 머지한다. |
| | `github-push` | GitHub API로 push해서 커밋이 verified 서명으로 남는다. |
| 파일 수정 | `yaml-update`, `json-update`, `toml-update` | 파일의 지정한 키 값을 바꾼다. |
| | `yaml-merge`, `file-write`, `copy`, `delete`, `tar`, `untar` | 파일을 합치고, 쓰고, 옮기고, 지우고, 묶는다. |
| 파일 읽기 | `yaml-parse`, `json-parse`, `toml-parse` | 파일에서 값을 읽어 다음 단계의 입력으로 넘긴다. |
| 렌더링 | `helm-template`, `kustomize-build` | 매니페스트를 렌더링해 파일로 만든다. 렌더링 결과를 Stage 브랜치에 커밋하는 구성에서 사용한다. |
| | `helm-update-chart`, `kustomize-set-image` | `Chart.yaml`의 의존성 버전이나 `kustomization.yaml`의 이미지를 바꾼다. |
| Argo CD | `argocd-update` | Application을 지정한 리비전으로 sync한다. 따로 정한 Verification이 없으면 Application이 Healthy가 되는지를 기본 검사로 등록한다. |
| | `argocd-wait` | Application이 원하는 상태가 될 때까지 기다린다. |
| 외부 연동 | `http` | 임의의 HTTP 요청을 보낸다. 오픈소스에서 Slack 알림을 보내려면 이 단계로 웹훅을 호출한다. |
| | `http-download`, `oci-download`, `oci-push` | 파일이나 OCI 아티팩트를 받거나 올린다. `oci-push`로 레지스트리 사이에서 이미지를 복사하거나 태그를 다시 붙인다. |
| 흐름 제어 | `compose-output` | 여러 단계의 출력을 묶어 새 출력을 만든다. |
| | `fail` | 프로모션을 실패로 끝낸다. 조건식과 함께 검사 용도로 사용한다. |
| | `set-freight-alias`, `set-metadata` | Freight 별칭을 바꾸거나 Stage와 Freight에 메타데이터를 남긴다. `set-metadata`는 베타이다. |

`git-open-pr`, `git-wait-for-pr`, `git-merge-pr`는 프로모션이 만든 gitops 커밋을 main에 바로 push하지 않고 PR로 반영할 때 사용한다. `git-wait-for-pr`를 쓰면 사람이 PR을 머지해야 배포가 이어지므로 GitHub 리뷰가 승인 절차가 된다. `git-merge-pr`(v1.8부터)를 쓰면 PR은 기록으로만 남기고 바로 머지한다. 앱 레포 PR을 미리 띄워 보는 PR 프리뷰와는 관계가 없다.

Enterprise에서만 동작하는 단계는 다음과 같다.

| 분류 | 단계 |
|---|---|
| 승인과 입력 | `wait-for-approval`(UI에서 정한 수만큼 승인할 때까지 대기), `get-user-input`(UI 폼으로 값 입력) |
| 알림 | `send-message`(Slack, 이메일) |
| GitHub 이슈와 Actions | `gh-create-issue`, `gh-update-issue`, `gh-search-issues`, `gh-wait-for-issue-state`, `gh-issue-add-comment`, `gh-issue-update-comment`, `gh-issue-delete-comment`, `gha-dispatch-workflow`, `gha-wait-for-workflow` |
| OpenTofu | `tf-plan`, `tf-apply`, `tf-output`, `hcl-update` |
| 변경 관리 | `jira`, `snow-create`, `snow-update`, `snow-query-records`, `snow-delete`, `snow-wait-for-condition` |
| 감사와 증적 | `record-audit-event`, `jfrog-evidence` |

오픈소스만 쓰면 승인 대기와 메시지 전송 단계가 없다. 승인은 prod 프로모션을 수동으로만 하거나 `git-open-pr`와 `git-wait-for-pr`로 gitops PR 리뷰를 거치게 해서 대신한다. 알림은 `http` 단계로 웹훅을 부르거나 Argo CD Notifications의 sync 이벤트로 보낸다.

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

저장소 구성은 Stage별 브랜치에 렌더링된 매니페스트(`helm template`, `kustomize build` 결과)를 쓰는 방식을 메인테이너가 권장한다. Argo CD Application을 직접 수정하는 방식(Pseudo-GitOps)은 운영 환경에 쓰지 말라고 문서에 명시돼 있다. 환경별 브랜치를 안티패턴으로 본 Codefresh의 글과 이 권장이 어떻게 다른지는 [Trunk-Based Development](../../../../개발/Tools/Git/Flow/Trunk-Based%20Development.md#환경별-브랜치와-stage-브랜치)에 정리했다.

Stage 브랜치를 권하는 실무적인 이유는 여러 Argo CD Application이 한 브랜치를 함께 따라갈 때 생기는 문제이다([Fixing Kargo Stage Flip-Flopping Caused by Shared Argo CD Branches](https://akuity.io/blog/kargo-stage-unhealthy-argo-cd-shared-branch), Kent Rancourt, 2026-09-11). dev와 qa Application이 auto-sync로 `main`의 HEAD를 따라가면서 각자 다른 경로를 읽는다고 하자.

1. dev 프로모션이 dev 설정을 바꾼 커밋 `1234567`을 만들고, `argocd-update`에 `desiredRevision: 1234567`을 준다. 이러면 dev Application이 `1234567`에 sync돼 있어야 Healthy로 보는 health check가 계속 돈다.
2. 같은 Freight를 qa로 프로모션하면 커밋 `abcdef1`이 생기고 qa의 health check는 `abcdef1`을 기대한다.
3. `main`의 HEAD가 `abcdef1`이 되자 auto-sync인 dev Application도 `abcdef1`로 sync한다. dev Stage의 health check는 `1234567`을 기대하므로 Unhealthy가 된다.
4. dev로 다시 프로모션하면 dev는 고쳐지지만 같은 이유로 qa가 깨진다. Argo CD에서는 두 Application 모두 Synced·Healthy로 보인다.

원인은 두 환경이 HEAD라는 포인터 하나를 공유하는데 Kargo는 각 환경에 서로 다른 리비전을 기대한다는 데 있다. 글은 해결책 네 가지를 비교한다.

| 해결책 | 잃는 것 |
|---|---|
| auto-sync 끄기 | Argo CD의 self-heal |
| `desiredRevision`을 쓰지 않기 | Application이 엉뚱한 리비전에 sync됐을 때 알아차리는 검사 |
| `updateTargetRevision: true` | 프로모션마다 Kargo가 Application의 `targetRevision`을 고쳐 쓴다 |
| Stage 브랜치 | 프로모션에 렌더링 단계(`helm-template`, `kustomize-build`)를 한 번 추가해야 한다 |

글은 두 번째가 가장 싸고 대부분에게 맞는 해결책이라고 하면서도, 공유 포인터 자체를 없애는 것은 Stage 브랜치뿐이라며 이를 권한다. Stage 브랜치는 각 Application이 자기 브랜치의 HEAD를 따라가므로 auto-sync와 `desiredRevision` 검사를 모두 유지한다.

## 비교

Kargo처럼 환경 사이의 프로모션을 맡는 도구는 다음과 같다.

- **GitOps Promoter (argoproj-labs)**: 공통 base를 바꾸면 환경별 hydrated 매니페스트 브랜치로 PR을 열고, commit status 검사와 브랜치 보호 규칙을 통과하면 머지한다. 모델이 고정돼 단순하다. Kargo는 단계들을 DAG로 조립하는 툴킷이라 더 유연한 대신 설정할 것이 많다. Red Hat이 2026-11-17에 OpenShift GitOps의 Technology Preview로 포함했다([GitOps Promoter technology preview](https://developers.redhat.com/articles/2026/11/17/gitops-promoter-technology-preview)).
- **Telefonistka**: Wayfair Kubernetes 팀이 만든 GitHub 봇이다. 레포가 환경별 디렉터리로 나뉘어 있다는 전제에서, 한 환경에 머지된 변경을 다음 환경 디렉터리로 옮기는 PR을 연다. PR에 실제 클러스터 상태와의 diff를 코멘트로 단다. 웹훅 서버나 GitHub Action으로 실행한다([commercetools/telefonistka](https://github.com/commercetools/telefonistka)).
- **Codefresh GitOps**: 상용 제품이다. 기존 Argo CD 인스턴스 여러 개를 하나의 컨트롤 플레인에 연결하고, Environment와 Promotion Flow(순차 또는 병렬)를 정의해 테스트·정책 게이트를 통과한 변경만 다음 환경으로 보낸다. Runtime 0.13.4 이상이 필요하다([About promotions](https://codefresh.io/docs/docs/promotions/promotions-overview/)).
- **Octopus Deploy (Argo CD 연동)**: 상용 제품이다. Argo CD Application에 애너테이션으로 Octopus 프로젝트와 환경을 지정하면, Octopus가 릴리스를 승격하면서 대상 overlay에 이미지 태그를 커밋하고 Argo CD가 동기화한다. Argo CD를 쓰지 않는 배포도 같은 대시보드에서 본다. 2025-10 발표 당시 Octopus Cloud 고객 대상 EAP(Early Access Preview)였다([Argo CD deployments with Octopus](https://octopus.com/docs/argo-cd)).

역할이 일부만 겹치는 도구는 다음과 같다.

- **Argo CD Image Updater, Flux Image Automation**: 새 이미지 태그를 찾아 Git에 커밋하는 일만 한다. 환경 간 순서나 검증 게이트가 없다.
- **Argo Rollouts, Flagger**: 한 환경 안에서 canary·blue-green 배포를 한다. Kargo는 환경 사이를 옮기므로 범위가 겹치지 않고, 둘을 함께 쓰는 경우가 많다.

오픈소스 중에서는 GitOps Promoter와 Kargo가 주된 선택지이다. 환경이 dev → staging → prod처럼 일렬이고 PR과 브랜치 보호 규칙으로 승인하는 것으로 충분하면 GitOps Promoter가 낫다. 설정할 것이 적고 승인 이력이 PR로 남기 때문이다. 이미지와 config를 한 Freight로 묶어 옮기거나, fan-in처럼 여러 Stage를 모두 통과해야 다음으로 가거나, AnalysisTemplate으로 검증해야 하면 Kargo가 맞다. 상용 제품은 여러 Argo CD 인스턴스를 한곳에서 관리하고 승인 워크플로를 바로 써야 할 때 고려한다.

## 구성

Kargo 구성 전 먼저 확인할 것은 **환경마다 이미지를 따로 빌드하는지**이다. 태그가 `abc123-dev`, `abc123-prod`처럼 환경별로 다르면 dev에서 검증한 이미지와 prod에 배포되는 이미지가 서로 다른 아티팩트이다. Kargo의 전제는 Freight 하나를 그대로 다음 Stage로 옮기는 것이므로, 이득을 보려면 다음 중 하나가 필요하다.

1. 이미지를 한 번만 빌드하고 환경 차이는 런타임 설정으로 옮긴다(build once, deploy many). Kargo가 의도한 방식이다.
2. 환경별 빌드를 유지한다면 Warehouse를 환경마다 두고 태그 패턴으로 구분한다. 이때 dev 통과가 prod 이미지의 품질을 보장하지 않으므로, Kargo는 순서와 승인을 기록하는 도구에 그친다.

그 밖에 확인할 점:

- 서비스 수가 많으면 Project/Stage/Warehouse 리소스도 서비스 수에 비례해 늘어난다. PromotionTask로 공통 단계를 묶고, 리소스 생성은 기존 `config.json` 같은 메타데이터에서 생성하는 방식을 고려한다.
- 배포 알림(Slack)을 지금 CI나 Argo CD Notifications가 보내고 있다면, 오픈소스 Kargo에는 메시지 전송 단계가 없다(Enterprise 전용). `http` 단계로 웹훅을 직접 호출해야 한다(Custom Steps도 Enterprise 전용이다).

## 도입 사례

아래 사례 중 JumpCloud를 뺀 넷은 Akuity가 자사 사이트에 올린 고객 사례라서, 수치를 Kargo에 유리하게 골랐을 수 있다.

- **Meta** Cloud Foundation 팀(엔지니어 15명 이상, 쿠버네티스 클러스터 약 100개)은 인프라와 앱 배포를 모두 Terraform으로 했다. 그래서 Helm values 한 줄을 바꿔도 인프라 변경과 같은 Terraform 워크플로를 거쳤고, 다른 릴리스 하나가 멈추면 관계없는 릴리스 수십 개가 함께 밀렸다. Terraform apply가 성공해도 앱이 정상인지는 확인하지 않았다. 앱마다 Kargo 프로모션과 health check를 따로 두자 일상적인 앱 배포가 4시간 이상에서 몇 분으로 줄었다고 KubeCon NA 2026에서 발표했다([How Meta Ships App Updates in Minutes with Kargo and Argo CD](https://akuity.io/blog/how-meta-ships-app-updates-in-minutes-with-kargo-and-argo-cd), 2026-11-25). 초기 테스트에서는 Kargo가 Argo CD의 릴리스 설정을 직접 바꿨는데, 그러자 무엇이 실행돼야 하는지가 Git에 온전히 남지 않아 복구가 Argo CD의 live 설정과 Kargo 이력에 의존하게 됐다. 그래서 Kargo가 앱과 클러스터마다 릴리스 전체를 Git에 쓰고 Argo CD가 그것을 따라가도록 바꿨다. [대표 패턴](#대표-패턴)에서 문서가 운영 환경에 쓰지 말라고 한 Pseudo-GitOps가 실제로 문제가 된 사례이다.
- **Deutsche Telekom** 개발팀 약 40개, 마이크로서비스 500개 규모의 사내 플랫폼이다([Case Study: Deutsche Telekom](https://akuity.io/case-studies/deutsche-telekom)). Kargo가 이미지 버전과 Git 커밋을 묶어 Helm 템플릿을 렌더링한 뒤 GitLab MR(Merge Request)을 연다. 리뷰어는 차트 의존성 안에서 바뀐 부분까지 실제로 클러스터에 들어갈 매니페스트로 보고, 승인은 GitLab의 리뷰 규칙이 맡는다. 대신 MR이 많아져서 리뷰를 빨리 하고 리뷰어를 제대로 지정해야 릴리스가 멈추지 않는다고 팀이 직접 밝혔다. 기능 테스트용 임시 환경은 Kargo를 거치지 않고, MR에 레이블이 붙으면 Argo CD ApplicationSet이 만들고 MR이 닫히거나 만료되면 지운다.
- **PolyAI** Spinnaker에서 옮겨 왔다([Case Study: Poly AI](https://akuity.io/case-studies/poly-ai)). 한 프런트엔드 서비스는 Verification이 AnalysisTemplate으로 GitHub Actions의 Playwright 테스트를 실행하고, 실패하면 다음 Stage로 가지 못한 채 Slack으로 담당자에게 알린다. DB 마이그레이션은 같은 Project 안의 별도 파이프라인으로 프로모션해서 스키마 변경과 앱 릴리스가 따로 움직인다. 이 파이프라인은 마이그레이션을 대상 환경에 지금 배포된 앱 코드와 함께 테스트하므로, 실행 중인 앱이 아직 쓰는 컬럼을 지우는 변경을 잡아낸다. 외부 의존성에 붙는 테스트가 일시적인 오류로 실패하면 사람이 들여다봐야 한다는 한계도 적었다.
- **JumpCloud** Warehouse가 GitHub 릴리스 태그를 구독한다([Kargo at JumpCloud](https://medium.com/jumpcloud-engineering/kargo-at-jumpcloud-a366a14e6ac1), 2025-07-09). prod 앞에 pause gate Stage를 두고, PR의 GitHub 레이블로 자동 배포할지 사람이 시작할지를 고른다. Kargo가 처리한 릴리스의 46%가 자동 배포로 표시됐다. 레포에 `kargo-enabled` topic이 있을 때만 Stage가 진행하게 해서, 개발자가 topic을 떼면 파이프라인을 바로 멈출 수 있다. Kargo 자신도 공개 Helm 차트 릴리스를 구독해 dev와 prod로 프로모션한다.
- **Cisco ThousandEyes** Kargo Enterprise로 앱 2,500개 이상을 환경 25개에 프로모션한다([Cisco ThousandEyes Automates Promotions for 2,500 Apps](https://akuity.io/case-studies/cisco-thousandeyes)). 전에는 변경 하나를 모든 환경에 반영하려면 PR 수십 개를 열고 관리해야 했다.

다섯 곳 중 네 곳은 Kargo 리소스를 사람이 직접 쓰지 않고 생성한다. Meta는 개발자가 짧은 `pipeline.yaml`을 쓰면 사내 도구가 Kargo와 Argo CD 매니페스트를 만들고, Deutsche Telekom은 서비스를 추가하면 템플릿이 환경과 Stage를 만든다. JumpCloud는 서비스마다 `values.yaml`만 추가하면 Helm 차트와 Argo CD application generator가 Project와 리소스를 만들고, Cisco ThousandEyes는 Backstage 템플릿과 GitHub 자동화로 새 서비스를 등록한다. [구성](#구성)에서 말한 것처럼 서비스 수에 비례해 늘어나는 리소스를 손으로 관리하지 않는 것이다.

## 비판과 한계

- **외부 이벤트 연동** Viktor Farcic은 v1.0이 나온 직후 오픈소스 Kargo를 써 보고 아이디어는 훌륭하지만 실행이 부족하다고 평가했다([Argo CD GitOps Promotions with Kargo (by Akuity): A Brilliant Idea with Flawed Execution?](https://devopstoolkit.live/ci-cd/argo-cd-gitops-promotions-with-kargo-by-akuity-a-brilliant-idea-with-flawed-execution/index.html), 2024-11-25). 가장 큰 불만은 Kargo가 이벤트를 받지도 보내지도 않아서, 다른 워크플로 도구와 엮으려면 사람이 직접 실행해야 한다는 점이었다. 그 밖에 퀵스타트가 동작하지 않았고(세 Stage가 같은 `stages/test` Kustomize 디렉터리를 써서 Service가 충돌했다), 렌더링 결과를 Stage 브랜치에 두는 것 말고 다른 방법이 문서에 없고(지금 FAQ는 `main` 안의 디렉터리에 둬도 된다고 밝힌다), UI에서 만든 리소스가 Git을 거치지 않고 클러스터에 바로 생긴다고 지적했다. 이후 `http` 단계(v1.1.0, 2024-12), ProjectConfig의 `webhookReceivers`(v1.6.0, 2025-06), v1.11의 이벤트 기반 프로모션이 추가됐다. 다만 `webhookReceivers`는 Warehouse의 탐색을 앞당길 뿐이고, v1.11은 `git-wait-for-pr`처럼 이미 실행 중인 Promotion을 폴링 대신 이벤트로 깨울 뿐이다. 외부 이벤트로 프로모션을 시작하거나 Kargo가 이벤트를 내보내는 기능은 v1.12 릴리스 노트에도 보이지 않는다.
- **서비스가 많을 때의 운영** 고객마다 Project 하나에 앱 40~50개를 두는 사용자가 세 가지 불만을 남겼다([Discussion #3584: Handling of large scale installations](https://github.com/akuity/kargo/discussions/3584), 2025-02-28). Freight 타임라인이 앱 50개의 아티팩트를 모두 보여 줘서 필터 없이는 쓸 수 없고, 여러 앱을 한 번에 프로모션할 수 없고, 한 Project 안에서 병렬 파이프라인을 두면 Stage 이름을 모두 다르게 지어야 한다. 메인테이너 답변은 없다. Freight 타임라인 재설계(#8073)는 v2.0 마일스톤으로 닫혔고, 일괄 프로모션 요청(#7027)은 아직 열려 있다. Stage 이름 제약은 Stage가 Namespace 범위 리소스라서 생기는 것으로 보인다(추론).
- **루프가 없는 이유** 모노레포의 서비스 여러 개를 한 파이프라인에서 루프로 처리하게 해 달라는 요청에, 메인테이너 Kent Rancourt는 두 가지 이유로 답했다([Discussion #3203](https://github.com/akuity/kargo/discussions/3203)). 기술적으로는 `promotionTemplate`이 Promotion마다 바뀌지 않는 실행 계획으로 복사되고 엔진과 UI가 단계 목록이 유한하고 미리 정해져 있다고 가정하므로, 루프를 넣으려면 실행 전에 모두 펼쳐야 한다. 설계 관점에서는 다음과 같이 답했다.

  > I think the desire for a loop is a symptom of a poorly conceived process. If I have some *large* number of microservices, is it *really* my desire to move image versions or config changes for *all of them* through a single pipeline as a unit? *Most likely not,* because if it were I'd be missing out on some of the biggest benefits of a microservice architecture.
  > — Kent Rancourt, 2024-12-31

  대안은 서비스마다 파이프라인을 두고 공통 단계를 [PromotionTask](#promotiontask와-clusterpromotiontask)로 재사용하는 것이다. 요청자는 "그렇다면 Kargo는 이 규모를 감당할 준비가 안 됐다"고 반박했고, 논의는 결론 없이 열려 있다.
- **검증 지연** v1.8에서 Argo CD는 Healthy·Synced인데 Kargo가 10~15분을 기다려 사람이 프로모션을 강제로 넘긴다는 사용자 보고가 있었다([Issue #5431: Potential Orchestration Issues in 1.8](https://github.com/akuity/kargo/issues/5431), 2025-11-27). Rancourt의 설명은 이렇다. Kargo는 App의 마지막 operation이 끝난 지 10초가 안 됐으면 App이 보고한 health를 믿지 않고 Unknown으로 본다([argocd.go, v1.9.6](https://github.com/akuity/kargo/blob/v1.9.6/pkg/health/checker/builtin/argocd.go#L240-L253)). auto-sync 같은 다른 주체가 같은 App을 계속 sync하면 이 10초가 계속 새로 시작되므로 Unknown이 이어진다. Rancourt는 재시도 간격이 너무 빨리 늘어나는 것도 원인으로 들었다. 기여자 FrancoisPoinsot가 찾은 바로는, 컨트롤러가 쓰는 controller-runtime의 기본 backoff가 5ms에서 두 배씩 최대 1000초까지 늘어나서, 빠르게 16번 실패하면 다음 재시도가 약 2.7분 뒤로 밀린다. v1.10.0([#5995](https://github.com/akuity/kargo/pull/5995))에서 10초 규칙을 없앴다. 지금은 Argo CD가 마지막 operation이 끝난 뒤에 다시 reconcile했으면(`status.reconciledAt`이 `operationState.finishedAt`보다 늦으면) health를 믿고, 아니면 hard refresh를 요청한다([argocd.go, v1.12.6](https://github.com/akuity/kargo/blob/v1.12.6/pkg/health/checker/builtin/argocd.go#L218-L246)).
- **재해 복구** Rancourt는 Kargo가 지워졌을 때 무엇을 잃는지 이렇게 답했다([Discussion #3126: Disaster / Recovery when Kargo gets deleted](https://github.com/akuity/kargo/discussions/3126), 2025-01-08). Argo CD App을 Git에 쓰지 않고 직접 바꾸는 식의 지름길 없이 GitOps를 했다면, Kargo 리소스를 모두 잃어도 환경은 멀쩡하다. 잃는 것은 지난 Freight와 Stage `status`에 남은 이력이고, 이것은 되살릴 수 없다. Freight는 원래 GC로 지워지는 일회용 리소스이고, 사용자가 정의한 프로모션 과정을 거꾸로 따라가 지금 상태를 추론할 방법도 없기 때문이다. 그래서 Kargo가 도는 클러스터를 Velero나 Kasten으로 백업하라고 권한다. [Promotion](#promotion)의 GC 때문에 오래된 이력은 백업과 별개로 사라진다.
- **커스텀 단계** 외부 HTTP·gRPC 서비스를 단계로 호출하게 해 달라는 제안에 Rancourt는 이렇게 답했다([Issue #2996](https://github.com/akuity/kargo/issues/2996), 2024-12-04). 프로모션 단계들은 레포 clone, 파일 수정 같은 일을 파일시스템의 같은 작업 공간에서 하므로, Argo CD의 CMP(Config Management Plugin)처럼 외부 API를 부르는 방식은 그 작업 공간에 접근하지 못해 쓸모가 없다. 이후 Jesse Suen은 컨테이너 기반 확장이 가장 유력하지만 멀티테넌트 환경에서 안전하게 구현하기가 가장 어렵고, Kargo는 범용 자동화 플랫폼이나 CI가 되려는 것이 아니라고 덧붙였다. v1.10에 나온 Enterprise 전용 [Custom Steps](#내장-단계)가 이 방식이다. 사용자 이미지를 프로모션 Pod 안에서 실행하고 다른 단계와 같은 작업 디렉터리를 쓴다.

비판 대부분은 서비스가 많을 때 드러난다. Kargo는 서비스마다 파이프라인을 두는 모델이어서 Project·Stage·Warehouse가 서비스 수만큼 늘어나는데, UI와 일괄 작업이 그 규모를 따라가지 못한 것이다. [도입 사례](#도입-사례)의 회사들이 Kargo 리소스를 생성기로 만드는 것도 같은 이유이다.

## 최근 동향 (2026-12 기준)

- v1.9 (2026-01): REST API, Verification 실시간 로그 스트리밍. `semverConstraint` 제거 → `constraint`.
- v1.10 (2026-04): Custom Steps(Enterprise 전용), HTTP 알림. `freightMetadata`의 두 번째 인자 제거(하위 호환 깨짐).
- v1.11 (2026-07): 수동 프로모션 시 해당 출처의 자동 프로모션을 일시 정지(hold). PR 머지 등 이벤트가 나면 폴링을 기다리지 않고 프로모션을 이어 간다.
- v1.12.6 (2026-11-17): Warehouse 웹훅이 구독 설정을 스키마로 엄격하게 검증한다. 기존 Warehouse는 계속 동작하지만, 다음 spec 변경 때 잘못된 필드가 있으면 거부된다.
- v2.0 예정: v1.13은 없고 다음 마이너 릴리스가 v2.0이다. 상태 저장 방식과 변경 감지 방식을 바꿔 대규모 설치를 감당하는 것이 목적이고, 사용자 워크플로와 기존 리소스는 그대로 동작한다고 한다.
- Kargo Enterprise에 여러 클러스터에 같은 릴리스를 배포하는 Fleet Management가 private beta로 추가됐다(2026-10).

---
참고

- <https://kargo.akuity.io/concepts/>
- <https://docs.kargo.io/user-guide/core-concepts/>
- <https://docs.kargo.io/user-guide/how-to-guides/working-with-projects>
- <https://docs.kargo.io/user-guide/how-to-guides/working-with-warehouses>
- <https://docs.kargo.io/user-guide/how-to-guides/working-with-freight>
- <https://docs.kargo.io/user-guide/how-to-guides/working-with-stages>
- <https://docs.kargo.io/user-guide/reference-docs/promotion-tasks>
- <https://github.com/akuity/kargo/blob/v1.12.4/api/v1alpha1/promotion_types.go>
- <https://github.com/akuity/kargo/blob/v1.12.6/charts/kargo/values.yaml>
- <https://github.com/akuity/kargo/blob/v1.12.6/api/v1alpha1/target_types.go>
- <https://github.com/akuity/kargo/blob/v1.12.6/api/v1alpha1/promotion_request_types.go>
- <https://github.com/akuity/kargo/blob/d35f3dfcc90014d0a709dd80ed04352a074d6765/api/v1alpha1/promotion_rollout_types.go>
- <https://github.com/akuity/kargo/pull/7436>
- <https://github.com/akuity/kargo/pull/8280>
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
- <https://akuity.io/blog/how-meta-ships-app-updates-in-minutes-with-kargo-and-argo-cd>
- <https://akuity.io/case-studies/deutsche-telekom>
- <https://akuity.io/case-studies/poly-ai>
- <https://medium.com/jumpcloud-engineering/kargo-at-jumpcloud-a366a14e6ac1>
- <https://akuity.io/case-studies/cisco-thousandeyes>
- <https://devopstoolkit.live/ci-cd/argo-cd-gitops-promotions-with-kargo-by-akuity-a-brilliant-idea-with-flawed-execution/index.html>
- <https://github.com/akuity/kargo/discussions/3584>
- <https://github.com/akuity/kargo/discussions/3203>
- <https://github.com/akuity/kargo/issues/5431>
- <https://github.com/akuity/kargo/pull/5995>
- <https://github.com/akuity/kargo/blob/v1.9.6/pkg/health/checker/builtin/argocd.go>
- <https://github.com/akuity/kargo/discussions/3126>
- <https://github.com/akuity/kargo/issues/2996>
- <https://akuity.io/blog/kargo-stage-unhealthy-argo-cd-shared-branch>
