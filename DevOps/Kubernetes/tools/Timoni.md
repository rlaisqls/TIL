Timoni는 CUE로 Kubernetes 애플리케이션을 정의하고, OCI 레지스트리로 배포하고, 클러스터에 설치·업그레이드하는 패키지 관리자이다. Helm에서 영감을 받았지만 Go 템플릿 대신 CUE를 쓴다([README](https://github.com/stefanprodan/timoni/blob/58f38054cc5276178b1426fabaf0b5e066c7c271/README.md)). 아래 설명은 v0.38.0 기준이다. README는 아직 초기 단계라 API와 CLI가 하위 호환 없이 바뀔 수 있다고 경고한다.

## 배경

Timoni가 대체하려는 대상은 [Helm](./helm/Helm.md)의 차트 템플릿이다. Helm 차트는 Go `text/template`으로 YAML 텍스트를 만든다. 템플릿 엔진은 결과물이 YAML이라는 것도, Kubernetes 스키마도 모른다. 그래서 `nindent` 숫자를 잘못 써서 들여쓰기가 깨지거나 `containerPort`를 `containerport`로 잘못 써도 렌더링은 성공하고, 오류는 렌더링 결과를 클러스터에 보낼 때에야 드러난다. 사용자가 넘기는 values도 YAML이라 타입이 없고, 검증하려면 `values.schema.json`을 따로 써야 한다.

Timoni는 문자열을 이어 붙이는 대신 [CUE](../../tools/CUE.md)로 객체 자체를 만든다. CUE에서는 타입과 값이 같은 개념이라, Kubernetes 스키마를 CUE 정의로 가져와 템플릿과 합치면(unification) 스키마에 맞지 않는 필드나 타입은 빌드 단계에서 오류가 난다. Timoni는 `timoni mod vendor k8s`로 Kubernetes 내장 리소스의 스키마를, `timoni mod vendor crds`로 CRD의 스키마를 CUE 정의로 가져온다([CUE Language](https://timoni.sh/cue/introduction)).

## 핵심 개념

README는 각 개념을 Helm에 대응시켜 설명한다.

| Timoni | Helm 대응 | 설명 |
|---|---|---|
| Module | chart | CUE 템플릿과 설정 스키마(`#Config`)를 담은 CUE 모듈이다. OCI artifact로 배포되고, 버전이 곧 태그이다. |
| Instance | release | 모듈을 이름과 Namespace를 정해 클러스터에 설치한 것이다. |
| Bundle | umbrella chart | 여러 Instance와 각 값을 CUE 파일 하나로 묶은 것이다. |

Instance의 상태는 `timoni.<instance 이름>`이라는 이름의 `timoni.sh/instance` 타입 Secret에 저장된다([Module Specification](https://timoni.sh/module)). Secret에는 모듈 OCI 참조, 사용자가 준 값, 적용한 객체 목록(inventory)이 들어간다. 업그레이드 때 새 버전에서 빠진 객체를 이 목록과 비교해 지운다.

Bundle 안에서는 모듈을 버전 대신 OCI digest로 고정할 수 있다. 태그는 다시 push하면 다른 내용을 가리킬 수 있지만 digest는 내용의 해시이므로, 같은 Bundle은 언제 적용해도 같은 모듈을 쓴다. Bundle은 Runtime API로 클러스터의 ConfigMap이나 Secret 값을 적용 시점에 읽어 올 수도 있다([Bundle Runtime](https://timoni.sh/bundle-runtime)).

## 예시

Timoni starter 모듈의 Service 템플릿이다([service.cue](https://github.com/stefanprodan/timoni/blob/58f38054cc5276178b1426fabaf0b5e066c7c271/blueprints/starter/templates/service.cue)). `#Service`를 Kubernetes의 `corev1.#Service` 정의와 합쳤기 때문에, `spec` 아래 필드 이름이나 타입이 틀리면 `timoni build` 단계에서 실패한다.

```cue
// package, import 선언 생략
#Service: corev1.#Service & {
	#config:    #Config
	apiVersion: "v1"
	kind:       "Service"
	metadata:   #config.metadata
	// service.annotations를 metadata에 넣는 조건문 생략
	spec: corev1.#ServiceSpec & {
		type:     corev1.#ServiceTypeClusterIP
		selector: #config.selector.labels
		ports: [{
			port:       #config.service.port
			protocol:   "TCP"
			name:       "http"
			targetPort: name
		}]
	}
}
```

사용자는 YAML 대신 CUE로 값을 넘긴다. 아래 값은 모듈의 `#Config`와 합쳐지므로, 모듈이 정한 타입이나 제약을 어기면 설치 전에 오류가 난다.

```cue
values: {
	ingress: {
		enabled:   true
		className: "nginx"
		host:      "app.example.com"
	}
	autoscaling: enabled: true
}
```

## Helm과 비교

Timoni 문서의 비교 페이지([Timoni compared to other tools](https://timoni.sh/comparison))를 정리했다. 이 페이지는 Helm 3 기준으로 쓰였다. Helm 4.0(2025-11-12 릴리스)부터는 server-side apply를 지원하므로([Helm v4.0.0](https://github.com/helm/helm/releases/tag/v4.0.0)) apply 방식 행은 Helm 3에만 해당한다.

| 기준 | Helm 3 | Timoni |
|---|---|---|
| 템플릿 | Go 템플릿으로 YAML 텍스트 생성 | CUE로 객체 생성, Kubernetes 스키마로 검증 |
| 사용자 값 | YAML | CUE. 조건문과 연산을 쓸 수 있음 |
| 배포 형식 | chart 저장소 또는 OCI | OCI만 지원, Cosign 서명 |
| apply 방식 | client-side apply, 매번 모든 매니페스트 적용 | server-side apply와 Flux의 drift detection, 바뀐 객체만 적용 |
| 적용 순서 | pre/post install·upgrade hook | 리소스 그룹마다 순서를 정하고, 앞 그룹이 준비될 때까지 기다림 |
| CRD | 업그레이드 때 CRD 변경을 무시 | CRD도 템플릿으로 만들고 업그레이드함 |
| 상태 저장 | 렌더링한 매니페스트 전체를 Secret에 저장 | 객체 목록(inventory)만 Secret에 저장 |

상태 저장 방식의 차이는 앱 크기와 관련이 있다. Timoni 문서는 Helm이 release Secret에 매니페스트 전체를 담기 때문에 앱을 구성하는 객체 수에 한계가 생기고, Timoni는 객체 목록만 저장하므로 그 한계가 없다고 설명한다. 한계의 원인은 Kubernetes Secret 하나가 1 MiB를 넘을 수 없다는 제약이다([Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)).

잃는 것도 분명하다.

- **생태계** 공개된 소프트웨어 대부분은 Helm 차트로 배포되고, Timoni 모듈은 직접 만들어야 하는 경우가 많다(추론). Timoni가 Helm 차트를 직접 렌더링하지는 않는다. 기존 차트를 쓰려면 Flux helm-controller를 설치하고 Bundle에서 Flux `HelmRelease`를 만들게 한다([Helm Interoperability](https://timoni.sh/flux-helm-interop)).
- **CUE 학습 비용** unification, definition(`#`), disjunction(`|`) 같은 개념은 Go 템플릿에는 없어서 새로 배워야 한다. 팀 전체가 CUE를 읽을 수 있어야 모듈을 고칠 수 있다.
- **GitOps 통합** v0.38.0 문서 기준으로 Timoni 전용 Kubernetes 컨트롤러는 없다. Flux와 함께 쓸 때 Timoni는 매니페스트를 만드는 템플릿 엔진 역할만 하고, Instance 수명 주기 관리, Bundle, Runtime 값 주입, 멀티 클러스터 배포는 쓸 수 없다([GitOps with Flux](https://timoni.sh/gitops-flux)). 문서는 CUE API가 안정되면 컨트롤러를 만들 계획이라고 적고 있다.
- **안정성** v0.x이고 README가 하위 호환이 깨질 수 있다고 경고한다.

---
참고

- <https://github.com/stefanprodan/timoni/blob/58f38054cc5276178b1426fabaf0b5e066c7c271/README.md>
- <https://timoni.sh/concepts>
- <https://timoni.sh/module>
- <https://timoni.sh/cue/introduction>
- <https://timoni.sh/comparison>
- <https://timoni.sh/bundle-runtime>
- <https://timoni.sh/gitops-flux>
- <https://github.com/stefanprodan/timoni/blob/58f38054cc5276178b1426fabaf0b5e066c7c271/blueprints/starter/templates/service.cue>
- <https://timoni.sh/flux-helm-interop>
- <https://github.com/helm/helm/releases/tag/v4.0.0>
- <https://kubernetes.io/docs/concepts/configuration/secret/>
