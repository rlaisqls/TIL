Projections는 저장소를 한 가지 축으로 요약한 JSON을 뽑고, 두 리비전의 그 JSON을 비교해 무엇이 달라졌는지 보여주는 도구이다. 줄 단위 diff 대신 "이 변경이 구조를 어떻게 바꿨는가"를 리뷰 단위로 삼자는 것이 목적이다. GitHub Next가 만든 프로토타입이고 MIT 라이선스로 공개한다([githubnext/projections](https://github.com/githubnext/projections)). v0.6.0의 문서와 CLI를 직접 돌려 보고 적었다.

줄 단위 diff는 변경의 크기는 알려 주지만 변경의 뜻은 알려 주지 않는다. 핸들러 한 줄이 바뀌었을 때 그게 로그 문구 수정인지 DB 쓰기가 새로 생긴 것인지는 diff 모양만 봐서는 같다. 반대로 파일을 통째로 옮긴 리팩터링은 diff가 수백 줄이지만 구조는 그대로이다. 리뷰어는 매번 이 둘을 머릿속에서 구분해 낸다.

Projections는 그 구분을 도구 쪽으로 옮긴다. 먼저 저장소에서 "라우트와 그 핸들러가 읽고 쓰는 것", "모듈 사이의 의존", "DB 스키마" 같은 구조를 뽑아 JSON으로 만들고, base와 head의 두 JSON을 비교해 달라진 항목만 남긴다. 아래 "실제로 돌려 본 결과"에서 4,422개 항목 중 35개만 남은 것이 이 방식의 결과이다.

README의 한 줄 설명인 "Review code changes (without reviewing code)"가 이 뜻이다. 적용 범위를 리뷰 밖으로 넓히는 이야기는 [Beyond review](https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/beyond-review.md)에 있다.

## 구조

하나의 projection은 extractor, comparator, renderer 세 부분으로 나뉜다([How it works](https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/how-it-works.md)).

| 부분 | 하는 일 | 구현 |
|---|---|---|
| extractor | 한 리비전에서 구조를 뽑아 JSON으로 만든다 | 아무 언어나 도구. 내장 47종 |
| comparator | 두 JSON을 비교해 변경 목록을 만든다 | 기본 comparator 제공, 커스텀 규칙은 CEL |
| renderer | 비교 결과를 브라우저에 그린다 | JavaScript(React) |

이렇게 나눈 덕에 extractor가 뱉는 JSON의 스키마만 맞으면 renderer를 공유할 수 있다. `go-request-flows`와 `terraform-infrastructure`는 추출 방식이 전혀 다르지만 둘 다 `architecture/v0` 스키마를 쓰므로 같은 `architecture` renderer가 그린다([architecture 스키마](https://github.com/githubnext/projections/blob/v0.6.0/docs/reference/schemas/architecture.md), [infrastructure model](https://github.com/githubnext/projections/blob/v0.6.0/docs/models/infrastructure-model.md)).

내장 extractor 47종은 언어 생태계별로 갈린다([내장 목록](https://github.com/githubnext/projections/blob/v0.6.0/docs/builtins/README.md)). 의존성 쪽은 `go-dependencies`, `cargo-dependencies`, `nuget-dependencies` 등이 있는데, 이들이 만드는 "의존성 목록을 구조화해 두 시점을 비교한다"는 결과물은 [SBOM](../Security/Supply%20Chain/SBOM.md)의 diff와 같은 문제를 푼다. [Terraform](../IaC/Terraform/Terraform.md) 쪽은 `terraform-infrastructure`가 `terraform plan`을 돌려 인프라 변경을 뽑고, [Tetragon](../Security/Runtime/Tetragon.md) 정책은 `tetragon-policies`가 다룬다.

## LLM을 쓰지 않는다

이름과 용도만 보면 AI 코드 리뷰어처럼 보이지만 추출과 비교에는 모델이 끼지 않는다. 세 가지로 확인했다.

첫째, 바이너리에 LLM 엔드포인트가 없다. `strings`로 훑으면 `GITHUB_TOKEN`, `GH_ENTERPRISE_TOKEN`, `GH_CONFIG_DIR`만 나오고 전부 `gh` API 호출용이다.

둘째, 네트워크를 끊은 상태에서 추출이 끝났다. 뒤에서 설명할 이유로 `GOPROXY=off`를 준 채 돌렸는데 엔티티 1,340개가 나왔다.

셋째, 결과가 스스로 그렇게 기록한다. 추출 JSON의 provenance 블록이다.

```json
"execution": { "determinism": "environmental", "fidelity": "exact" },
"digest": "a672c7ca8ecb3ce8b79d4b52bf9797bebdba73848f72bbe586a9a101e2643c52"
```

`fidelity: "exact"`는 샘플링이나 근사가 아니라는 뜻이고, `determinism: "environmental"`은 같은 커밋과 같은 툴체인이면 같은 결과가 나온다는 뜻이다.

이 결정론이 설계의 전제이다. 추출 결과에 digest가 붙기 때문에 CI가 한 번 뽑은 결과를 아티팩트로 저장해 두고 다음 실행에서 재사용할 수 있다(`--ci` 옵션, [caches](https://github.com/githubnext/projections/blob/v0.6.0/docs/runner/caches.md)). 추출마다 결과가 흔들리면 이 캐시가 성립하지 않고, "이 PR이 구조를 바꿨다"는 판정도 믿을 수 없게 된다. 같은 이유로 `projections enforce`가 CEL 규칙으로 구조적 제약을 CI에서 강제할 수 있다([structural verification](https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/structural-verification.md)).

모델이 끼는 자리는 셋업 시점 두 곳뿐이고 둘 다 선택이다. `projections init --claude`가 써 주는 `.agents/skills/projections/SKILL.md`를 읽고 에이전트가 커스텀 projection 정의를 작성하는 것([agent skills](https://github.com/githubnext/projections/blob/v0.6.0/docs/setup/agent-skills.md), [create-projection](https://github.com/githubnext/projections/blob/v0.6.0/docs/agents/create-projection.md)), 그리고 `projections mcp`로 에이전트가 뷰어를 조작하는 것이다. CLI만 써도 기능은 전부 돌아간다.

## 실행 경계와 --trust

`runs repository code: --trust`라는 표시를 LLM 호출로 오해하기 쉬운데, 저장소의 툴체인을 실제로 실행한다는 뜻이다. Go면 `go list`, Spring이면 javac, Terraform이면 `terraform plan`을 돌린다. 그렇게 타입 정보나 plan 결과를 얻는다. 그래서 정확한 대신 느리고(`go-request-flows`의 기본 타임아웃은 10분), 신뢰 경계가 생긴다([security](https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/security.md)).

경계는 두 층으로 나뉜다.

- extractor 실행 환경이 좁다. 추출 프로세스는 `PATH`, 결정적 로케일·타임존, 전용 임시 디렉터리, Projections 자신의 Go 빌드 캐시, 그리고 정의의 `execution.environment`에 이름을 명시한 변수만 받는다. 문서는 "`HOME`, tokens, proxies, loader hooks, and other ambient variables are never forwarded automatically"라고 적는다([execution](https://github.com/githubnext/projections/blob/v0.6.0/docs/runner/execution.md)). 그래서 Go 모듈 캐시나 `JAVA_HOME`이 필요하면 정의가 그 변수 이름을 직접 허용해야 한다.
- `projections pr`은 아예 코드를 실행하지 않는다. PR 리뷰 명령에는 `--trust` 플래그가 없고 merge base와 head를 untrusted로 비교하며 merge base의 정의를 쓴다. 툴체인이 필요한 projection은 `TRUST_REQUIRED` 오류로 건너뛴다([untrusted pull request review](https://github.com/githubnext/projections/blob/v0.6.0/docs/runner/pull-requests.md)). fork에서 온 PR의 코드를 실행하지 않으려는 설계이다.

이 둘을 합치면 "fork PR은 툴체인 없는 projection만, 같은 저장소 브랜치는 `--trust`로 전부"라는 CI 구성이 나온다([Add Projections to CI](https://github.com/githubnext/projections/blob/v0.6.0/docs/setup/ci.md), [action.yml](https://github.com/githubnext/projections/blob/v0.6.0/action.yml)). 머지 전에 구조 변화를 게이트로 거는 발상은 [GitHub Merge Queue](../../개발/Tools/Git/GitHub%20Merge%20Queue.md)가 머지 직전에 CI를 다시 돌리는 것과 같은 자리에 놓인다. 일상적인 [CI/CD 파이프라인](../CI／CD파이프라인.md) 단계로 보면 테스트와 린트 다음에 붙는 셈이다.

## 설치와 검증

CLI는 GitHub 릴리스의 단일 바이너리이다. Rust로 짜여 있고 실행에 Rust나 Node가 필요하지 않다([install](https://github.com/githubnext/projections/blob/v0.6.0/docs/setup/install.md)).

Apple Silicon macOS 기준 설치 절차이다.

```bash
gh release download --repo githubnext/projections --pattern 'gh-projections-darwin-arm64*'
gh attestation verify gh-projections-darwin-arm64 --repo githubnext/projections
install -m 755 gh-projections-darwin-arm64 ~/.local/bin/projections
```

가운데 `gh attestation verify`는 [SLSA](../Security/Supply%20Chain/SLSA.md) 빌드 provenance를 [cosign](../Security/Supply%20Chain/cosign.md)과 같은 Sigstore 기반으로 검증하는 단계이다. 이 단계가 gh 2.60.1(2024-10)에서는 `Error: verifying with issuer "GitHub, Inc."`만 내고 실패했다. 자세한 사유를 출력하지 않아 원인을 바로 알 수 없었다. 대신 attestation을 API로 직접 읽어 subject digest와 빌드 워크플로를 확인했다.

다운로드한 파일의 digest로 attestation을 조회하고 그 안의 provenance를 읽는 명령이다.

```bash
D=$(shasum -a 256 gh-projections-darwin-arm64 | cut -d' ' -f1)
gh api "/repos/githubnext/projections/attestations/sha256:$D" \
  --jq '.attestations[].bundle.dsseEnvelope.payload' | base64 -d
```

subject에 우리가 받은 digest가 그대로 들어 있고, `buildDefinition.externalParameters.workflow`가 `githubnext/projections`의 `.github/workflows/release.yml`, `refs/tags/v0.6.0`을 가리켰다. 서명 자체를 로컬에서 암호학적으로 검증한 것은 아니고 GitHub API 응답을 신뢰한 것이므로, 엄밀하게는 `gh`를 최신으로 올려 다시 검증하는 편이 맞다. gh 버전이 낮아 번들 포맷을 해석하지 못한 것이라고 보지만 확인하지 못한 추론이다.

## 실제로 돌려 본 결과

Go와 Fiber로 짠 사내 API 서버(라우트 335개)에 적용했다. `projections explore`가 파일을 훑어 적용 가능한 projection을 먼저 제안한다.

```
workspace-dependencies          found `package.json`
go-public-api                   found `go.mod` (runs repository code: --trust)
go-request-flows                found `account/client.go` (runs repository code: --trust)
go-dependencies                 found `go.mod`
github-actions-jobs-ocr-review  found `.github/workflows/ocr-review.yml`
openapi-spec-swagger            found `docs/swagger.json`
```

`projections explore --sweep`은 여기서 더 나아가 최근 변경에 실제로 돌려 보고 뭐가 쓸모 있는지 가려낸다. 이 레포에서는 `go-public-api`가 최근 144개 변경 중 관련 파일을 건드린 11개에서 한 번도 안 바뀌었다. 라이브러리가 아니라 서버라서 공개 API가 고정돼 있기 때문이다. 그래서 이 projection은 채택할 이유가 없다. 제안과 채택 사이에 측정 단계를 둔 것이 이 도구에서 가장 실용적인 부분이다.

`go-request-flows`가 뽑은 결과는 엔티티 1,340개, 관계 4,374개였다.

```
576 functions · 335 routes · 298 handlers · 99 packages
7 web services · 6 cloud services · 4 middleware
3 databases · 2 queues · 1 cache · 1 storage · 1 mail
```

라우트 등록에서 출발해 핸들러를 거쳐 호출 그래프를 따라가다가, 끝에서 드라이버와 SDK 호출을 보고 MongoDB·S3·SQS 같은 외부 의존을 식별한다([go-request-flows](https://github.com/githubnext/projections/blob/v0.6.0/docs/builtins/extractors/go-request-flows.md)). 읽기와 쓰기를 구분해서 MongoDB writes 168 / reads 147처럼 센다. 코드를 안 읽고도 서비스가 무엇에 의존하는지 한 장으로 보이는데, 조직 구조가 이 그림에 드러난다는 점에서 [콘웨이의 법칙](../../개발/아키텍처%20및%20방법론/콘웨이의%20법칙.md)을 눈으로 확인하는 용도로도 쓸 만하다.

## PR 비교 예시

내부 API 2개를 추가한 PR을 비교했다. 4,422개 항목 중 35개만 남았다.

```
35 changes in 2 steps: 32 added, 2 removed, 1 modified.

Step 1 of 2 (restructure)
  Modified entity Handler.GetSkillTagById
  Removed relationship Handler.GetSkillTagById reads MongoDB
  Removed relationship Handler.GetSkillTagById writes MongoDB

Step 2 of 2 (add)
  Added entity DELETE /v1/internal/skilltags/embeddings/:skillTagId
  Added entity PUT  /v1/internal/skilltags/embeddings/:skillTagId
  Added entity Handler.UpsertEmbedding
  Added relationship Handler.UpsertEmbedding calls VoyageService.GenerateEmbedding
  Added relationship Handler.UpsertEmbedding writes MongoDB
```

변경을 restructure와 add 두 단계로 나눠서 보여주는 것이 핵심이다([order of changes](https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/order-of-changes.md)). 기존 핸들러가 직접 하던 MongoDB 접근을 `Dao.FindByID`로 빼낸 리팩터링이 1단계, 그 위에 새 라우트를 올린 것이 2단계이다. 1단계만 보면 "핸들러에서 DB 접근이 사라졌다"로 읽히고 2단계와 합쳐야 "한 칸 옮겨 갔다"로 읽힌다. 줄 diff에서는 이 둘이 섞여 나온다.

뷰어에서는 추가가 초록, 삭제가 빨간 점선, 변경이 노란색으로 표시되고 바뀌지 않은 4,387개는 기본으로 숨는다([change emphasis](https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/change-emphasis.md)). 미들웨어 체인도 라우트별로 구분된다. `PUT`만 body 파싱 미들웨어를 타고 `DELETE`는 안 타는 것이 그림에 그대로 나왔다.

비교에 쓴 명령이다. `A..B` 형태를 받고 `A B`처럼 두 인자로 주면 거부한다.

```bash
projections compare 9fd39e5eaff7..3ca20241a32c -p go-request-flows --trust
```

## 비공개 Go 모듈에서 막힌 지점

처음에는 추출이 전부 실패했다.

```
github.com/inflearn/devops@v0.0.0-20261120043654-...: invalid version:
  git ls-remote -q --end-of-options https://github.com/inflearn/m3u8
  remote: Repository not found.
```

extractor는 저장소를 임시 workspace로 복사하고 Projections 자신의 Go 모듈 캐시(`~/Library/Caches/projections/toolchains/go-modules`)를 쓴다. 거기에는 비공개 모듈이 없으니 새로 받으려 했고 그 과정에서 인증에 실패했다.

원인을 환경 변수 제한만으로 설명할 수는 없었다. `env -i PATH=$PATH HOME=$HOME git ls-remote https://github.com/inflearn/m3u8`은 정상적으로 동작한다. `HOME`은 `go-request-flows`의 기본 정의가 이미 허용 목록에 넣어 두므로 `~/.gitconfig`의 `insteadOf` 재작성도 적용됐어야 한다. 어느 설정이 왜 빠졌는지는 확인하지 못했다.

대신 받지 않게 만드는 쪽으로 우회했다. 사용자의 진짜 모듈 캐시에는 이미 두 모듈이 있으므로, `GOMODCACHE`를 그쪽으로 돌리고 `GOPROXY=off`로 네트워크 조회를 막으면 인증이 필요 없다. 두 변수를 extractor에 넘기려면 정의의 `execution.environment`에 이름을 올려야 한다.

`.github/projections/go-request-flows/projection.json`에 쓴 정의이다.

```json
{
  "execution": {
    "environment": ["HOME", "GOPATH", "GOCACHE", "GOMODCACHE", "GOPROXY", "GOFLAGS", "GOPRIVATE"]
  },
  "extractor": "go-request-flows",
  "id": "go-request-flows",
  "renderer": "architecture",
  "title": "Go request flows"
}
```

이렇게 돌린다.

```bash
GOPROXY=off GOFLAGS=-mod=mod GOMODCACHE=$(go env GOMODCACHE) \
  projections show -p go-request-flows --trust
```

문서가 정한 제대로 된 방법은 따로 있다. `.github/projections/environment.json`에 `prepare` 단계를 선언해 workspace를 준비시키는 것으로, 여기에 `go mod download`와 필요한 변수 이름을 적는다([environments](https://github.com/githubnext/projections/blob/v0.6.0/docs/runner/environments.md)). 사내 저장소라면 이쪽이 CI까지 그대로 간다. 위의 `GOPROXY=off`는 로컬에서만 통하는 우회이고, environment file은 시험해 보지 않았다.

한 가지 더 걸린 점은 projection 정의가 비교 대상 커밋에 들어 있어야 한다는 것이다. 정의 파일을 커밋하지 않은 상태로 과거 커밋을 비교하면 이런 안내가 붙는다.

```
Note: Neither revision defines projection go-request-flows,
so both were extracted with the working tree's definition.
```

`projections pr`이 merge base의 정의를 쓰므로, CI에서 쓰려면 정의가 기본 브랜치에 먼저 머지돼 있어야 한다.

## 한계

README가 "early prototype, pre-1.0"이고 "breaking changes are basically guaranteed"라고 적는다. 실제로 v0.6.0 기준 `projections adopt`는 한 번 sweep에서 실패한 projection을 "blocked"로 보고 채택 자체를 거부했고 정의 파일을 손으로 써서 우회해야 했다.

추출 결과에 붙는 `limitations`도 솔직하다.

> Local execution is not a sandbox; network and reproducibility declarations are descriptive, not enforcement.

`network: false` 같은 선언은 메타데이터이고 샌드박스가 아니라는 뜻이다([local execution](https://github.com/githubnext/projections/blob/v0.6.0/docs/design/local-execution.md)). 그래서 `--trust`를 줄 때 돌아갈 코드를 먼저 읽으라는 경고가 CLI 도움말 맨 아래에 붙어 있다.

도구를 저장소에 붙이는 비용은 정의 파일 하나와 CI 한 단계로 작은 편이다. 저장소 상태를 읽어 결과를 PR로 돌려준다는 점에서 [Renovate](./Renovate.md)와 자리가 비슷하지만 Renovate가 버전을 올리는 커밋을 만드는 반면 Projections는 아무것도 쓰지 않고 읽기만 한다.

---
참고

- <https://github.com/githubnext/projections>
- <https://github.com/githubnext/projections/blob/v0.6.0/README.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/SETUP.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/how-it-works.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/guides/security.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/runner/execution.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/runner/environments.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/runner/pull-requests.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/setup/quick-start.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/setup/ci.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/builtins/extractors/go-request-flows.md>
- <https://github.com/githubnext/projections/blob/v0.6.0/docs/reference/cli.md>
