Flux(Flux CD)는 Git 저장소, OCI 레지스트리, S3 버킷에 선언된 상태를 클러스터에 계속 맞추는 GitOps 도구이다. 원본을 가져오는 일, Kustomize나 Helm으로 적용하는 일, 알림을 보내는 일, 이미지 태그를 갱신하는 일을 각각 독립된 컨트롤러와 CRD가 맡는다. 아래 내용은 Flux v2.10.1과 함께 배포되는 컨트롤러(source-controller v1.10.2, kustomize-controller v1.10.2, helm-controller v1.7.2, image-automation-controller v1.3.1) 기준이다.

## 배경

GitOps 도구가 하는 일은 원하는 상태를 어딘가에서 가져와 클러스터에 적용하고, 클러스터가 그 상태에서 벗어나면 되돌리는 것이다. Flux는 이 중 "가져오기"와 "적용하기"를 서로 다른 컨트롤러로 나눴다. source-controller가 Git이나 레지스트리를 조회해 새 리비전을 tar.gz 아티팩트로 묶어 클러스터 안에 HTTP로 내놓으면, kustomize-controller나 helm-controller가 그 아티팩트를 받아 적용한다([Core Concepts](https://fluxcd.io/flux/concepts/)).

나눈 덕분에 소스 하나를 여러 소비자가 함께 쓸 수 있고, 문서는 이렇게 하면 설정과 저장 공간이 중복되지 않는다고 설명한다. 컨트롤러 사이에는 HTTP로 아티팩트를 주고받는다([Optional components](https://fluxcd.io/flux/installation/configuration/optional-components/#cluster-domain)). Git 자격 증명도 source-controller만 들고 있으면 되므로, 적용을 맡은 컨트롤러는 Git에 접근할 필요가 없다(추론). Flux 팀은 이 컨트롤러와 Go 패키지 묶음을 GitOps Toolkit이라고 부르고, 필요한 부분만 가져다 자기 도구를 만들 수 있게 공개한다([GitOps Toolkit components](https://fluxcd.io/flux/components/)).

## 컨트롤러

`flux install`이 기본으로 설치하는 컨트롤러는 앞의 넷이고, 나머지는 `--components-extra`로 따로 고른다([options.go, v2.10.1](https://github.com/fluxcd/flux2/blob/v2.10.1/pkg/manifestgen/install/options.go)).

| 컨트롤러 | CRD | 하는 일 | 기본 설치 |
|---|---|---|---|
| source-controller | `GitRepository`, `OCIRepository`, `HelmRepository`, `HelmChart`, `Bucket` | 원본을 주기적으로 조회하고, 새 리비전을 찾으면 아티팩트로 묶어 클러스터 안에 제공한다. | O |
| kustomize-controller | `Kustomization` | 아티팩트 안의 경로를 kustomize로 빌드해 server-side apply로 적용한다. 지워진 리소스 정리(prune), health check, `dependsOn` 순서, SOPS 복호화를 맡는다. | O |
| helm-controller | `HelmRelease` | Helm SDK로 install, upgrade, test, rollback을 실행한다. | O |
| notification-controller | `Provider`, `Alert`, `Receiver` | Flux 이벤트를 Slack 등으로 보내고(`Alert`, `Provider`), 외부 웹훅을 받아 바로 reconcile을 시작한다(`Receiver`). | O |
| image-reflector-controller | `ImageRepository`, `ImagePolicy` | 레지스트리의 태그를 스캔하고 정책(semver 범위 등)에 맞는 최신 태그를 고른다. | 선택 |
| image-automation-controller | `ImageUpdateAutomation` | 고른 태그로 YAML을 고쳐 Git에 커밋하고 push한다. | 선택 |
| source-watcher | `ArtifactGenerator` | 여러 소스를 합치거나 하나를 쪼개 새 아티팩트를 만든다. | 선택 |

Flux의 `Kustomization` CRD는 Kustomize의 `kustomization.yaml`과 이름만 같은 다른 타입이다. Flux `Kustomization`은 소스 안의 어느 경로를 얼마마다 적용할지를 정하고, 그 경로의 `kustomization.yaml`이 실제 오버레이를 정의한다([FAQ](https://fluxcd.io/flux/faq/)). 경로에 `kustomization.yaml`이 없으면 kustomize-controller가 디렉터리의 모든 매니페스트로 하나를 만들어 쓴다. Kustomize 자체는 [Kustomize](./Kustomize.md)에 정리했다.

Git 저장소를 소스로 등록하고, 그 안의 `./kustomize` 경로를 10분마다 적용하는 kustomize-controller 문서의 예시이다([kustomizations.md, v1.10.2](https://github.com/fluxcd/kustomize-controller/blob/v1.10.2/docs/spec/v1/kustomizations.md)).

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: podinfo
  namespace: default
spec:
  interval: 5m
  url: https://github.com/stefanprodan/podinfo
  ref:
    branch: master
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: podinfo
  namespace: default
spec:
  interval: 10m
  targetNamespace: default
  sourceRef:
    kind: GitRepository
    name: podinfo
  path: "./kustomize"
  prune: true
  timeout: 1m
```

GitRepository는 5분마다 브랜치를 조회해 새 커밋이 있으면 아티팩트를 갱신하고, Kustomization은 새 아티팩트가 오면 바로 적용한다. 새 커밋이 없어도 10분마다 server-side apply dry-run으로 클러스터를 비교해 drift를 되돌린다. `prune: true`면 이전 리비전에는 있었지만 지금 리비전에서 빠진 리소스를 지운다.

## Argo CD와 비교

둘 다 클러스터 안에서 Git을 끌어와 맞추는 pull 방식이지만, 무엇을 제품 안에 넣었는지가 다르다.

| 기준 | Flux | Argo CD (v3.6) |
|---|---|---|
| 구성 | 기능별 컨트롤러와 CRD를 필요한 것만 설치한다. | API 서버(웹 UI 포함), 매니페스트를 렌더링하는 repo-server, 애플리케이션 컨트롤러를 하나의 제품으로 설치한다([architecture.md, v3.6.6](https://github.com/argoproj/argo-cd/blob/v3.6.6/docs/operator-manual/architecture.md)). |
| UI | 자체 UI가 없고 생태계의 UI를 쓴다([FAQ](https://fluxcd.io/flux/faq/)). | 웹 UI와 CLI가 있다. 내장 `admin` 계정 외의 사용자는 로컬 사용자나 SSO로 연결한다. |
| 권한 | Kubernetes RBAC을 그대로 쓴다. Kustomization마다 `serviceAccountName`으로 ServiceAccount를 impersonate하고, `--default-service-account`로 이를 강제할 수 있다. | Argo CD 자체 RBAC 정책과 AppProject로 사용자와 Application의 권한을 나눈다([rbac.md, v3.6.6](https://github.com/argoproj/argo-cd/blob/v3.6.6/docs/operator-manual/rbac.md)). |
| Helm | helm-controller가 Helm SDK(v1.7.2는 Helm v4.3.1)로 실제 release를 만든다. release 기록이 Helm storage Secret에 남고 `helm ls`에 보인다. | `helm template`으로 렌더링만 하고, 수명 주기는 Argo CD가 관리한다([helm.md, v3.6.6](https://github.com/argoproj/argo-cd/blob/v3.6.6/docs/user-guide/helm.md)). |
| 적용 방식 | server-side apply를 쓴다. | 기본은 client-side `kubectl apply`이고, server-side apply는 sync option으로 켠다([sync-options.md, v3.6.6](https://github.com/argoproj/argo-cd/blob/v3.6.6/docs/user-guide/sync-options.md)). |
| 여러 클러스터 | 보통 클러스터마다 Flux를 설치한다. `.spec.kubeConfig`로 원격 클러스터에 적용할 수도 있다. | Argo CD 하나에 여러 클러스터를 등록해 중앙에서 관리하는 구성이 흔하다. |
| 이미지 태그 갱신 | image-automation-controller가 Flux의 구성 요소로 들어 있다. | 별도 프로젝트인 Argo CD Image Updater(argoproj-labs)를 설치한다. |

Flux는 모든 것을 CRD와 Kubernetes RBAC으로 다루므로 `kubectl`과 기존 권한 체계만으로 운영할 수 있다. 대신 배포 상태를 한눈에 보는 화면이나 사람이 누르는 sync 버튼이 필요하면 따로 구해야 한다. Argo CD는 설치하면 웹 UI 서버와 admin 계정이 바로 생기고([ArgoCD 설치](./Argo/ArgoCD%20설치.md)), 여러 클러스터를 한 화면에서 보기 쉽다. 그 대신 Kubernetes RBAC과 별개인 Argo CD의 권한 체계를 하나 더 운영해야 한다.

Helm 처리 방식의 차이는 Helm hook과 `helm` CLI를 쓰는 기존 운영 방식에 영향을 준다. Flux에서는 release가 Helm storage에 기록되므로 `helm ls`나 `helm history`로 배포 이력을 그대로 볼 수 있다. Argo CD에서는 Helm hook을 Argo CD hook으로 매핑하는데, 문서는 이것이 애너테이션 호환일 뿐 수명 주기 의미까지 같다는 보장은 아니라고 적는다. 차트와 release의 개념은 [Helm](./helm/Helm.md)에 있다.

## 이미지 자동 갱신

image-reflector-controller가 레지스트리에서 정책에 맞는 최신 태그를 고르면, image-automation-controller가 Git 저장소의 YAML 중 마커 주석이 달린 필드를 그 태그로 바꿔 커밋한다([imageupdateautomations.md, v1.3.1](https://github.com/fluxcd/image-automation-controller/blob/v1.3.1/docs/spec/v1/imageupdateautomations.md)). 마커는 아래처럼 `ImagePolicy`의 네임스페이스와 이름을 가리킨다.

```yaml
spec:
  containers:
    - name: app
      image: ghcr.io/my-org/my-app:4.0.6 # {"$imagepolicy": "flux-system:my-policy"}
```

즉 Flux에서는 "버전을 올리는 커밋"을 클러스터 안의 컨트롤러가 직접 만든다. 같은 일을 클러스터 밖의 봇이 PR로 하는 방식은 [Renovate](../../tools/Renovate.md)에서 비교했다.

---
참고

- <https://fluxcd.io/flux/concepts/>
- <https://fluxcd.io/flux/components/>
- <https://fluxcd.io/flux/faq/>
- <https://github.com/fluxcd/flux2/blob/v2.10.1/pkg/manifestgen/install/options.go>
- <https://github.com/fluxcd/kustomize-controller/blob/v1.10.2/docs/spec/v1/kustomizations.md>
- <https://github.com/fluxcd/helm-controller/blob/v1.7.2/docs/spec/v2/helmreleases.md>
- <https://github.com/fluxcd/image-automation-controller/blob/v1.3.1/docs/spec/v1/imageupdateautomations.md>
- <https://github.com/argoproj/argo-cd/blob/v3.6.6/docs/user-guide/helm.md>
- <https://github.com/argoproj/argo-cd/blob/v3.6.6/docs/user-guide/sync-options.md>
