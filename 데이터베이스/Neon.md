Neon(<https://github.com/neondatabase/neon>)은 PostgreSQL의 스토리지 계층을 분산 스토리지로 대체한 오픈소스 서버리스 Postgres이다. 컴퓨트(Postgres 프로세스)는 상태를 갖지 않고, 데이터는 Pageserver와 Safekeeper, S3 같은 오브젝트 스토리지에 저장한다. 그래서 컴퓨트를 언제든 끄고 켤 수 있고(scale to zero), 브랜치를 복사 없이 만들 수 있다.

- **언어** Rust(스토리지·프록시), C(Postgres 확장·패치), Python(통합 테스트)
- **라이선스** Apache 2.0, 스타 약 2.3만
- **지원 Postgres** v14~v17. `vendor/postgres-v1x`에 패치된 소스가 서브모듈로 들어 있다.

## 구성 요소

```
client ──▶ proxy ──▶ compute (Postgres + neon 확장)
                        │ WAL (push)        ▲ GetPage@LSN
                        ▼                   │
                   safekeeper ×3 ──WAL──▶ pageserver ──▶ S3
                   (Paxos 쿼럼)              (layer 파일)
```

- **`pgxn/neon`** Postgres 확장. smgr(storage manager) 훅을 걸어 로컬 디스크 대신 pageserver에서 페이지를 읽는다. WAL proposer, Local File Cache(`file_cache.c`)도 여기 있다.
- **`vendor/postgres-v*`** Neon용으로 패치한 Postgres. 패치 목록과 각 패치를 없앨 방법은 `docs/core_changes.md`에 정리돼 있다.
- **`safekeeper`** WAL 서비스. 컴퓨트가 보낸 WAL을 과반수가 디스크에 쓰면 커밋으로 친다.
- **`pageserver`** WAL을 페이지 단위로 쪼개 layer 파일로 저장하고, 임의 LSN 시점의 페이지를 재구성해 돌려준다.
- **`storage_broker`** safekeeper와 pageserver가 서로의 타임라인 상태를 주고받는 stateless gRPC pub-sub. 노드 간 O(n²) 연결을 피하려고 둔다.
- **`storage_controller`** 여러 pageserver에 걸친 테넌트 샤딩, 마이그레이션, HA(secondary location)를 관리한다. 의도 상태와 실제 상태를 맞추는 reconcile 루프 방식이다.
- **`proxy`** Postgres 프로토콜 프록시. 인증하고, 엔드포인트 이름으로 컴퓨트를 찾아 깨우고 연결을 넘긴다. HTTP/WebSocket 기반 serverless 드라이버도 여기서 받는다.
- **`compute_tools`** 컴퓨트 컨테이너 안에서 Postgres를 띄우고 설정(spec)을 적용하는 `compute_ctl`.
- **`control_plane`** 로컬 개발용 `neon_local` CLI. 운영 컨트롤 플레인은 이 저장소에 없다.

## write

- **WAL push** 컴퓨트의 WAL proposer(백그라운드 워커)가 safekeeper들에 WAL을 push한다. 일반 스트리밍 복제는 replica가 접속해서 당겨 가지만, Neon은 primary가 밀어 넣는다.
- **커밋 조건** safekeeper 과반수가 fsync하면 트랜잭션이 커밋된다.
  - Paxos 변형 프로토콜을 쓰고 TLA+ 명세가 있다.
  - 컴퓨트가 하나뿐인데도 합의가 필요한 이유는 교체 중에 두 컴퓨트가 잠깐 동시에 떠 있을 수 있어서, 쓰기 주체를 하나로 보장해야 하기 때문이다.
- **pageserver로 전달** pageserver는 safekeeper에서 일반 스트리밍 복제 프로토콜로 WAL을 받아 처리한다. S3 업로드까지 끝난 구간은 safekeeper에서 지운다.
- **safekeeper를 거치는 이유** S3에 직접 쓰지 않는 이유는 지연 때문이다. pageserver는 복제본이 없는 단일 노드라 잃을 수 있고, 커밋마다 S3를 기다릴 수는 없으니 최근 WAL을 safekeeper 쿼럼이 임시로 내구성 있게 들고 있는다.

## read: GetPage@LSN

컴퓨트는 버퍼 캐시와 Local File Cache에 없는 페이지를 pageserver에 `(relation, block, LSN)`으로 요청한다. pageserver는 그 LSN 시점의 페이지를 이미지 + WAL replay로 재구성해 돌려준다.

- **last-written LSN** 컴퓨트는 페이지를 evict할 때 그 페이지의 LSN을 기억했다가 다시 읽을 때 사용한다. 항상 최신 LSN으로 요청해도 결과는 맞지만, pageserver가 최근 WAL이 도착할 때까지 기다려야 해서 느리다.
- **backpressure** 요청한 LSN의 WAL이 아직 pageserver에 안 왔으면 pageserver는 도착할 때까지 기다린다. 이 지연이 커지지 않도록 `max_replication_{write,flush,apply}_lag`로 backpressure를 건다.
- **prefetch** pageserver까지 왕복 지연이 로컬 디스크보다 훨씬 크고 OS readahead도 못 쓰기 때문에 prefetch 패치가 성능에 결정적이다.
- **WAL redo** Postgres 바이너리를 `--wal-redo` 모드로 별도 프로세스에서 돌린다. redo 로직을 Rust로 다시 짜는 대신 Postgres 코드를 재사용하고, 악의적인 WAL에 대비해 seccomp로 샌드박싱한다.

## 저장 구조: layer 파일

pageserver는 key(relation+block) × LSN 2차원 공간을 불변(immutable) 파일로 덮는다. LSM 트리와 비슷하다.

- **In-memory layer** 들어오는 WAL을 페이지별로 모아 두는 reorder buffer
- **Delta layer** key 범위 × LSN 범위의 WAL 레코드 묶음. 전체 key 범위를 덮으면 L0, 일부만 덮으면 L1
- **Image layer** 특정 LSN 시점의 key 범위 스냅샷
- **flush와 compaction** 메모리가 차면 L0 delta로 flush하고, L0가 쌓이면 compaction이 key 범위별 L1로 다시 자른다. 모든 layer는 S3에 올라가고, 로컬에 없으면 S3에서 받아온다.
- **브랜치와 PITR** 브랜치는 부모 타임라인과 분기 LSN(`ancestor_lsn`)만 기록한다.
  - 자식 브랜치에서 수정되지 않은 페이지는 부모의 layer를 분기 LSN 기준으로 읽으므로, 브랜치 생성은 복사 없는 copy-on-write이다.
  - 과거 LSN에서 브랜치를 따는 것이 곧 PITR이다.
- **GC** GC horizon(기본 64MB, PITR 보존 기간으로 조정)보다 오래됐고 더 새 버전이 있으며 자식 브랜치가 참조하지 않는 layer를 지운다.

## Postgres를 패치해야 했던 이유 (일부)

컴퓨트는 "evict된 페이지는 WAL로 언제든 재구성할 수 있다"는 전제로 동작한다. 이 전제가 깨지는 곳마다 패치가 들어갔다.

- **heap WAL에 `t_cid` 추가** vanilla Postgres는 command id를 WAL에 안 남긴다. Neon은 트랜잭션이 진행 중일 때도 WAL replay로 페이지를 재구성하므로 필요하다. 이 때문에 Neon WAL 포맷은 vanilla와 호환되지 않는다.
- **WAL 없이 만드는 인덱스 빌드 표시** GIN/GiST/SP-GiST는 빌드 중 WAL을 안 남기다가 끝에 한꺼번에 기록한다. 그 사이 페이지가 evict되면 사라지므로 빌드 구간을 smgr에 명시적으로 알린다.
- **시퀀스 캐싱 끔**(`SEQ_LOG_VALS = 0`) 시퀀스 페이지가 evict되면 크래시가 없어도 값이 건너뛰므로 매번 WAL을 남긴다.
- **체크포인트 레코드 없이 기동** 컴퓨트는 pageserver가 만든 basebackup(설정·SLRU만 담은 tarball)으로 뜨고, `neon.signal`에 적힌 LSN에서 시작한다.
- **smgr를 확장에 공개** upstream에 제출했지만 진척이 느리다.
- **장기 목표** 패치를 upstream에 올리거나 확장으로 옮겨서 수정 없는 Postgres를 Neon 스토리지에 붙이는 것이다.

## 현재 상태 (2026-12 기준)

관리형 서비스는 빠르게 움직이지만 오픈소스 저장소는 멈춰 있다. 같은 엔진이 두 갈래로 갈라진 상태이다.

### 회사와 제품

- **2025-05** Databricks가 Neon 인수에 합의했다(보도 기준 약 10억 달러).
- **2026-01-22** Databricks가 같은 엔진을 Lakebase라는 이름으로 AWS에 GA했다. Azure는 2026-03에 GA됐다.
  - Neon 측 설명으로는 기술 차이는 없고 접근 경로만 다르다고 한다. Databricks로 쓰면 Unity Catalog·레이크하우스와 연결되고, neon.com으로 쓰면 개발자용 백엔드에 연결된다.
- **2026-08** Neon의 DB 제품명이 Lakebase Postgres로 바뀌었다. "Neon"은 DB를 포함한 백엔드 플랫폼 이름이 됐다.
- **2026-08-11** Databricks가 ElectricSQL을 인수했고, Electric 팀은 Neon 팀에 합류했다. WASM Postgres인 PGlite와 Postgres↔클라이언트 sync 엔진이 함께 들어왔다.
- **2026-09-17** Neon 백엔드가 GA됐다.
  - Lakebase Postgres, Object Storage, Functions, Managed Better Auth, AI Gateway로 구성되고, 브랜치를 만들면 DB뿐 아니라 스토리지·함수·auth도 함께 갈라진다.
  - AI 에이전트가 환경을 만들고 지우는 용도를 주 타깃으로 잡았다.
- **LTAP**(Lake Transactional/Analytical Processing) 데이터가 이미 오브젝트 스토리지에 있으니, 스토리지 계층이 같은 데이터를 컬럼 포맷으로도 내보내서 OLTP와 분석이 사본 하나를 공유하게 한다는 구상이다.
  - Databricks는 Unity Catalog 데이터를 compute를 거치지 않고 스토리지에 바로 써 넣는 LTAP Direct Writes를 2026-11-18에 GA했다.
- **Postgres 버전 반영** 관리형 서비스는 Postgres 19.0을 출시 당일(2026-11-19) 지원했다. 18.7, 17.12도 upstream 릴리스 당일 반영했다.

### 오픈소스 저장소

- **`neondatabase/neon`** 2025-10 이후 실질적인 커밋이 없다. 마지막 커밋은 2026-08-31 오타 수정이고, vendoring한 Postgres는 여전히 17.5다(관리형은 19.0).
- **`neondatabase/postgres`** `REL_18_STABLE_neon` 브랜치까지 있지만 2026-04-09 이후 push가 없다.
- **다른 저장소와 비교** Neon 조직의 다른 저장소(MCP 서버, agent skills, electric 등)는 매일 갱신된다. 저장소별 push 날짜를 비교한 것이고, 엔진 개발이 비공개 저장소로 옮겨갔다는 것은 공식 발표가 아니라 추론이다.
- **답변 없는 이슈** PG18 지원을 묻는 #12945(2026-09) <https://github.com/neondatabase/neon/issues/12945> 와 오픈소스 유지를 요청한 #12953(2026-10) <https://github.com/neondatabase/neon/issues/12953> 에 Neon 측 답변이 없다.
- **커뮤니티 포크** 회귀 테스트가 Neon 내부 S3 데이터에 의존해서 외부에서는 테스트를 돌리기 어려웠는데, 포크들이 이 의존성부터 걷어냈다.
  - **jclab-oss/neon** <https://github.com/jclab-oss/neon> 내부 인프라 의존을 걷어내고 PG 17.8, 18.2를 반영했다.
  - **matisiekpl/neond** <https://github.com/matisiekpl/neond> PG18 포팅과 gc-compaction 패치. 작성자 본인이 AI 도구로 작성했다고 밝혔다.
  - **Peat** jclab 포크를 이어받아 PG 18.7, 19.0을 지원하고 Kubernetes operator를 추가했다.
- **정리** 이 저장소의 코드로 설계를 공부하기에는 여전히 좋다. 다만 관리형 Neon·Lakebase의 현재 동작과는 1년 넘게 벌어져 있다고 보는 게 맞다.

---
참고

- <https://github.com/neondatabase/neon>
- `docs/pageserver-storage.md`: layer, 브랜치, GC 예제
- `docs/walservice.md`, `docs/safekeeper-protocol.md`: WAL 서비스와 합의 프로토콜
- `docs/core_changes.md`: Postgres 패치 전체 목록
- `docs/rfcs/`: 설계 RFC 61개 (샤딩, generation, LSN lease 등)
- <https://github.com/neondatabase/neon/issues/12945>
- <https://github.com/neondatabase/neon/issues/12953>
- <https://github.com/jclab-oss/neon>
- <https://github.com/matisiekpl/neond>
- 관련: [pgbouncer](./pgbouncer.md), [Postgresql Transaction Wraparound](./Postgresql%20Transaction%20Wraparound.md)
