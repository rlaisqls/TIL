cosign은 Sigstore 프로젝트의 CLI로, 컨테이너 이미지와 파일에 서명하고 그 서명을 검증한다. 서명 말고도 [SBOM](./SBOM.md)이나 [SLSA](./SLSA.md) provenance 같은 attestation을 이미지에 붙이고 검증할 수 있다. 아래 내용은 cosign v3.1.6과 Kyverno v1.20.0 기준이다.

레지스트리에서 받은 이미지가 정말 우리 CI가 빌드한 이미지인지 확인하려면 서명이 있어야 한다. 전통적인 방식에서는 빌드하는 쪽이 개인 키로 서명하고 검증하는 쪽이 공개 키를 들고 있는데, 이렇게 하면 키 관리가 따라온다.

- **유출** 개인 키를 CI secret에 넣어 두면 CI가 뚫릴 때 키도 함께 나간다.
- **폐기** 키가 유출되면 모든 검증자에게 폐기 사실을 알려야 하고, 유출 이후에 만든 서명과 그 전에 만든 서명을 구분하기 어렵다.
- **교체** 키를 바꿀 때마다 검증하는 쪽의 공개 키 목록도 함께 바꿔야 한다.

Sigstore의 keyless 서명은 오래 쓰는 키를 두지 않는다. 서명자를 키가 아니라 OIDC(OpenID Connect) 신원, 즉 이메일 계정이나 CI 워크플로로 식별해서 위 문제를 없앤다.

## keyless 서명

`cosign sign`을 키 없이 실행하면 다음 순서로 서명한다([Signing Overview](https://docs.sigstore.dev/cosign/signing/overview/)).

1. cosign이 메모리에 일회용 키 쌍을 만든다.
2. OIDC ID 토큰을 받는다. 사람은 브라우저로 로그인하고, GitHub Actions는 워크플로가 토큰을 발급받는다. 토큰의 audience에는 `sigstore`가 있어야 한다.
3. Sigstore의 CA(Certificate Authority)인 Fulcio가 토큰을 확인하고, 토큰의 신원과 1번의 공개 키를 묶은 X.509 인증서를 발급한다. 인증서는 10분 동안만 유효하다([Fulcio Overview](https://docs.sigstore.dev/certificate_authority/overview/)).
4. 개인 키로 아티팩트에 서명하고, 서명·인증서·아티팩트 해시를 투명성 로그인 Rekor에 기록한다. 개인 키는 곧바로 버린다.

인증서가 10분 뒤에 만료되는데도 나중에 검증할 수 있는 이유는 Rekor가 기록 시점에 서명한 타임스탬프 때문이다. 검증자는 이 타임스탬프로 "인증서가 유효하던 동안 서명됐다"는 것을 확인한다([Sigstore Security Model](https://docs.sigstore.dev/about/security/)). 서명이 끝나면 개인 키가 사라지므로 훔칠 키가 없고, 인증서는 10분이면 쓸모가 없어지므로 폐기 목록도 필요 없다. Fulcio는 처음부터 폐기 대신 짧은 인증서를 쓰도록 설계됐다. v3.0.5부터는 Rekor v2 로그에 기록할 때 TSA(Time Stamping Authority)의 서명된 타임스탬프를 반드시 요구한다([CHANGELOG v3.0.5](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/CHANGELOG.md)).

키 관리 문제가 사라진 것은 아니고, 지켜야 할 대상이 키에서 OIDC 계정과 CI 워크플로로 옮겨 간다. Sigstore 보안 모델도 OIDC 계정이 탈취되면 Fulcio가 공격자에게 인증서를 내줄 수 있다고 인정한다. 대신 모든 인증서와 서명이 공개 로그에 남으므로, 탈취된 계정으로 만든 서명을 나중에 찾아낼 수 있다. 즉 keyless는 서명 도용을 막기보다는 드러나게 만든다. 그래서 자기 신원으로 예상하지 못한 서명이 생기는지 Rekor를 감시하라고 권한다.

## 신원 검증

keyless 서명은 "누군가 Fulcio 인증서를 받아 서명했다"는 것만 보장한다. 아무 GitHub 계정이나 Fulcio 인증서를 받을 수 있으므로, 검증자는 누가 서명했어야 하는지를 직접 적어야 한다. cosign은 keyless 검증에서 `--certificate-identity`(또는 `--certificate-identity-regexp`)를 빠뜨리면 실행을 거부한다([cosign_verify.md](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/doc/cosign_verify.md)).

GitHub Actions의 `main` 브랜치 릴리스 워크플로가 서명한 이미지만 받아들이는 검증 명령이다. GitHub Actions에서 서명하려면 워크플로에 `id-token: write` 권한이 있어야 한다.

```bash
cosign verify \
  --certificate-identity 'https://github.com/myorg/app/.github/workflows/release.yaml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  ghcr.io/myorg/app@sha256:<digest>
```

identity를 정규식으로 느슨하게 잡으면 같은 조직의 다른 워크플로나 다른 브랜치에서 만든 서명도 통과한다. 반대로 identity를 정확히 지정해도, 공격자가 그 워크플로를 실행시킬 수 있으면 막지 못한다. 2026년 3월 [Trivy](./Trivy.md#2026년-3월-공급망-사고) 사고에서 악성 릴리스는 정식 릴리스 파이프라인에서 빌드됐으므로 신원 검사만으로는 정상 릴리스와 구분되지 않았을 것이다(추론).

## 저장 위치

서명은 이미지 digest에 대해 만들고, 기본적으로 이미지와 같은 저장소에 OCI(Open Container Initiative) 아티팩트로 저장한다. 스펙은 다른 저장소에 두는 것도 허용한다. 저장 방식은 두 가지이고, v3에서 기본값이 바뀌었다.

- **태그 방식** v2까지의 기본값이다. 이미지 digest `sha256:abcd...`의 `:`를 `-`로 바꾸고 접미사를 붙인 태그(`sha256-abcd....sig`)에 서명을 둔다([SIGNATURE_SPEC.md](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/specs/SIGNATURE_SPEC.md)). 접미사는 서명이 `.sig`, attestation이 `.att`, SBOM 첨부가 `.sbom`이다([options.go](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/pkg/oci/remote/options.go#L30-L32)).
- **OCI 1.1 referrer 방식** v3의 기본값이다. 서명과 검증에 필요한 자료를 Sigstore bundle 하나로 묶고, 이 bundle을 이미지를 가리키는(`subject`) 아티팩트로 올린다. 레지스트리의 Referrers API로 "이 digest를 가리키는 아티팩트"를 조회해서 찾는다([CHANGELOG v3.0.0](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/CHANGELOG.md)).

태그 방식을 처음에 고른 이유를 스펙은 "모든 레지스트리에서 지금 동작하고 별도 서비스가 필요 없는 유일한 방법"이라고 설명한다. 서명 대상 이미지를 고치지 않는다는 점도 들었다. 대신 서명을 여러 개 붙이면 같은 태그를 고쳐 쓰게 되어 경쟁 상태가 생긴다고 스펙에 적혀 있다. 이후 OCI 1.1이 Referrers API를 표준에 넣었고, cosign은 v2.6.0에서 이를 쓰는 저장 방식을 추가한 뒤 v3.0.0에서 기본값으로 바꿨다. Referrers API가 없는 레지스트리에서는 cosign이 쓰는 go-containerregistry가 OCI 스펙의 대체 태그(`sha256-<digest>`)로 넘어간다([referrers.go](https://github.com/google/go-containerregistry/blob/859c4c5e3ab3eebe1b0f318ee388b70a8d9b1d69/pkg/v1/remote/referrers.go)).

`cosign tree <이미지>`로 이미지에 붙은 서명과 attestation 목록을 볼 수 있다. 서명을 태그가 아닌 digest에 거는 이유는 태그가 다른 이미지로 옮겨질 수 있기 때문이다. 이미지를 digest로 참조해야 서명과 실제 실행하는 이미지가 같다는 것이 보장된다.

## attestation

attestation은 "이 digest의 이미지에 대해 이런 정보가 있다"는 in-toto Statement에 서명한 것이다. Statement는 대상 digest(`subject`), 정보의 종류(`predicateType`), 내용(`predicate`)으로 이루어지고, 서명은 DSSE(Dead Simple Signing Envelope) 봉투에 담는다([ATTESTATION_SPEC.md](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/specs/ATTESTATION_SPEC.md)). 서명이 "누가 이 이미지를 승인했나"만 말한다면, attestation은 "이 이미지에 무엇이 들었나(SBOM)", "어떻게 빌드됐나(provenance)", "어떤 취약점이 있나"처럼 내용을 함께 싣는다.

`cosign attest --type`에는 `spdxjson`, `cyclonedx`, `slsaprovenance1`, `vuln`, `openvex` 같은 단축 이름이나 predicate URI를 넘긴다([predicate.go](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/cmd/cosign/cli/options/predicate.go)). `slsaprovenance`는 SLSA provenance v0.2를 뜻하므로 v1을 쓰려면 `slsaprovenance1`을 지정한다. SBOM을 attestation으로 붙이는 예시는 [SBOM](./SBOM.md#attestation으로-붙이기)에 있다.

예전에는 SBOM을 서명 없이 이미지에 붙이는 `cosign attach sbom`도 있었지만, 스펙은 이 방식을 deprecated로 표시하고 attestation을 쓰라고 안내한다([SBOM_SPEC.md](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/specs/SBOM_SPEC.md)). 서명이 없으면 SBOM을 누가 만들었는지 알 수 없기 때문이다.

## admission 검증

CI에서 서명해도 클러스터가 서명을 확인하지 않으면 의미가 없다. [Kyverno](../../Kubernetes/tools/Kyverno/Kyverno.md)는 admission webhook으로 Pod 생성 요청을 받아, 이미지 서명과 attestation을 검증하고 실패하면 요청을 거부한다.

Kyverno v1.19까지는 `ClusterPolicy`의 `verifyImages` 규칙으로 검증했다. v1.20에서는 레거시 `kyverno.io` 정책을 더 이상 실행하지 않으므로([#18164](https://github.com/kyverno/kyverno/pull/18164)), `ImageValidatingPolicy`로 옮겨야 한다. 아래는 v1.20 문서의 예시를 줄인 것으로, 위 cosign 검증 명령과 같은 조건을 클러스터에 거는 정책이다([ImageValidatingPolicy](https://kyverno.io/docs/policy-types/image-validating-policy/)).

```yaml
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: verify-release-signature
spec:
  validationActions: [Deny]
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE', 'UPDATE']
        resources: ['pods']
  matchImageReferences:
    - glob: 'ghcr.io/myorg/*'
  validationConfigurations:
    mutateDigest: true   # 태그를 digest로 바꿔 Pod에 기록한다
    verifyDigest: true
    required: true
  attestors:
    - name: cosign
      cosign:
        keyless:
          identities:
            - subject: 'https://github.com/myorg/app/.github/workflows/release.yaml@refs/heads/main'
              issuer: 'https://token.actions.githubusercontent.com'
        ctlog:
          url: 'https://rekor.sigstore.dev'
  validations:
    - expression: >-
        images.containers.map(image, verifyImageSignatures(image, [attestors.cosign])).all(e, e > 0)
      message: image signature verification failed
```

`mutateDigest`가 중요한 이유는 검증 시점과 실행 시점의 차이 때문이다. Kyverno가 `app:v1` 태그로 서명을 확인한 뒤 kubelet이 이미지를 받기 전에 태그가 다른 이미지로 옮겨지면, 검증하지 않은 이미지가 실행된다. 검증한 digest를 Pod spec에 박아 두면 이 틈이 사라진다. attestation은 `attestations`에 in-toto 타입을 적고 `verifyAttestationSignatures()`로 서명을 확인한 뒤, `extractPayload()`로 predicate 내용을 꺼내 조건을 건다.

---
참고

- <https://docs.sigstore.dev/cosign/signing/overview/>
- <https://docs.sigstore.dev/certificate_authority/overview/>
- <https://docs.sigstore.dev/about/security/>
- <https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/specs/SIGNATURE_SPEC.md>
- <https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/specs/ATTESTATION_SPEC.md>
- <https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/CHANGELOG.md>
- <https://blog.sigstore.dev/cosign-3-0-available/>
- <https://kyverno.io/docs/policy-types/image-validating-policy/>
- <https://github.com/kyverno/kyverno/pull/18164>
