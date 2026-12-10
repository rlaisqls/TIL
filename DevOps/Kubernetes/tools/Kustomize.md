Kustomize는 템플릿이 없는 쿠버네티스 YAML을 그대로 둔 채, 환경마다 다른 부분을 패치로 덧씌워 최종 매니페스트를 만드는 도구이다. 공통 매니페스트(base)와 환경별 차이(overlay)를 `kustomization.yaml`로 선언하고, `kustomize build`가 둘을 합친 YAML을 출력한다. kubectl에도 들어 있어서 `kubectl apply -k`, `kubectl kustomize`로 바로 쓸 수 있다. 아래 내용은 kustomize v5.8.3 소스와 문서 기준이다.

## 배경

같은 애플리케이션이라도 dev, staging, prod마다 replica 수, 이미지 태그, 리소스 한도, 도메인이 다르다. Kustomize 말고 이 차이를 다루는 흔한 방법은 두 가지이다. 환경마다 YAML을 복사해 두면 공통 부분을 고칠 때 모든 사본을 같이 고쳐야 하고, 사본끼리 조금씩 어긋나기 쉽다. Helm처럼 YAML에 변수를 넣고 값 파일로 채우면 사본은 없어지지만, 원본에 `{{ }}` 같은 템플릿 문법이 섞여 렌더링하기 전에는 대개 유효한 YAML이 아니게 된다.

Kustomize는 템플릿을 쓰지 않는 쪽을 택했다. 문서는 변수 치환을 일부러 지원하지 않는 이유를 이렇게 설명한다([Eschewed Features](https://kubectl.docs.kubernetes.io/faq/kustomize/eschewedfeatures/)). 원본 YAML에 `${VAR}`가 섞이면 그것은 더 이상 데이터가 아니라 컴파일해야 하는 로직이 되고, 오류가 난 위치와 그 오류를 만든 수정이 멀어진다. 그래서 Kustomize는 "YAML을 받아 YAML을 내놓는" 데만 집중한다. 같은 문서는 빌드 결과가 명령행 인자나 환경 변수에 따라 달라지는 기능도 거부한다. 빌드 입력을 모두 버전 관리되는 파일에 두려는 것이다. 덕분에 원격 base를 태그나 커밋으로 고정해 두면 같은 커밋은 언제 빌드해도 같은 결과가 나오고, 이 성질이 Git 커밋을 원하는 상태로 보는 GitOps와 잘 맞는다.

## 핵심 개념

- **base와 overlay** base는 공통 매니페스트와 `kustomization.yaml`이 있는 디렉터리이다. overlay는 `resources`에 base 경로를 적고 그 위에 바꿀 점만 적는다. overlay를 다시 다른 overlay의 base로 쓸 수 있고, Git URL로 원격 base를 참조할 수도 있다.
- **generator와 transformer** generator는 YAML을 새로 만든다(`configMapGenerator`, `secretGenerator`, `helmCharts`). transformer는 만들어진 YAML을 고친다(`patches`, `images`, `namePrefix`, `labels`, `replicas`). transformer는 항상 generator 뒤에 실행된다([chart.md](https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/examples/chart.md)).
- **patches** strategic merge patch와 JSON 6902 patch를 모두 `patches` 필드 하나에 적는다. 예전 필드인 `patchesStrategicMerge`, `patchesJson6902`, `commonLabels`, `vars`, `bases`는 v5.8.3 소스에서 deprecated로 표시돼 있고, `kustomize edit fix`가 새 필드로 옮겨 준다([kustomization.go](https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/api/types/kustomization.go)).
- **이름 해시** `configMapGenerator`로 만든 ConfigMap에는 내용의 해시가 이름 끝에 붙고, 그 ConfigMap을 참조하는 Deployment 안의 이름도 함께 바뀐다. 설정 내용이 바뀌면 Pod 템플릿이 바뀌므로 Deployment가 롤링 업데이트를 시작한다([configGeneration.md](https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/examples/configGeneration.md)). ConfigMap을 `resources`로 넣으면 해시가 붙지 않아서, 설정만 바뀌었을 때는 Deployment가 롤링 업데이트를 시작하지 않는다.

## 예시

base의 Deployment와 ConfigMap 생성기 위에 prod overlay가 이름 접두사, 이미지 태그, replica 수를 덧씌우는 구성이다. 디렉터리는 다음과 같다.

```text
base/
  deployment.yaml      # image: ghcr.io/example/my-app:1.0.0, replicas: 1, envFrom: my-app-config
  kustomization.yaml
overlays/prod/
  kustomization.yaml
```

base와 prod overlay의 `kustomization.yaml`이다.

```yaml
# base/kustomization.yaml
resources:
  - deployment.yaml
configMapGenerator:
  - name: my-app-config
    literals:
      - LOG_LEVEL=info
---
# overlays/prod/kustomization.yaml
resources:
  - ../../base
namePrefix: prod-
images:
  - name: ghcr.io/example/my-app
    newTag: 1.2.3
patches:
  - target:
      kind: Deployment
      name: my-app
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
```

`kubectl kustomize overlays/prod`의 출력 중 Deployment 부분이다. kubectl v1.31.0(내장 kustomize v5.4.2)으로 직접 실행했다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prod-my-app
spec:
  replicas: 3
  # selector, template.metadata 생략
  template:
    spec:
      containers:
      - envFrom:
        - configMapRef:
            name: prod-my-app-config-hf678c7m2b
        image: ghcr.io/example/my-app:1.2.3
        name: app
```

ConfigMap 이름에 접두사와 해시가 붙었고, Deployment의 `configMapRef`도 그 이름으로 바뀌었다. 패치의 `target.name`에는 접두사가 붙기 전의 이름 `my-app`을 적어도 맞는다.

`images` 필드는 GitOps 도구들이 버전을 올릴 때 고치는 곳이다. `kustomize edit set image ghcr.io/example/my-app:1.2.4`가 이 필드를 바꾸고, [Kargo](./Argo/Kargo.md)의 `kustomize-set-image` 단계와 [Renovate](../../tools/Renovate.md)의 `kustomize` 매니저도 같은 필드를 고친다. 이미지 태그를 Deployment 본문 대신 `kustomization.yaml`의 한 필드에서 바꾸므로, 자동화 도구는 Deployment 구조를 해석하지 않고 이 필드만 고치면 된다.

## kubectl 내장

kubectl v1.14부터 `-k` 플래그로 Kustomize를 쓸 수 있다. 처음 들어간 kustomize v2.0.3은 kubectl v1.20까지 그대로였고, v1.21에서 v4.0.5로 올라간 뒤부터 정기적으로 갱신된다([README](https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/README.md)). 2026-12 기준 최신인 kubectl v1.37.4에는 kustomize v5.8.1이 들어 있어, 단독 릴리스 v5.8.3보다 조금 뒤처진다([kubectl go.mod, v1.37.4](https://github.com/kubernetes/kubernetes/blob/v1.37.4/staging/src/k8s.io/kubectl/go.mod)). 쓰고 있는 버전은 `kubectl version --client`의 `Kustomize Version`에서 확인한다.

- `kubectl kustomize <dir>`는 kustomize의 `build` 명령을 그대로 감싼 것이라 `--enable-helm` 같은 build 플래그를 똑같이 받는다([kustomize.go, v1.37.4](https://github.com/kubernetes/kubernetes/blob/v1.37.4/staging/src/k8s.io/kubectl/pkg/cmd/kustomize/kustomize.go)).
- `kubectl apply -k <dir>`는 빌드 결과를 바로 적용한다.
- `kustomize edit`처럼 `kustomization.yaml`을 고치는 명령은 kubectl에 없다. 이 명령이 필요하면 단독 바이너리를 설치한다.

## Helm과 비교

| 기준 | Kustomize | [Helm](./helm/Helm.md) |
|---|---|---|
| 차이를 표현하는 방법 | 완성된 YAML 위에 패치를 덧씌운다. | Go 템플릿에 values를 채운다. |
| 원본 파일 | 그 자체로 유효한 쿠버네티스 YAML이다. | 템플릿 문법이 섞여 렌더링하기 전에는 대개 유효한 YAML이 아니다. |
| 바꿀 수 있는 범위 | 어느 필드든 패치할 수 있다. | 차트 작성자가 values로 열어 둔 필드만 바꿀 수 있다. |
| 배포 이력 | 없다. 출력은 YAML일 뿐이고 적용과 정리는 kubectl, Argo CD, Flux가 맡는다. | release 단위로 install, upgrade, rollback 이력을 남긴다. |
| 배포와 공유 | 원격 base를 Git URL로 참조한다. | 버전이 붙은 차트를 차트 저장소나 OCI 레지스트리로 배포한다. |

Helm은 남에게 배포하는 패키지에 맞다. 사용자가 고를 선택지를 values로 정리해 버전을 붙여 내보낼 수 있기 때문이다. Kustomize는 자기가 소유한 매니페스트의 환경별 차이를 다룰 때 맞다. 차트 작성자가 열어 두지 않은 필드를 고쳐야 할 때는 둘을 섞는다. Kustomize의 `helmCharts` 필드는 `--enable-helm`을 켜면 `helm` 명령으로 차트를 렌더링한 뒤 그 결과에 패치를 덧씌운다. 문서는 이를 차트 출력의 "last mile" 수정이라고 부른다. [Flux](./Flux.md)의 helm-controller도 HelmRelease에 Kustomize 호환 post renderer를 내장해 같은 일을 한다.

---
참고

- <https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/README.md>
- <https://kubectl.docs.kubernetes.io/faq/kustomize/eschewedfeatures/>
- <https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/>
- <https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/examples/configGeneration.md>
- <https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/examples/chart.md>
- <https://github.com/kubernetes-sigs/kustomize/blob/kustomize/v5.8.3/api/types/kustomization.go>
- <https://github.com/kubernetes/kubernetes/blob/v1.37.4/staging/src/k8s.io/kubectl/go.mod>
