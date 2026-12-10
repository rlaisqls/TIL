Argo Rollouts는 Deployment 대신 쓰는 `Rollout` CRD와 그 컨트롤러이다. 한 클러스터 안에서 새 버전으로 트래픽을 얼마나, 언제 넘길지를 canary나 blue-green 방식으로 정하고, 메트릭을 조회해 배포를 계속할지 되돌릴지를 자동으로 판단한다. 아래 내용은 v1.11.0의 문서와 소스 기준이다.

## 배경

Deployment의 RollingUpdate는 readiness probe를 통과한 Pod부터 차례로 바꾼다([RollingUpdate](../../개념/object/RollingUpdate.md)). Rollouts 문서는 이 방식의 한계를 다음과 같이 든다([Why Argo Rollouts?](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/index.md)).

- 진행 속도를 세밀하게 조절할 수 없다.
- 새 버전으로 가는 트래픽 비율을 Pod 수와 따로 정할 수 없다.
- readiness probe로는 부하 검사나 배포 때 한 번만 돌리는 검사를 할 수 없다.
- 외부 메트릭을 조회해 새 버전을 검증할 수 없다.
- 진행을 멈출 수는 있지만, 스스로 중단하고 되돌리지는 못한다.

Deployment는 "Pod가 떴는가"만 확인하고 "새 버전이 요청을 제대로 처리하는가"는 확인하지 않는다. Rollouts는 후자를 메트릭 쿼리로 선언하게 하고, 그 결과에 따라 컨트롤러가 진행과 중단을 정한다.

## 동작 방식

Rollout은 Deployment와 같은 Pod 템플릿(`spec.template`)을 쓰고, 컨트롤러가 ReplicaSet을 직접 만들고 늘리고 줄인다. `spec.template`이 바뀌면 새 ReplicaSet을 만들어 `spec.strategy`에 적힌 순서대로 옮겨 가고, 끝까지 가면 새 ReplicaSet을 stable로 표시한다. 진행 중에 템플릿이 또 바뀌면 진행 중이던 ReplicaSet을 줄이고 최신 템플릿으로 다시 시작한다. 처음 만들 때는 옮겨 갈 이전 버전이 없으므로 전략을 무시하고 전체 Pod를 바로 띄운다([FAQ](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/FAQ.md)).

Deployment를 Rollout으로 바꾸기 어렵다면 Rollout의 `spec.workloadRef`로 기존 Deployment를 참조할 수 있다. 이때 Pod 템플릿은 Deployment에서 가져오고, Deployment는 `scaleDown` 값(`never`, `onsuccess`, `progressively`)에 따라 줄어든다([Migrating to Rollouts](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/migrating.md)).

Kubernetes가 기본으로 제공하는 Recreate와 RollingUpdate는 [Deployment Strategy](../../개념/object/Deployment%20Strategy.md)에 정리돼 있다. Rollouts는 그 위에 아래 두 전략을 더한다.

### Canary

`steps`에 `setWeight`(새 버전으로 보낼 비율)와 `pause`(대기)를 나열한다. `pause`에 `duration`이 없으면 `kubectl argo rollouts promote`로 풀어 줄 때까지 멈춘다.

트래픽 라우터를 연결하지 않으면 비율을 Pod 수로만 맞춘다. replicas가 10이고 `setWeight: 10`이면 새 ReplicaSet 1개, 기존 ReplicaSet 9개가 되고, Service가 Pod 수에 비례해 요청을 나눈다([Canary](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/features/canary/index.md)). 그래서 replica가 적으면 1% 같은 비율은 만들 수 없다.

Istio, NGINX Ingress, AWS ALB, Gateway API(플러그인) 같은 트래픽 라우터를 연결하면 컨트롤러가 라우터의 가중치를 직접 고치므로 비율이 Pod 수와 상관없어진다. 이때 stable ReplicaSet은 진행 내내 원래 크기를 유지한다([Traffic Management](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/features/traffic-management/index.md)). 중단되면 트래픽을 곧바로 stable로 돌려야 하는데, 그 순간 stable이 100% 트래픽을 받을 만큼 떠 있어야 하기 때문이다. 대신 진행 중에는 Pod가 평소보다 많이 뜬다(v1.1부터는 `dynamicStableScale`로 줄일 수 있다).

### Blue-green

`activeService`와 `previewService` 두 Service를 두고, 컨트롤러가 각 Service의 selector에 ReplicaSet 해시를 넣어 어느 ReplicaSet을 가리킬지 바꾼다([BlueGreen](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/features/bluegreen.md)). 새 ReplicaSet이 준비되면 preview가 먼저 새 버전을 가리키고, 승격하면 active도 새 버전으로 넘어간다. `autoPromotionEnabled: false`면 승격 직전에 멈춰 사람이 확인할 때까지 기다린다.

옛 ReplicaSet은 승격 직후 지우지 않고 `scaleDownDelaySeconds`(기본 30초)가 지난 뒤에 줄인다. Service selector가 바뀌어도 모든 노드의 iptables 규칙이 갱신될 때까지는 옛 Pod로 요청이 가기 때문이다. 이 시간 안에 옛 매니페스트를 다시 적용하면 컨트롤러는 새 ReplicaSet을 만들지 않고 selector만 되돌린다(fast rollback).

## 분석

분석에 쓰는 리소스는 다음과 같다([Analysis](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/features/analysis.md)).

| 리소스 | 역할 |
|---|---|
| AnalysisTemplate | 어떤 메트릭을 어떤 주기로 조회하고, 어떤 값이면 성공이나 실패인지 정의한다. 인자를 받는다. |
| ClusterAnalysisTemplate | Namespace에 묶이지 않는 AnalysisTemplate이다. |
| AnalysisRun | 템플릿을 실행한 인스턴스이다. Job처럼 끝나고, `Successful`, `Failed`, `Inconclusive` 중 하나가 된다. |
| Experiment | 분석용 ReplicaSet을 정해진 시간만 띄운다. baseline과 canary를 같은 조건으로 띄워 메트릭을 비교할 때 쓴다. |

AnalysisRun의 결과에 따라 Rollout은 다음처럼 움직인다.

- **Successful** 다음 단계로 진행한다.
- **Failed** Rollout을 중단(abort)한다. canary 가중치를 0으로 돌리고, 트래픽을 stable로 되돌리며, Rollout은 `Degraded`가 된다.
- **Inconclusive** 현재 단계에서 멈추고 사람이 재개나 중단을 고를 때까지 기다린다. 성공 조건과 실패 조건 사이의 값이 나왔을 때처럼 기계가 판단하기 애매한 결과를 사람에게 넘기려고 둔 상태이다.

분석은 canary의 `analysis`(단계가 진행되는 동안 배경에서 계속 실행), `steps` 안의 `analysis` 단계(끝날 때까지 다음 단계로 가지 않음), blue-green의 `prePromotionAnalysis`와 `postPromotionAnalysis`에 붙일 수 있다.

Prometheus로 성공률을 5분마다 재서 95% 미만이 세 번 나오면 실패로 보는 문서 예시를 줄인 것이다. Prometheus 쿼리 결과는 벡터로 오기 때문에 `result[0]`로 첫 값을 꺼낸다. PromQL과 데이터 모델은 [prometheus](../../../Monitoring/prometheus/prometheus.md) 노트에 있다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  args:
    - name: service-name
  metrics:
    - name: success-rate
      interval: 5m
      successCondition: result[0] >= 0.95
      failureLimit: 3
      provider:
        prometheus:
          address: http://prometheus.example.com:9090
          query: |
            sum(irate(istio_requests_total{destination_service=~"{{args.service-name}}",response_code!~"5.*"}[5m]))
            /
            sum(irate(istio_requests_total{destination_service=~"{{args.service-name}}"}[5m]))
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: guestbook
spec:
  # replicas, selector, template은 Deployment와 같다
  strategy:
    canary:
      analysis:
        templates:
          - templateName: success-rate
        startingStep: 2 # setWeight: 40부터 분석을 시작한다
        args:
          - name: service-name
            value: guestbook-svc.default.svc.cluster.local
      steps:
        - setWeight: 20
        - pause: {duration: 10m}
        - setWeight: 40
        - pause: {duration: 10m}
        - setWeight: 80
        - pause: {duration: 10m}
```

`failureLimit`의 기본값은 0이라서, 따로 적지 않으면 측정이 한 번만 실패해도 분석 전체가 실패한다. v1.8부터는 `consecutiveSuccessLimit`으로 "연속 N번 성공하면 통과"라는 조건도 걸 수 있다. 새 메트릭 제공자는 코어에 더 받지 않고 플러그인으로만 추가한다.

### 롤백과 Git

Rollouts는 Git을 읽지도 쓰지도 않는다([FAQ](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/FAQ.md)). Argo CD로 버전 N+1을 배포했다가 분석이 실패하면 다음 상태가 된다.

1. Rollouts가 트래픽과 ReplicaSet을 버전 N으로 되돌린다. 실제로 서비스되는 것은 N이다.
2. 클러스터의 Rollout 리소스 spec은 여전히 N+1이고, Git도 N+1이다.
3. Argo CD가 보기에 Git과 클러스터 spec이 같으므로 다시 sync해도 아무 일도 일어나지 않는다. Application은 `Degraded`로 표시된다.

문서가 권하는 대응은 원인을 고쳐 다음 버전을 배포하는 roll-forward이다. Git까지 되돌리고 싶다면 Rollouts 바깥의 시스템이 그 커밋을 만들어야 한다. 이전 매니페스트를 다시 적용하면 기본적으로는 새 배포처럼 단계와 분석을 처음부터 다시 거친다. v1.4부터 `rollbackWindow.revisions`를 정해 두면 그 범위 안의 이전 리비전으로 돌아갈 때 단계를 건너뛴다([Rollback Windows](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/features/rollback.md)).

## Kargo와 비교

[Kargo](./Kargo.md)는 dev → staging → prod처럼 환경 사이에서 무엇을 옮길지를 다루고, Rollouts는 한 환경 안에서 새 버전에 트래픽을 어떻게 넘길지를 다룬다. Rollouts 문서도 스스로의 범위를 "Deployment 하나, 클러스터 하나"로 한정하고, 여러 서비스나 여러 클러스터를 묶어 배포하는 일은 범위 밖이라고 적는다([Best Practices](https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/best-practices.md)). 같은 문서는 15~20분, 길어도 1~2시간 안에 끝나는 배포에 맞춰 설계됐다고 밝힌다. 새 버전을 며칠씩 띄워 두고 지켜보는 일은 환경 단위 프로모션 쪽이 맡는 편이 맞다.

| 기준 | Kargo | Argo Rollouts |
|---|---|---|
| 범위 | 여러 Stage(환경) 사이 | 한 클러스터의 Rollout 하나 |
| 바꾸는 것 | gitops 레포 커밋, Argo CD sync | ReplicaSet 수, Service selector, 라우터 가중치 |
| 판단 시점 | 프로모션 뒤 Stage가 Healthy가 된 다음 | 배포 도중, 트래픽을 옮기는 단계마다 |
| 실패하면 | Freight가 그 Stage에서 검증되지 않아 다음 Stage로 가지 못한다 | 중단하고 트래픽을 stable로 돌린다 |
| Git | 커밋한다 | 읽지도 쓰지도 않는다 |

두 도구는 AnalysisTemplate을 함께 쓴다. Kargo 설치 문서는 Argo Rollouts를 사전 요구 사항으로 들면서, Verification이 내부적으로 Rollouts의 AnalysisTemplate과 AnalysisRun을 쓰고 애플리케이션 배포는 Rollouts를 쓰지 않아도 된다고 적는다([Basic Installation, v1.12.8](https://github.com/akuity/kargo/blob/v1.12.8/docs/docs/40-operator-guide/10-basic-installation.md)). Kargo 소스에는 Rollouts 타입의 stub만 있고, 차트의 `controller.rollouts.controllerInstanceID`는 Rollouts 컨트롤러가 자기 몫을 고를 때 쓰는 `argo-rollouts.argoproj.io/controller-instance-id` 레이블을 AnalysisRun에 붙이는 설정이다([values.yaml, v1.12.8](https://github.com/akuity/kargo/blob/v1.12.8/charts/kargo/values.yaml)). 이 두 가지로 보아 Kargo는 AnalysisRun을 만들고 결과만 지켜보며, 측정은 Rollouts 컨트롤러가 한다(추론). Rollouts CRD가 없으면 Kargo는 시작할 때 이 연동을 끄고, 그 상태에서 Analysis로 Stage를 검증하려 하면 실패한다. 그래서 트래픽 제어에 Rollouts를 쓰지 않더라도 Kargo Verification을 쓰려면 Rollouts를 분석 엔진으로 설치해야 한다.

둘을 함께 쓰면 prod 배포는 이렇게 흘러간다. Kargo가 prod 매니페스트의 이미지 태그를 커밋하고 Argo CD로 sync하면, Rollout의 `spec.template`이 바뀌어 Rollouts가 canary 단계를 진행한다. 분석이 실패하면 Rollouts가 트래픽을 되돌리고 Rollout이 `Degraded`가 되며, Argo CD Application도 `Degraded`가 된다. Kargo는 Stage가 Healthy가 된 뒤에 Verification을 돌리므로, 이 Freight는 prod에서 검증된 것으로 기록되지 않을 것이다. Git에는 실패한 태그가 남아 있으므로, Git까지 되돌리려면 Kargo로 이전 Freight를 다시 프로모션하면 된다. Freight가 검증되지 않는다는 부분과 이전 Freight로 되돌리는 방법은 두 문서의 설명을 이어 붙인 추론이고, 직접 실행해 확인하지는 않았다.

## Flagger와 비교

같은 문제를 푸는 가장 가까운 도구는 Flux 프로젝트의 Flagger(v1.45.0)이다. 차이는 사용자가 Git에 무엇을 두느냐에서 난다.

- **Flagger** 사용자는 평소처럼 Deployment를 Git에 두고 고친다. Flagger는 `<이름>-primary` Deployment와 Service 세 개(`<이름>`, `<이름>-primary`, `<이름>-canary`)를 따로 만들고, 분석을 통과하면 원래 Deployment의 내용을 primary로 복사한다. 평소에는 원래 Deployment를 0으로 줄여 둔다([How it works](https://docs.flagger.app/usage/how-it-works)).
- **Argo Rollouts** Deployment를 Rollout으로 바꾸거나 `workloadRef`로 참조해야 한다. 대신 Git에 있는 Rollout이 곧 배포 절차의 정의이고, 단계와 분석이 그 안에 적힌다.

Flagger는 기존 매니페스트를 바꾸지 않아도 되지만, 실제로 트래픽을 받는 primary Deployment는 Git에 없는 리소스가 된다. Rollouts는 리소스 종류를 바꿔야 하는 대신 Git의 정의와 클러스터에서 도는 리소스가 일치한다. Argo CD는 Rollout의 health를 Lua 스크립트로 해석하고 UI에서 resume 같은 액션을 실행할 수 있으므로, Argo CD를 쓰는 조직이라면 Rollouts 쪽이 연동이 자연스럽다. Flux와 Argo CD의 차이는 [Flux](../Flux.md)에 정리했다.

---
참고

- <https://github.com/argoproj/argo-rollouts/tree/v1.11.0/docs>
- <https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/FAQ.md>
- <https://github.com/argoproj/argo-rollouts/blob/v1.11.0/docs/features/analysis.md>
- <https://github.com/akuity/kargo/blob/v1.12.8/charts/kargo/values.yaml>
- <https://github.com/akuity/kargo/blob/v1.12.8/docs/docs/40-operator-guide/10-basic-installation.md>
- <https://docs.kargo.io/user-guide/how-to-guides/working-with-stages>
- <https://docs.flagger.app/usage/how-it-works>
