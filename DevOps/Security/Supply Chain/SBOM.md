SBOM(Software Bill of Materials)은 소프트웨어를 이루는 구성 요소의 목록이다. 패키지 이름, 버전, 라이선스, 식별자(purl이라 부르는 Package URL, CPE(Common Platform Enumeration))와 구성 요소 사이의 의존 관계를 기계가 읽을 수 있는 형식으로 적는다. 미국 사이버보안·인프라보안청(CISA)은 SBOM을 "소프트웨어 구성 요소를 이루는 재료의 중첩된 목록(nested inventory)"이라고 정의한다([CISA SBOM](https://www.cisa.gov/sbom)). 아래 내용은 SPDX 3.0.1, CycloneDX 1.7, syft v1.57.2, Trivy v0.77.0, cosign v3.1.6 기준이다.

새 CVE(Common Vulnerabilities and Exposures)가 공개되면 가장 먼저 "우리 서비스 중 어디에 이 라이브러리가 들어 있나"를 물어야 한다. 이미지 안의 OS 패키지, 언어 패키지, 정적으로 링크된 바이너리까지 매번 다시 뒤지면 늦다. 빌드할 때 SBOM을 만들어 두면 이 질문이 이미 만든 목록을 검색하는 일로 바뀐다. 이미지를 다시 받아 스캔할 필요도 없다.

SBOM은 그 자체로 취약점을 찾지 않는다. 취약점 여부는 SBOM의 구성 요소를 취약점 DB와 대조해야 알 수 있고, 그 일은 [Trivy](./Trivy.md) 같은 스캐너가 한다. SBOM이 따로 있는 이유는 "무엇이 들었나"는 빌드 시점에 한 번 정해지지만 "그중 무엇이 취약한가"는 DB가 갱신될 때마다 바뀌기 때문이다. 목록은 한 번 만들어 보관하고, 대조는 반복한다.

## SPDX와 CycloneDX

표준 형식은 SPDX(Software Package Data Exchange)와 CycloneDX 두 가지가 널리 쓰인다.

| 기준 | SPDX | CycloneDX |
|---|---|---|
| 관리 주체 | Linux Foundation | OWASP, Ecma TC54 |
| 출발점 | 오픈소스 라이선스 준수 | 애플리케이션 보안, 취약점 관리 |
| 표준화 | SPDX 2.2.1이 ISO/IEC 5962:2021. 3.0은 ISO 초안(DIS) 단계 | 1.6이 ECMA-424 1판(2024-06), 1.7이 2판(2025-12) |
| 최신 버전 | 3.0.1 | 1.7(2025-10-21) |
| 직렬화 | 3.0은 RDF 모델이라 JSON-LD, Turtle 등 RDF 직렬화를 모두 쓸 수 있다 | JSON, XML, Protocol Buffers |
| 다루는 범위 | 3.0부터 Security, Build, AI, Dataset 등 프로필로 확장 | SBOM 외에 SaaSBOM, HBOM, 암호 자산, ML 모델, VEX |

SPDX는 라이선스 정보를 교환하려고 시작했기 때문에 라이선스 표현이 정밀하고, CycloneDX는 보안 쪽에서 시작했기 때문에 취약점과 VEX(Vulnerability Exploitability eXchange)를 같은 문서 체계 안에서 다룬다. 지금은 두 형식 모두 상대 영역으로 범위를 넓혔으므로, SBOM을 읽을 도구(스캐너, 정책 엔진)가 어느 형식을 받는지를 보고 고르면 된다. syft와 Trivy는 둘 다 두 형식을 출력한다.

출처: [SPDX Specifications](https://spdx.dev/use/specifications/), [SPDX 3.0.1 Serializations](https://spdx.github.io/spdx-spec/v3.0.1/serializations/), [ISO/IEC 5962:2021](https://www.iso.org/standard/81870.html), [CycloneDX Specification Overview](https://cyclonedx.org/specification/overview/), [ECMA-424](https://ecma-international.org/publications-and-standards/standards/ecma-424/).

## 생성

SBOM은 보통 빌드가 끝난 이미지나 소스 디렉터리를 스캔해서 만든다. 대표 도구는 syft와 Trivy다.

이미지 하나에서 두 형식을 동시에 뽑는 syft 명령이다([syft README](https://github.com/anchore/syft/blob/1a72047fd46c72e0a12ee77e24b23d2316753d08/README.md)).

```bash
syft ghcr.io/myorg/app@sha256:<digest> \
  -o spdx-json=./sbom.spdx.json \
  -o cyclonedx-json=./sbom.cdx.json
```

Trivy는 `--format`에 `cyclonedx`, `spdx`, `spdx-json`을 받는다([report.go](https://github.com/aquasecurity/trivy/blob/4443afacf0ed5869ea54462418ba06d9aaecdc0d/pkg/types/report.go#L94-L102)). 같은 이미지에서 CycloneDX SBOM을 만드는 Trivy 명령이다.

```bash
trivy image --format cyclonedx --output sbom.cdx.json ghcr.io/myorg/app@sha256:<digest>
```

스캔으로 만든 SBOM은 스캐너가 인식한 것만 담는다. 스캐너는 패키지 매니저 메타데이터(`/var/lib/dpkg/status`, `package-lock.json`, Go 바이너리에 박힌 모듈 정보 등)와 이미 아는 바이너리의 패턴으로 구성 요소를 찾는다. 그래서 `curl`로 내려받아 복사한 낯선 바이너리나 소스째 복사해 넣은 라이브러리는 목록에서 빠질 가능성이 크다(추론). 반대로 Maven이나 npm 같은 빌드 도구 단계에서 SBOM을 만들면 빌드 도구가 실제로 해석한 의존성은 정확히 담기지만, 최종 이미지의 베이스 이미지에 든 OS 패키지는 빠진다(추론).

## attestation

SBOM 파일을 따로 보관하면 어느 이미지의 SBOM인지 연결이 끊기고, 누가 만들었는지도 알 수 없다. [cosign](./cosign.md#attestation)으로 SBOM을 attestation으로 만들면 이미지 digest가 Statement의 `subject`에 들어가고, 서명으로 생성 주체가 남는다. 서명 없이 붙이는 `cosign attach sbom`은 deprecated 상태다([SBOM_SPEC.md](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/specs/SBOM_SPEC.md)).

CI에서 만든 CycloneDX SBOM을 keyless 서명된 attestation으로 이미지에 붙이고, 배포하는 쪽에서 검증하는 명령이다.

```bash
cosign attest --yes --type cyclonedx --predicate sbom.cdx.json \
  ghcr.io/myorg/app@sha256:<digest>

cosign verify-attestation --type cyclonedx \
  --certificate-identity 'https://github.com/myorg/app/.github/workflows/release.yaml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  ghcr.io/myorg/app@sha256:<digest>
```

`--type cyclonedx`는 predicate type `https://cyclonedx.org/bom`으로, `spdxjson`은 `https://spdx.dev/Document`로 바뀐다([predicate.go](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/cmd/cosign/cli/options/predicate.go)). 클러스터에서는 Kyverno `ImageValidatingPolicy`가 이 attestation을 검증하고 `extractPayload()`로 SBOM 내용을 꺼내 조건(예: 금지된 라이선스, 특정 패키지 포함 여부)을 걸 수 있다.

## 한계

SBOM이 해결하는 문제는 가시성이다.

- **영향 범위 파악** 새 CVE가 나오면 해당 패키지를 쓰는 이미지를 바로 찾는다.
- **라이선스 검토** 배포 전에 GPL 같은 라이선스가 섞였는지 확인한다.
- **재스캔** 보관한 SBOM을 `trivy sbom sbom.cdx.json`처럼 다시 스캔하면 이미지를 받지 않고도 새 취약점을 찾는다.

SBOM만으로는 다음을 막지 못한다.

- **악성 코드** 정상 패키지 이름과 버전을 단 채 내용이 바뀐 패키지는 목록상 정상으로 보인다. 2026년 3월 악성 Trivy v0.69.4도 SBOM에는 그냥 "trivy 0.69.4"로 나타났을 것이다(추론). 빌드 과정의 변조는 [SLSA](./SLSA.md) provenance와 서명 검증이 다룬다.
- **누락** 위 생성 절에서 본 것처럼 스캐너가 인식하지 못한 구성 요소는 목록에 없다. 목록에 없으면 취약점 대조에서도 빠진다.
- **SBOM 자체의 위조** 서명하지 않은 SBOM은 누구나 고칠 수 있다. attestation으로 서명해야 생성 주체를 믿을 수 있다.
- **실제 영향 여부** 취약한 버전이 들어 있어도 해당 코드 경로를 쓰지 않으면 영향이 없다. 이 판단은 VEX 문서로 따로 전달한다.

---
참고

- <https://www.cisa.gov/sbom>
- <https://spdx.github.io/spdx-spec/v3.0.1/>
- <https://www.iso.org/standard/81870.html>
- <https://cyclonedx.org/specification/overview/>
- <https://cyclonedx.org/news/cyclonedx-v1.7-released>
- <https://github.com/anchore/syft/blob/1a72047fd46c72e0a12ee77e24b23d2316753d08/README.md>
- <https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/specs/SBOM_SPEC.md>
