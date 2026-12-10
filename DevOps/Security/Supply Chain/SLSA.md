SLSA(Supply-chain Levels for Software Artifacts, "살사")는 소프트웨어가 빌드되고 배포되는 과정의 무결성을 단계별 요구 사항으로 정리한 OpenSSF(Open Source Security Foundation)의 보안 프레임워크이다. 각 단계는 "이 수준이면 어떤 공격까지 막는가"를 정하고, 그 근거로 provenance라는 빌드 기록을 요구한다. 아래 내용은 2025년 11월에 승인된 SLSA v1.2 스펙 기준이다([Announcing SLSA v1.2](https://slsa.dev/blog/2025/11/announce-slsa-v1.2)).

## 배경

[cosign](./cosign.md) 서명은 "이 CI 워크플로가 이 이미지에 서명했다"까지만 말한다. 그러면 그 워크플로가 어느 커밋을 빌드했는지, 빌드 도중 누가 끼어들 수 있었는지, 빌드 스크립트가 서명 키를 건드릴 수 있었는지는 어디서 알 수 있을까? 서명만으로는 하나도 드러나지 않는다. SolarWinds 사고에서는 빌드 플랫폼이 장악됐고, Codecov 사고에서는 유출된 자격 증명으로 악성 아티팩트가 업로드됐다. SLSA 위협 모델은 이런 사례를 생산자(A), 소스 작성과 관리(B, C), 빌드 입력·과정·게시(D, E, F), 배포 채널(G), 패키지 선택(H), 사용(I)으로 공격 지점별로 나눈다([Threats overview](https://slsa.dev/spec/v1.2/threats-overview)).

SLSA는 이 공격 지점들을 막는 요구 사항을 수준으로 묶어서, 생산자는 어디까지 했는지 밝히고 소비자는 받아들일 최소 수준을 정할 수 있게 한다.

## 트랙과 수준

v1.0부터 SLSA는 하나의 수준 체계 대신 트랙을 나눴다. v0.1은 트랙 하나에 1~4 수준이 있었다. v1.0은 Build 트랙만 남기고 소스 관련 요구 사항을 뺐고, v1.2에서 이것이 별도의 Source 트랙으로 돌아왔다([Build Track Basics](https://slsa.dev/spec/v1.2/build-track-basics)). Build Environment, Dependency 트랙은 아직 작업 중이다.

Build 트랙의 수준과 각 수준이 보장하는 것이다.

| 수준 | 요구 사항 | 막는 것 |
|---|---|---|
| L0 | 없다 | 없다 |
| L1 | 일관된 빌드 절차와, 빌더·빌드 절차·최상위 입력을 적은 provenance | 실수. 예를 들어 upstream에 없는 커밋으로 빌드한 릴리스를 찾아낸다. provenance를 쉽게 위조할 수 있으므로 변조는 막지 못한다 |
| L2 | L1 + 호스팅된 빌드 플랫폼이 provenance를 만들고 서명 | 빌드가 끝난 뒤의 변조. 스펙은 숙련되지 않은 공격자를 단념시키는 수준이라고 표현한다 |
| L3 | L2 + 강화된 플랫폼. 빌드 실행끼리 서로 영향을 주지 못하고, 서명 비밀을 사용자 빌드 단계가 읽을 수 없다 | 빌드 도중의 변조. 내부자, 탈취된 자격 증명, 같은 플랫폼의 다른 테넌트가 provenance를 위조하지 못한다 |

L2와 L3를 가르는 핵심은 서명 비밀에 누가 손댈 수 있느냐다. L3는 사용자 빌드 단계가 서명 비밀을 읽을 수 없어야 한다고 요구하고, L2는 이를 요구하지 않는다. 그래서 L2에서는 빌드 스크립트가 서명 비밀을 빼내 provenance를 마음대로 만들어 서명할 여지가 남는다. 비밀을 읽을 수 있으면 그 뒤로 무엇을 하든 막아 줄 방법이 없으니까 말이다. L3는 provenance 생성과 서명을 사용자 코드와 격리해 주기 때문에, 빌드 스크립트가 악성이어도 "어떤 입력으로 빌드했는지"에 대한 기록만큼은 거짓말을 못 한다.

v0.1의 L4는 모든 변경에 두 사람의 리뷰를 요구하고 hermetic하고 재현 가능한 빌드를 요구했다([SLSA v0.1 Levels](https://slsa.dev/spec/v0.1/levels)). v1.x Build 트랙에는 L4가 없다. 두 사람 리뷰는 v1.2 Source 트랙의 L4 요구 사항으로 들어 있고([Source requirements](https://slsa.dev/spec/v1.2/source-requirements)), 재현 가능 빌드는 L2에서 신뢰할 만한 provenance를 얻는 한 가지 방법으로만 언급된다.

## provenance

provenance는 아티팩트가 어디서, 언제, 어떻게 만들어졌는지 적은 검증 가능한 기록이다([Build Provenance](https://slsa.dev/spec/v1.2/build-provenance)). 형식은 in-toto attestation이고, `predicateType`은 `https://slsa.dev/provenance/v1`이다. 주요 필드는 다음과 같다.

- **`buildDefinition.buildType`** 빌드를 어떤 템플릿으로 실행했고 나머지 필드를 어떻게 해석할지 가리키는 URI이다.
- **`buildDefinition.externalParameters`** 사용자나 테넌트가 정한 입력이다. 저장소, ref, 워크플로 경로 같은 값이 들어간다. 스펙은 이 값을 신뢰하지 말고 반드시 검증하라고 한다.
- **`buildDefinition.resolvedDependencies`** 빌드에 쓰인 아티팩트 목록이다. GitHub Actions처럼 소스를 받아 빌드하는 플랫폼은 보통 소스 커밋도 여기에 digest로 적는다.
- **`runDetails.builder.id`** 빌드 플랫폼을 가리키는 URI이다. 스펙은 이 값이 SLSA Build 수준을 정하는 유일한 근거라고 적는다.
- **`runDetails.metadata.invocationId`** 빌드 실행 하나를 식별한다. 로그를 찾을 때 쓴다.

provenance를 검증하는 쪽은 세 가지를 확인한다([Verifying artifacts](https://slsa.dev/spec/v1.2/verifying-artifacts)).

1. 서명이 신뢰하는 빌더의 것인지, Statement의 `subject` digest가 받은 아티팩트와 같은지 확인한다. 통과하면 그 빌더의 수준을 아티팩트의 수준으로 본다.
2. `buildType`, `externalParameters`, 소스 저장소가 기대값과 같은지 확인한다. 예를 들어 "`myorg/app` 저장소의 `main` 브랜치에서 빌드했다"를 요구한다. 모르는 필드가 `externalParameters`에 있으면 거부해야 한다.
3. (선택) `resolvedDependencies`를 따라가며 의존성도 같은 방식으로 확인한다.

2번을 빼면 provenance가 담은 빌드 입력 정보를 버리는 셈이다. 서명만 확인하면 "공식 빌더가 빌드했다"는 것은 알지만, 공격자가 같은 저장소에 악성 태그를 밀어 공식 파이프라인을 돌린 경우를 구분하지 못한다. 2026년 3월 [Trivy](./Trivy.md#2026년-3월-공급망-사고) 사고의 악성 v0.69.4는 `main`에 없는 커밋에 태그를 달아 정식 릴리스 파이프라인으로 빌드됐다. 이런 경우 "소스 커밋이 보호된 브랜치에 있어야 한다"는 조건이 있었다면 걸러낼 수 있었을 것이다(추론). 커밋이 보호된 브랜치를 거쳤는지는 Source 트랙이 다루는 영역이다.

## in-toto와 cosign

세 가지는 층이 다르다.

- **in-toto attestation** 형식이다. Predicate(내용), Statement(대상 `subject`와 `predicateType`), Envelope(서명, 보통 DSSE), Bundle(여러 attestation 묶음)의 네 층으로 이루어진다([in-toto attestation spec](https://github.com/in-toto/attestation/blob/main/spec/README.md)). SLSA provenance는 이 틀 위의 predicate 한 종류이다. [SBOM](./SBOM.md) attestation도 같은 틀에 predicate만 다르다.
- **SLSA** 내용과 요구 사항이다. provenance predicate의 스키마와 빌드 플랫폼이 갖춰야 할 조건을 정한다.
- **Sigstore/cosign** 서명과 배포 수단이다. provenance Statement를 keyless로 서명하고, 이미지 옆에 attestation으로 저장하고, 검증한다. `cosign attest --type slsaprovenance1`로 붙이고 `cosign verify-attestation --type slsaprovenance1`로 검증한다. `--type slsaprovenance`는 구버전인 v0.2 predicate를 뜻한다([predicate.go](https://github.com/sigstore/cosign/blob/252f10a80ba871152a12e5ee324ad1e02c85d079/cmd/cosign/cli/options/predicate.go)).

다만 cosign으로 provenance를 직접 만들어 붙이면 L3가 되지 않는다. 빌드 스크립트가 provenance 내용을 쓰고 서명까지 하므로 스크립트가 거짓말을 할 수 있기 때문이다. L3에 필요한 것은 사용자 코드와 격리된 곳에서 provenance를 만들고 서명하는 빌드 플랫폼이다.

## GitHub Actions

GitHub artifact attestations(`actions/attest-build-provenance`)는 Sigstore로 서명한 SLSA provenance를 만들어 준다. GitHub 문서는 이것만으로 Build L2이고, 빌드를 호출 워크플로와 격리된 reusable workflow에서 돌리면 L3를 충족한다고 설명한다([Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations)). public 저장소는 Sigstore 공용 인스턴스를 쓰고, private 저장소는 투명성 로그가 없는 GitHub 자체 Sigstore 인스턴스를 쓴다. 검증은 `gh attestation verify`로 한다.

L3 provenance를 만들던 `slsa-github-generator`와 `slsa-verifier`는 2026-12 기준으로 보관(archived) 상태이다. `slsa-github-generator` README는 GitHub artifact attestations와 새 저장소 `slsa-framework/verifier`를 쓰라고 안내한다([README](https://github.com/slsa-framework/slsa-github-generator/blob/0e6b7f6378de8afbc8b31f7f6f820efc6d186552/README.md)).

## 한계

스펙은 위협 모델의 모든 위협을 다루지 않는다고 밝힌다([Threats overview](https://slsa.dev/spec/v1.2/threats-overview)).

- **악의적인 생산자** 생산자 자신이 악성 코드를 넣으면 provenance는 정직하게 "악성 소스를 빌드했다"고 적어 줄 뿐이다.
- **패키지 선택** typosquatting처럼 사용자가 엉뚱한 패키지를 고르는 문제는 직접 다루지 않는다.
- **사용** 기본 비밀번호처럼 배포 후 설정 문제는 다루지 않는다.
- **취약점** 알려진 취약점이 있는 의존성을 쓰는지는 SLSA 수준과 상관없다. 이 문제는 SBOM과 [Trivy](./Trivy.md) 같은 스캐너가 다룬다.

---
참고

- <https://slsa.dev/spec/v1.2/build-track-basics>
- <https://slsa.dev/spec/v1.2/build-provenance>
- <https://slsa.dev/spec/v1.2/verifying-artifacts>
- <https://slsa.dev/spec/v1.2/threats-overview>
- <https://slsa.dev/blog/2025/11/announce-slsa-v1.2>
- <https://github.com/in-toto/attestation/blob/main/spec/README.md>
- <https://docs.github.com/en/actions/concepts/security/artifact-attestations>
