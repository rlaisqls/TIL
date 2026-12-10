Trivy는 Aqua Security가 만든 오픈소스 보안 스캐너다. 컨테이너 이미지, 파일시스템, Git 저장소, VM 이미지, Kubernetes 클러스터를 대상으로 알려진 취약점, IaC(Infrastructure as Code) 설정 오류, 하드코딩된 비밀 값, 라이선스를 찾고 [SBOM](./SBOM.md)을 만든다. 아래 내용은 Trivy v0.77.0 기준이다.

## 스캔 대상

이미지 취약점 스캐너, Terraform 린터, 비밀 값 탐지기를 따로 두면 CI 단계마다 다른 도구와 다른 출력 형식을 다뤄야 한다. Trivy는 "어디를 볼지(target)"와 "무엇을 찾을지(scanner)"를 나눠서, 같은 명령 틀로 조합한다([README](https://github.com/aquasecurity/trivy/blob/4443afacf0ed5869ea54462418ba06d9aaecdc0d/README.md)).

| target | 명령 |
|---|---|
| 컨테이너 이미지 | `trivy image` |
| 로컬 디렉터리 | `trivy fs`, `trivy rootfs` |
| 원격 Git 저장소 | `trivy repository` |
| VM 이미지 | `trivy vm` |
| Kubernetes 클러스터 | `trivy kubernetes` |
| SBOM 파일 | `trivy sbom` |

scanner는 `--scanners`로 고른다. `vuln`(알려진 취약점), `misconfig`(IaC 설정 오류), `secret`(비밀 값), `license`(라이선스)가 있고, 기본값은 `vuln,secret`이다([scan_flags.go](https://github.com/aquasecurity/trivy/blob/4443afacf0ed5869ea54462418ba06d9aaecdc0d/pkg/flag/scan_flags.go#L37-L43)). `trivy config`는 `misconfig`만 켠 단축 명령이다.

- **취약점** OS 패키지와 언어 패키지(npm, pip, Go 모듈, JAR 등)를 찾아 취약점 DB와 대조한다.
- **IaC 설정 오류** Terraform, CloudFormation, Azure ARM, Ansible, Kubernetes 매니페스트, Dockerfile, Helm 차트를 검사 규칙과 대조한다. 규칙은 대부분 Rego로 작성돼 `trivy-checks` 저장소에 있고, 취약점 DB처럼 OCI 아티팩트로 따로 내려받는다.
- **비밀 값** AWS 키, GitHub 토큰, 개인 키 같은 패턴을 파일과 이미지 레이어에서 찾는다.
- **SBOM** `--format cyclonedx`, `spdx`, `spdx-json`으로 찾은 패키지 목록을 SBOM으로 출력한다. 반대로 `trivy sbom`은 이미 있는 SBOM을 받아 취약점만 대조한다.

## 취약점 DB

Trivy는 취약점 데이터를 스캔할 때마다 외부 API에 묻지 않고, 미리 만든 DB 파일을 내려받아 로컬에서 대조한다. 그래서 오프라인 환경에서도 DB만 옮겨 두면 스캔할 수 있고, 스캔 대상의 패키지 목록이 외부로 나가지 않는다.

1. `trivy-db` 저장소의 GitHub Actions 워크플로가 6시간마다(`cron: "0 */6 * * *"`) 여러 출처의 권고를 모아 DB를 새로 만든다([cron.yml](https://github.com/aquasecurity/trivy-db/blob/f83392a820e89f1a6ace7a568bd33e46394e79ab/.github/workflows/cron.yml)).
2. 만든 DB는 OCI 아티팩트로 레지스트리에 올린다. Trivy는 `mirror.gcr.io/aquasec/trivy-db:2`를 먼저 시도하고 실패하면 `ghcr.io/aquasecurity/trivy-db:2`를 쓴다. 태그 `2`는 DB 스키마 버전이다([db.go](https://github.com/aquasecurity/trivy/blob/4443afacf0ed5869ea54462418ba06d9aaecdc0d/pkg/db/db.go#L31-L36), [Databases](https://trivy.dev/docs/latest/configuration/db/)).
3. DB의 `metadata.json`에는 `NextUpdate`가 들어 있고, 빌드 시각에서 24시간 뒤로 설정된다([Makefile](https://github.com/aquasecurity/trivy-db/blob/f83392a820e89f1a6ace7a568bd33e46394e79ab/Makefile#L94)). Trivy는 로컬 DB의 `NextUpdate`가 지났고 마지막 다운로드가 1시간보다 오래됐을 때만 다시 받는다([db.go](https://github.com/aquasecurity/trivy/blob/4443afacf0ed5869ea54462418ba06d9aaecdc0d/pkg/db/db.go#L172-L183)). 그래서 서버에서는 6시간마다 새 DB가 나와도, 로컬에서는 빌드된 지 최대 24시간 된 DB로 스캔할 수 있다.

DB는 6시간마다 만들면서 클라이언트는 하루에 한 번만 받게 한 것은 레지스트리 부하와 rate limit을 줄이려는 것으로 보인다(추론). 다만 CI 러너는 캐시 없이 시작하면 로컬 DB가 없어서 매번 DB를 받으므로, 이 간격이 적용되지 않는다. CI에서는 DB 디렉터리를 캐시하거나 사내 레지스트리에 미러를 두고 `--db-repository`로 가리키는 편이 좋다.

출처마다 쓰는 데이터가 다르다([Vulnerability scanning](https://trivy.dev/latest/docs/scanner/vulnerability/)). OS 패키지 관리자로 설치한 패키지는 해당 배포판(Debian, Ubuntu, RHEL, Alpine 등)의 보안 권고만 쓰고, pip나 npm으로 설치한 언어 패키지는 GitHub Advisory Database 같은 upstream 권고를 쓴다. NVD(National Vulnerability Database)는 다른 출처에 심각도가 없을 때만 심각도 값으로 쓴다. 배포판 권고를 쓰는 이유는 배포판이 upstream 수정 사항을 예전 버전에 백포트하기 때문이다. 문서의 RHEL 예시에서 CVE-2023-0464는 upstream에서 3.0.9 이후에 고쳐졌지만 Red Hat은 `3.0.7-16.el9_2`에서 고쳤다. upstream 버전 번호만 보면 이미 고쳐진 패키지를 취약하다고 잘못 판정한다. 대신 배포판 권고가 늦거나 빠지면 취약점을 놓치므로, 오탐이 늘더라도 upstream 권고까지 보려면 `--detection-priority comprehensive`를 쓴다([Red Hat](https://trivy.dev/docs/latest/guide/coverage/os/rhel/)).

JAR 파일은 별도 Java DB(`trivy-java-db`)로 해시를 찾아 어떤 Maven 아티팩트인지 알아낸다. 첫 실행에서는 `--skip-db-update`를 쓸 수 없고, DB 스키마가 Trivy 버전과 맞지 않아도 거부한다.

## CI

CI에서는 취약점이 있을 때 단계를 실패시키는 용도로 많이 쓴다. HIGH 이상 취약점 중 수정 버전이 나온 것만 있어도 빌드를 실패시키는 명령이다.

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed \
  ghcr.io/myorg/app@sha256:<digest>
```

- **`--exit-code`** 기본값은 0이라서 취약점을 찾아도 CI가 성공한다. 게이트로 쓰려면 반드시 지정한다.
- **`--ignore-unfixed`** 배포판이 아직 패치를 내지 않은 취약점을 뺀다. 패치가 없으면 이미지를 다시 빌드해도 결과가 같으므로, 이런 항목으로 빌드를 막으면 배포만 멈춘다.
- **`.trivyignore`, `--vex`** 영향이 없다고 판단한 CVE를 근거와 함께 제외한다. VEX 문서를 쓰면 제외 사유를 표준 형식으로 남긴다.
- **`--format sarif`** GitHub code scanning에 결과를 올릴 때 쓴다. `--format cosign-vuln`은 결과를 cosign의 `vuln` predicate 형식으로 출력하므로, 이 파일을 `cosign attest --type vuln`으로 이미지에 붙일 수 있다([cosign](./cosign.md#attestation)).

GitHub Actions에서는 `aquasecurity/trivy-action`을 쓴다. 다만 아래 사고 이후로는 태그 대신 커밋 SHA로 고정해야 한다.

## 공급망 사고

보안 스캐너 자체가 공급망 공격의 경로가 된 사고다. 아래는 Trivy의 GitHub 보안 권고 기준이다([GHSA-69fq-xp46-6x23](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)).

2026-03-19에 공격자가 탈취한 자격 증명으로 세 가지를 했다.

1. `aquasecurity/trivy-action`의 태그 77개 중 76개를 악성 커밋으로 force-push했다. 노출 시간은 약 12시간이다.
2. `aquasecurity/setup-trivy`의 태그 7개를 모두 악성 커밋으로 바꿨다.
3. `main`에 없는 커밋에 `v0.69.4` 태그를 달아 정식 릴리스 파이프라인을 돌렸다. 이 커밋은 `actions/checkout` 참조를 가짜 커밋으로 바꿔 빌드 중에 악성 Go 소스를 받아 넣었고, goreleaser에 `--skip=validate`를 붙였다. 결과물은 GHCR, ECR Public, Docker Hub, deb/rpm 패키지로 약 3시간 배포됐다.

3월 22일에는 별도로 탈취한 Docker Hub 자격 증명으로 악성 `0.69.5`, `0.69.6` 이미지를 직접 올렸다. 권고는 이 사고를 2월 말 시작된 공격의 연장으로 설명한다. 3월 1일 공개 후 자격 증명을 교체했지만 한꺼번에 폐기하지 않아서, 교체 기간에 공격자가 새 자격 증명을 빼냈을 수 있다는 것이다.

악성 Action은 정상 스캔 전에 실행돼 러너 프로세스 메모리와 파일시스템에서 SSH 키, 클라우드 자격 증명, Kubernetes 토큰을 모아 외부로 보냈다. 이미지 스캔 단계는 보통 이미지를 빌드하고 푸시하는 job 안에서 돌기 때문에, 그 job의 레지스트리·클라우드 자격 증명이 함께 노출됐을 것이다(추론).

이 사고에서 볼 수 있는 점이다.

- **태그는 변한다** Action을 `@0.34.2`처럼 태그로 참조하면 태그가 가리키는 커밋이 바뀔 때 그대로 따라간다. GitHub immutable releases로 보호된 `0.35.0`은 영향을 받지 않았다. 커밋 SHA로 고정해도 2025-04-09 이전 커밋이면 그 안에서 `setup-trivy`를 태그로 불러서 악성 `setup-trivy`를 받았다. SHA 고정은 내가 부르는 Action뿐 아니라 그 Action이 부르는 Action까지 고정돼 있어야 효과가 있다.
- **서명만으로는 부족하다** 권고의 검증 절차는 cosign으로 서명 신원을 확인한 뒤, Rekor에 기록된 서명 시각이 공격일(3월 19일) 이전인지까지 확인한다. 악성 v0.69.4가 정식 파이프라인에서 빌드됐으므로 신원 검사만으로는 정상 릴리스와 구분되지 않았을 것이다(추론). [SLSA](./SLSA.md#provenance) provenance로 "소스 커밋이 `main`에 있는지"를 확인했다면 걸렀을 수 있다(추론).
- **digest 참조** digest로 이미지를 참조한 사용자, 소스에서 빌드하는 Homebrew 공식 formula 사용자는 영향을 받지 않았다.

---
참고

- <https://github.com/aquasecurity/trivy/blob/4443afacf0ed5869ea54462418ba06d9aaecdc0d/README.md>
- <https://trivy.dev/docs/latest/configuration/db/>
- <https://trivy.dev/latest/docs/scanner/vulnerability/>
- <https://github.com/aquasecurity/trivy-db/blob/f83392a820e89f1a6ace7a568bd33e46394e79ab/.github/workflows/cron.yml>
- <https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23>
- <https://trivy.dev/docs/latest/guide/coverage/os/rhel/>
