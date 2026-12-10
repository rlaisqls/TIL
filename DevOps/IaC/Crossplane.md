Crossplane은 Kubernetes 위에 control plane을 만드는 프레임워크이다. 클라우드 리소스(RDS 인스턴스, S3 버킷 등)를 Kubernetes 커스텀 리소스로 선언하면, 컨트롤러가 실제 클라우드 상태를 계속 그 선언에 맞춘다. 2025-10-28에 CNCF Graduated 프로젝트가 됐다([CNCF](https://www.cncf.io/projects/crossplane/)). 아래 설명은 v2.5.0 문서 기준이다.

Terraform은 사람이나 CI가 `terraform apply`를 실행한 순간에만 인프라를 바꾼다. apply가 끝난 뒤 누가 콘솔에서 보안 그룹을 고치면, 그 차이는 다음 `plan`을 돌릴 때까지 아무도 모른다. 이 실행 모델에서는 apply와 apply 사이에 생긴 [Configuration Drift](./Configuration%20Drift.md)를 잡지 못한다.

Crossplane은 인프라를 Kubernetes API 객체로 만들고, 컨트롤러가 그 객체를 주기적으로 외부 시스템과 비교해 차이를 되돌린다. Pod를 지우면 ReplicaSet이 다시 만드는 것과 같은 방식이 클라우드 리소스에도 적용된다. 인터페이스가 Kubernetes API이므로 RBAC, Namespace, kubectl, Argo CD 같은 GitOps 도구를 그대로 쓸 수 있다.

문서는 Crossplane의 핵심 가치를 "컨트롤러를 직접 짜지 않고 자기만의 커스텀 리소스를 만들 수 있게 하는 것"이라고 설명한다([What's Crossplane?](https://docs.crossplane.io/v2.5/whats-crossplane/)). 플랫폼 팀은 `App`이나 `Database` 같은 추상 API를 정의해 개발자에게 주고, 그 뒤에서 어떤 클라우드 리소스가 만들어질지는 플랫폼 팀이 정한다. 커스텀 리소스와 컨트롤러의 관계는 [CRD](../Kubernetes/개념/object/CRD.md) 노트에 정리돼 있다.

## 핵심 개념

| 객체 | 역할 |
|---|---|
| Provider | 특정 외부 시스템(AWS, GCP, GitHub 등)을 다루는 패키지이다. 설치하면 MR 정의와 그 MR을 조정하는 컨트롤러가 함께 들어온다. |
| Managed Resource (MR) | 외부 리소스 하나에 1:1로 대응하는 커스텀 리소스이다. 예를 들어 `Bucket` MR 하나가 S3 버킷 하나이다. |
| ManagedResourceDefinition (MRD) | Provider가 설치하는 MR 정의이다. 필요한 MR만 실제 CRD로 활성화한다. |
| CompositeResourceDefinition (XRD) | 새 커스텀 API의 스키마를 정의한다. |
| Composite Resource (XR) | XRD로 만든 API의 인스턴스이다. 사용자가 만드는 객체이다. |
| Composition | XR 하나가 어떤 리소스들로 펼쳐질지 정한다. 함수(Function) 파이프라인으로 쓴다. |

사용자가 XR을 만들면 Crossplane이 XR에 연결된 Composition의 함수 파이프라인을 실행하고, 함수가 돌려준 리소스(MR, Deployment 등)를 만든다. MR은 Provider 컨트롤러가 받아 실제 클라우드 API를 호출한다.

MRD가 생긴 이유는 CRD 수이다. 문서에 따르면 큰 Provider는 MR CRD를 100개 넘게 설치하고, CRD 하나가 API 서버 메모리를 약 3 MiB 쓰므로 Provider 하나가 300 MiB 이상을 차지할 수 있다([Managed Resource Definitions](https://docs.crossplane.io/v2.5/managed-resources/managed-resource-definitions/)). v2.5에서 MRD는 alpha이지만 기본으로 켜져 있다.

### v2 변경점

v2.0에서 객체 이름과 범위가 크게 바뀌었다([What's New in v2?](https://docs.crossplane.io/v2.5/whats-new/)).

- **Namespace 범위 XR** XRD API가 `apiextensions.crossplane.io/v2`로 올라가면서 `spec.scope`가 생겼고 기본값은 `Namespaced`이다. v1에서는 XR이 클러스터 범위였기 때문에, 개발자가 Namespace 안에서 XR을 요청하려면 Claim이라는 객체를 따로 만들어야 했다. XR 자체가 Namespace에 들어가면서 v2 방식 XR은 Claim을 지원하지 않는다. v1 XRD로 만든 XR은 `LegacyCluster` 범위로 동작하고 Claim도 계속 쓸 수 있다.
- **Namespace 범위 MR** MR도 Namespace 범위가 됐다. AWS Provider는 Namespace 범위 MR의 API 그룹에 `.m.`을 붙여 구분한다(`s3.aws.m.upbound.io`). 클러스터 범위 MR은 legacy 기능으로 남았고 나중에 제거될 예정이다.
- **아무 리소스나 합성** v1에서는 Deployment 같은 일반 Kubernetes 리소스를 합성하려면 provider-kubernetes의 `Object` MR로 감싸야 했다. v2에서는 Deployment, Service, 다른 오퍼레이터의 CR을 XR이 직접 합성한다.
- **패치 방식 Composition 제거** v1.17에서 deprecated된 native patch-and-transform이 빠지고 함수 파이프라인(`mode: Pipeline`)만 남았다. 같은 문법이 필요하면 `function-patch-and-transform` 함수를 쓴다.

### 조정 주기

MR 컨트롤러는 MR의 `spec` 변경은 Kubernetes watch로 바로 알지만, 외부 시스템의 변경은 폴링으로만 알 수 있다([Crossplane Pods](https://docs.crossplane.io/v2.5/guides/pods/)). 즉 콘솔에서 누가 바꾼 설정은 다음 폴링 때 되돌아간다.

폴링 주기는 어느 문서를 보느냐에 따라 다르게 적혀 있다. Crossplane 문서는 기본 폴링 주기를 1분이라고 쓰고, Crossplane 코어의 플래그 기본값도 `--poll-interval=1m`, `--sync-interval=1h`이다([core.go, v2.5.0](https://github.com/crossplane/crossplane/blob/90f0698999e9537bc59774f1d9ba541ce112ba55/cmd/crossplane/core/core.go#L114-L115)). 그런데 MR을 실제로 조정하는 것은 Provider 파드이고, provider-upjet-aws v2.10.0은 `--poll` 기본값이 `10m`이다([zz_main.go, v2.10.0](https://github.com/crossplane-contrib/provider-upjet-aws/blob/829a84d316882d938739ba0422f4fc5dea51b9aa/cmd/provider/monolith/zz_main.go#L87-L88)). 드리프트를 되돌리는 데 걸리는 시간은 Provider마다 확인해야 한다. 리소스별로는 `crossplane.io/poll-interval` 주석으로 바꿀 수 있다.

## 예시

Namespace 범위 S3 버킷 MR이다. 이 객체를 적용하면 AWS Provider가 `us-east-2`에 버킷을 만들고, 이후 폴링 때마다 실제 버킷 설정을 `forProvider`와 비교한다.

```yaml
apiVersion: s3.aws.m.upbound.io/v1beta1
kind: Bucket
metadata:
  namespace: default
  generateName: my-bucket
spec:
  forProvider:
    region: us-east-2
```

`managementPolicies`로 컨트롤러가 할 수 있는 일을 제한할 수 있다. `["Observe"]`만 주면 기존 리소스를 읽기만 하고, `Delete`를 빼면 MR을 지워도 외부 리소스는 남는다([Managed Resources](https://docs.crossplane.io/v2.5/managed-resources/managed-resources/)).

## Terraform과 비교

| 기준 | [Terraform](./Terraform/Terraform.md) | Crossplane |
|---|---|---|
| 실행 시점 | 사람이나 CI가 `plan`/`apply`를 실행할 때 | 컨트롤러가 상시 조정 |
| 드리프트 대응 | 다음 `plan`에서 발견, `apply`로 되돌림 | 다음 폴링에서 자동으로 되돌림 |
| 상태 저장 | state 파일(S3 등 backend) | Kubernetes API 서버(etcd) |
| 변경 미리보기 | `plan`이 실제 인프라와의 차이를 보여줌 | `crossplane composition render`가 Composition이 만들 리소스를 보여줄 뿐, 클라우드와의 차이는 보여주지 않음 |
| immutable 필드 변경 | 리소스를 지우고 다시 만듦 | 변경을 적용하지 않음. MR을 지울 때만 외부 리소스를 지움 |
| 실행 환경 | CLI 하나 | Kubernetes 클러스터 |

immutable 필드를 다루는 방식의 차이는 Crossplane 문서가 직접 비교한 내용이다([Managed Resources](https://docs.crossplane.io/v2.5/managed-resources/managed-resources/)). RDS의 `region`처럼 바꿀 수 없는 필드를 수정하면 Terraform은 replace 계획을 세우지만, Crossplane은 `forProvider`가 바뀌었다는 이유로 리소스를 지우지 않는다. 실수 한 번으로 DB가 다시 만들어지는 일은 없지만, 선언과 실제가 다른 상태로 남는다.

Crossplane이 Terraform과 완전히 분리된 것도 아니다. AWS, Azure, GCP 공식 Provider는 Upjet으로 Terraform provider를 감싸서 생성한 것이다([Upjet](https://github.com/crossplane/upjet)). 리소스 스키마와 클라우드 API 호출 로직은 Terraform provider의 것을 쓰고, 그 위의 실행 모델만 Kubernetes 컨트롤러로 바뀐 셈이다.

선택 기준은 "변경 전에 사람이 차이를 확인해야 하는가"와 "Kubernetes 클러스터를 운영할 수 있는가"이다. Crossplane에는 `plan`에 해당하는 단계가 없어서 매니페스트가 클러스터에 들어가는 순간 변경이 시작된다. 그래서 Crossplane을 쓰는 팀은 리뷰 단계를 Git PR과 GitOps 도구로 옮긴다(추론). Crossplane이 돌아갈 관리 클러스터 자체는 Crossplane 밖에서 만들어야 한다.

---
참고

- <https://docs.crossplane.io/v2.5/whats-crossplane/>
- <https://docs.crossplane.io/v2.5/whats-new/>
- <https://docs.crossplane.io/v2.5/managed-resources/managed-resources/>
- <https://docs.crossplane.io/v2.5/managed-resources/managed-resource-definitions/>
- <https://docs.crossplane.io/v2.5/guides/pods/>
- <https://docs.crossplane.io/cli/v2.5/command-reference/>
- <https://github.com/crossplane/crossplane/blob/90f0698999e9537bc59774f1d9ba541ce112ba55/cmd/crossplane/core/core.go>
- <https://github.com/crossplane-contrib/provider-upjet-aws/blob/829a84d316882d938739ba0422f4fc5dea51b9aa/cmd/provider/monolith/zz_main.go>
- <https://github.com/crossplane/upjet>
- <https://www.cncf.io/projects/crossplane/>
