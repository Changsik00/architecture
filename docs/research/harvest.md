---
type: research
date: 2026-12-10
status: 기록
tags: [architecture, research, harvest]
---

# 수확 — 내가 쓴 기법 · 용어와 반복된 결정

> 2026-12-10. 내 프로젝트 다섯 개의 **문서**(README · ADR · constitution · architecture · spec · wiki)를 기준으로 모았다. 코드는 보지 않았다.
> **전제: 내 방식이 정답이 아니다.** 각 항목을 업계 원전 · 레퍼런스와 나란히 두고, 다르면 무엇이 다른지 적었다.

| 프로젝트 | 성격 | 스택 | 주요 문서 |
|---|---|---|---|
| **service-foundry** (SF) | 운영 가능한 Node/TS 모노레포 보일러플레이트 | NestJS · Next.js · Drizzle · PostgreSQL · BullMQ | ADR 29개 · explainer 37개 · reference · glossary |
| **rag-ingestion** (RAG) | RAG 수집 · 검색 엔진 | FastAPI · LangGraph · Neo4j · ChromaDB · Streamlit | constitution · spec 76개 · docs/architecture 9개 |
| **Thingking** (TK) | 멀티 에이전트 토론 서버 | FastAPI · LangGraph · ChromaDB · OpenWebUI · MCP | constitution · spec 25개 · docs 7개 |
| **design-vault** (DV) | 멀티테넌트 플랫폼 DB 설계 (코드 없음) | PostgreSQL 1순위 | architecture · decisions 13개 · explainers 38편 · lecture |
| **harness-kit** (HK) | AI 코딩 거버넌스 도구 | bash · Claude Code hooks | wiki(patterns · decisions) · ADR 9개 · assumption-registry |

---

## (a) 내가 쓴 기법 · 용어 · 스킬

**공부 우선순위**: ⭐⭐⭐ = 여러 프로젝트의 뼈대라 반드시 원전으로 · ⭐⭐ = 쓰긴 했으나 이해가 얕을 수 있음 · ⭐ = 알아 두면 됨
**자체 용어** 표시(🏷️)는 업계 통용 이름이 아니라 내가 붙인 이름 — 공개 문서에서는 업계 이름과 연결해야 한다.

### 1. 구조 · 레이어

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| Clean Architecture · Dependency Rule | RAG · TK | Robert C. Martin, *Clean Architecture* (2017) | 4계층(Domain · Application · Infrastructure · Interfaces)을 그대로 씀. RAG는 계층 정리로 스펙 8개를 재작업 — 규칙을 **처음부터 도구로 강제하지 않은 것**이 원인 | ⭐⭐⭐ |
| DDD 전술 패턴 (Entity · Value Object · Repository · Domain Service) | RAG | Eric Evans, *Domain-Driven Design* (2003), Vaughn Vernon *IDDD* | 전술 패턴만 쓰고 전략 설계(Bounded Context · Context Map)는 없음 — 레퍼런스는 전략 설계를 더 중요하게 봄 | ⭐⭐ |
| Ports and Adapters (Hexagonal) · Protocol 기반 추상화 | RAG · SF | Alistair Cockburn, *Hexagonal Architecture* (2005) | SF는 Notifier · Cache · Queue · Storage · RateLimiter · SecretsProvider를 포트로 둠. RAG는 `Protocol`로 Repository · LLM을 추상화 | ⭐⭐⭐ |
| framework-agnostic core + framework adapter | SF (ADR-0015 · 0016) | Hexagonal의 변형. Fowler "Presentation Domain Data Layering" | `packages/backend`(순수) ← `packages/nestjs`(어댑터) 단방향, depcruise로 강제. **세 프로젝트 중 가장 성숙한 형태** | ⭐⭐⭐ |
| "안쪽에서 바깥쪽으로 개발" | TK | Clean Architecture 실천법 | 개발 순서 가이드로 유용. 레퍼런스에선 Outside-in TDD(GOOS)와 대비되는 선택 | ⭐ |
| 🏷️ Brain · Nervous System · Memory/Body 3계층 | RAG (Design Guide 005) | 업계 이름 없음 — 가깝게는 Anthropic "Building effective agents"의 routing · workflow 구분, LangGraph의 node · state · tool | **자체 은유.** 공개 시 업계 용어로 다시 설명해야 함 | ⭐⭐ |

### 2. 저장소 · 빌드

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| Monorepo (pnpm workspace + catalog · Turborepo) | SF (ADR-0002 · 0003) | monorepo.tools, Turborepo docs | `packages/<category>/<pkg>` + flat `@repo/*` import | ⭐⭐ |
| 아키텍처 피트니스 함수 (depcruise · knip) | SF | Ford · Parsons · Kua, *Building Evolutionary Architectures* (2017) | 의존 방향 · 미사용 export를 CI · pre-commit에서 차단. RAG · TK는 같은 규칙을 문서에만 둠 | ⭐⭐⭐ |
| contracts 패키지 (FE/BE 공유 스키마) | SF (ADR-0011) | 계약 우선 설계, OpenAPI · tRPC · ts-rest | zod 스키마 공유 | ⭐⭐ |
| Polyglot 전략 (Node 우선, Python은 격리 lane) | SF (ADR-0007) | moonrepo · Nx · Bazel 비교 | AI 작업이 Python이라 생기는 긴장을 명시적으로 다룸 | ⭐⭐ |
| changesets 릴리스 | SF | changesets | — | ⭐ |

### 3. 런타임 · 비동기

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| api · web · worker 분리 | SF | 12-Factor App (프로세스 · 동시성) | 앱 이름은 역할, 프레임워크는 구현 디테일 (ADR-0025) | ⭐⭐ |
| Queue · Worker (BullMQ) | SF | Enterprise Integration Patterns | — | ⭐⭐ |
| Transactional Outbox | SF · DV | microservices.io (Chris Richardson) | DV는 결제 원자성에 사용 | ⭐⭐⭐ |
| Idempotency-Key (결과 replay) | SF · RAG(중복 제거) | IETF Idempotency-Key 헤더 초안, Stripe | RAG는 "문서엔 있는데 코드엔 if-elif"(spec 068)로 재작업 | ⭐⭐⭐ |
| 202 Accepted + Job 조회 | RAG (spec 053) | Microsoft REST Guidelines "Long-running operations", Google AIP-151 | — | ⭐⭐ |
| Graceful shutdown · lifecycle | SF | 12-Factor (Disposability) | — | ⭐ |
| Async Generator 스트리밍 | TK | SSE · HTTP chunked | — | ⭐ |

### 4. 데이터

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| 멀티테넌시 Pool 모델 + PostgreSQL RLS | SF (ADR-0022 · 0024) · DV | AWS SaaS Lens (Silo · Pool · Bridge), PostgreSQL RLS 문서 | **두 프로젝트가 같은 결론.** SF는 비-슈퍼유저 런타임 role · 요청 스코프 tx · fail-closed까지 명문화 | ⭐⭐⭐ |
| 내부 PK 비노출 + public_id | SF (ADR-0028) · DV | Stripe식 prefix ID, OWASP BOLA | **갈림**: SF = uuid v7 PK + 불투명 prefix public_id / DV = BIGINT PK + ULID public_id | ⭐⭐⭐ |
| append-only (금융 · 감사 · 동의) | DV | Event Sourcing 일부 · 감사 로그 관행 | GRANT로 DB 수준 강제 | ⭐⭐ |
| Unit of Work · 트랜잭션 경계 | RAG (spec 076) · SF(요청 스코프 tx) | Fowler *PoEAA* | — | ⭐⭐ |
| 지식 그래프 · 온톨로지 (Neo4j) | RAG | — | — | ⭐ |

### 5. 보안 · 인증 · 인가

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| 🏷️ Consistent Wrapped SDK | SF (ADR-0006 · 0017) | 가깝게는 Adapter 패턴 + "최소 공통 분모 함정" 회피 | 런타임 추상화 대신 **같은 모양의 최소 인터페이스** 컨벤션. 자체 이름 | ⭐⭐ |
| 인증 권위 모드 (native · firebase · supabase) | SF (ADR-0023) · DV(firebase-boundary) | 외부 IdP 위임 vs 자체 구축 | — | ⭐⭐ |
| JWT EdDSA · Refresh Rotation · 재사용 감지 | SF (ADR-0013) | OAuth 2.0 Security BCP (RFC 9700), Auth0 rotation 문서 | — | ⭐⭐ |
| PKCE · argon2id · CSRF · rate limit | SF (ADR-0014) | OWASP ASVS · Cheat Sheets | — | ⭐⭐ |
| 3-gate 인가 (소속 · 결제 · 정책) · role-as-code | DV | RBAC · ABAC, Google Zanzibar(ReBAC) 비교 | 자체 구성 | ⭐⭐ |
| BOLA 방지 | DV · SF | OWASP API Security Top 10 (API1) | — | ⭐⭐ |
| fail-closed | SF (ADR-0024 · 0029) | 보안 설계 원칙 (Saltzer & Schroeder "fail-safe defaults") | — | ⭐⭐ |

### 6. 횡단 관심사

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| Result 타입 + AppError | SF (ADR-0008 · 0009) | Rust `Result`, neverthrow, "Railway Oriented Programming"(Scott Wlaschin) | SF 노트에 4 패러다임(Exception · Result · Effect · Validation) 비교가 이미 있음 | ⭐⭐⭐ |
| 에러 처리 레이어링 (경계 ↔ 도메인) | SF (ADR-0027) · RAG (spec 053 · 058) | Clean Architecture 경계 원칙 | **원칙은 같다**(경계 한 곳에서 HTTP로 변환). 응답 형식은 둘 다 자체 형식 — RFC 9457 Problem Details는 미사용 | ⭐⭐⭐ |
| 경계 검증 (zod · Pydantic) | SF (ADR-0010) · RAG (spec 058) | "Parse, don't validate" (Alexis King) | 둘 다 경계에서 스키마 검증 | ⭐⭐ |
| request-id 전파 (AsyncLocalStorage) · OTel · Prometheus | SF | OpenTelemetry, W3C Trace Context | RAG · TK 문서에는 관측성 설계가 보이지 않음 | ⭐⭐ |

### 7. 테스트 · 품질

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| Commit-level TDD ("No Test, No Commit") | RAG · TK · HK | Kent Beck, *TDD by Example* | HK 가정 레지스트리: "에이전트 TDD는 동어반복 · 가짜 red를 만든다" → 테스트 신뢰 검사 | ⭐⭐ |
| Mock 위주 → 실제 DB 통합 테스트 | TK (004.5) → RAG (072) · SF (e2e 실런타임 role) | Testing Trophy (Kent C. Dodds), Testcontainers | Mock 위주로 갔다가 되돌림 — 레퍼런스와 같은 결론에 늦게 도달 | ⭐⭐⭐ |
| BDD 시나리오 · E2E 여정 | DV | Gherkin (Cucumber) | 설계 문서 단계에서 행위를 고정 | ⭐⭐ |
| 뮤테이션 테스트 · 테스트 신뢰 | HK | Stryker · mutmut | — | ⭐ |
| Golden Dataset · 프롬프트 테스트 20케이스 · 프롬프트 버전 관리 | RAG · TK (constitution §12) | Eval-driven development (OpenAI Evals · Anthropic eval 가이드), LLM-as-judge | "20케이스"는 경험칙. 레퍼런스는 회귀 데이터셋 + 자동 채점 파이프라인 | ⭐⭐⭐ |

### 8. AI 시스템

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| LangGraph 상태 기계 (Linear DAG → Graph) | RAG (ADR 020) · TK | LangGraph 문서 | — | ⭐⭐ |
| Reflexion (반성 후 재시도) | RAG (Ingestion) | Shinn et al., *Reflexion* (2023) | Ingestion은 이력 활용, RAG는 이력 최소화 — 같은 시스템에서 상태 관리를 의도적으로 다르게 | ⭐⭐ |
| Condensed Retrieval (질문 요약 후 검색) · Hybrid Retrieval | RAG | LangChain "condense question", BM25 + vector | — | ⭐⭐ |
| Recursive chunking + overlap | RAG | LangChain splitter 문서 | 레퍼런스는 semantic · late chunking 등 비교를 권함 | ⭐ |
| Selective Archiving (중요할 때만 저장) | TK | — | 데이터 오염 방지 정책 | ⭐ |
| MCP 서버 | TK | Model Context Protocol 사양 | — | ⭐⭐ |

### 9. 작업 방식 · AX · 문서화

| 용어 · 기법 | 쓴 곳 | 업계 원전 · 레퍼런스 | 내 방식 vs 레퍼런스 | 우선 |
|---|---|---|---|:---:|
| SDD (spec → plan → task → walkthrough) | RAG · TK · SF · HK | GitHub Spec Kit (2025), Kiro specs | 레퍼런스와 거의 같은 흐름. HK는 이를 도구로 강제 | ⭐⭐⭐ |
| constitution | RAG · TK · SF · HK | Spec Kit `constitution.md` | **프로젝트마다 복사돼 이미 달라짐** (드리프트) | ⭐⭐ |
| 🏷️ Work Mode (SDD · FF) · Plan Accept · Backlog Law | RAG · TK · HK | 가깝게는 Kiro "spec vs vibe" 모드 | 자체 용어 | ⭐ |
| One Task = One Commit | RAG · TK · HK · 이 저장소 | Atomic commits 관행 | — | ⭐ |
| ADR | SF · DV · HK · RAG | Michael Nygard (2011), MADR | SF는 결정을 번복할 때 원 ADR을 보존하고 참조 노트를 추가 — 레퍼런스와 같음 | ⭐⭐⭐ |
| LLM Wiki (index · log · CONVENTIONS · glossary · MOC) | SF · DV · HK · 이 저장소 | Karpathy "LLM Wiki" 아이디어, Zettelkasten MOC | 사람이 큐레이션 · LLM이 유지 (HK 패턴 `human-curates-llm-maintains`) | ⭐⭐ |
| 가정 레지스트리 (인코딩된 가정 · 깨지는 신호) | HK | Anthropic "harness" 관점, 피트니스 함수의 사촌 | 각 장치가 "모델이 못 한다"는 가정에 기대고 있음을 명시 — 독창적 | ⭐⭐ |
| 훅 단계적 승격 (warn → block) | HK · SF(lefthook) | 정적 분석 도입 관행 | — | ⭐ |
| 독립 서브에이전트 리뷰 | HK | "self-review blind spot" | — | ⭐ |
| explainer · 설계 성숙도 · 스택 콜아웃 | DV · SF · 이 저장소 | Diátaxis(설명 문서 유형) | DV에서 시작해 이 저장소 규약이 됨 | ⭐ |

---

## (b) 킥오프 때 반복된 결정

각 프로젝트가 **시작할 때 (또는 시작 직후 재작업으로)** 정한 것들. `—`는 문서에 없음.

| # | 결정 | SF | RAG | TK | DV | 결과 |
|---|---|---|---|---|---|---|
| 1 | **작업 방식 · 에이전트 규약** | SDD + harness-kit | SDD + constitution | SDD + constitution | LLM Wiki 규약 | 🟢 수렴 — 단, constitution 복사로 드리프트 |
| 2 | **언어 · 백엔드 프레임워크** | NestJS (TS) | FastAPI (Py) | FastAPI (Py) | — | 🔴 갈림 — AI 중심이면 Python, 플랫폼이면 TS |
| 3 | **저장소 구조** | 모노레포 (pnpm · turbo) | 단일 저장소 | 단일 저장소 | — | 🟡 규모 따라 |
| 4 | **레이어 구조 · 의존 규칙** | core + adapter, depcruise 강제 | Clean 4계층 + DDD, 문서로만 → 재작업 8회 | Clean 4계층 | 불변식 15개 | 🟢 원칙 수렴(의존은 안쪽으로) · 🔴 **강제 시점** 갈림 |
| 5 | **런타임 토폴로지** | api · web · worker + 큐 | API + Streamlit + 비동기 Job(202) | API + OpenWebUI + MCP | — | 🟡 "UI · API · 비동기 처리 분리"는 공통 |
| 6 | **프론트엔드** | Next.js App Router | Streamlit | OpenWebUI (외부) | — | 🔴 갈림 — 제품 UI냐 내부 도구냐 |
| 7 | **주 저장소** | PostgreSQL + Drizzle | Neo4j + ChromaDB | 로컬 파일 + ChromaDB | PostgreSQL | 🟡 관계형 기본 + 용도별 추가 |
| 8 | **식별자 체계** | uuid v7 PK + prefix public_id | — | — | BIGINT PK + ULID public_id | 🟢 원칙 수렴(내부 PK 비노출) · 🔴 타입 갈림 |
| 9 | **멀티테넌시 · 격리** | Pool + RLS + 비-슈퍼유저 role | — | — | Pool + RLS | 🟢 수렴 |
| 10 | **인증 · 인가** | 자체 구축 + 외부 IdP 모드, RBAC/ABAC | — | — | Firebase 경계 + 3-gate + role-as-code | 🟡 부분 수렴 |
| 11 | **에러 처리** | Result + AppError, 경계 필터 | 예외 + 전역 핸들러 (053 · 058에서 재작업) | — | — | 🟢 원칙 수렴(경계 한 곳에서 변환) · 🔴 흐름 제어 방식(Result vs 예외)은 언어 관용 따라 |
| 12 | **입력 검증** | zod (경계) | Pydantic (경계) | Pydantic | — | 🟢 수렴 |
| 13 | **관측성** | request-id + pino + OTel + Prometheus | — | — | operability 문서 | 🔴 Python 쪽 공백 |
| 14 | **테스트 전략** | 단위 + 실런타임 e2e | TDD → 실제 DB 통합(072) | TDD, Mock 위주(004.5) | BDD · E2E 여정 | 🟢 결론 수렴(실제 의존성으로 통합 테스트) — 늦게 도달 |
| 15 | **AI 평가 · 프롬프트 관리** | — | Golden Dataset · 버전 · 외부 파일 | 같음 (constitution 복사) | — | 🟢 수렴 — 근거는 경험칙 |
| 16 | **설계 문서화** | ADR + explainer + reference + glossary | spec + docs/architecture | spec + docs | decisions + explainers + glossary | 🟢 수렴 — LLM Wiki형 |
| 17 | **린트 · 품질 게이트** | biome · depcruise · knip · lefthook | ruff | ruff | — | 🟡 언어별 |
| 18 | **배포** | Docker 멀티스테이지 · k8s 예제 · changesets | — | docker-compose | — | 🟡 |

---

## (c) 관찰

**1. 수렴한 것 = 사실상 기본값 후보** (단, 레퍼런스로 다시 검증해야 함)
- 의존은 안쪽으로 — 도메인은 프레임워크를 모른다 (#4)
- 에러는 경계 한 곳에서 HTTP로 변환한다 (#11)
- 입력은 경계에서 스키마로 검증한다 (#12)
- 멀티테넌시는 Pool + RLS (#9), 내부 PK는 밖에 내보내지 않는다 (#8)
- 실제 의존성으로 통합 테스트한다 (#14)
- 결정은 ADR, 개념은 explainer로 남긴다 (#16)

**2. 갈린 것 = 킥오프 시트에서 "조건별 기본값"이 필요한 것**
- 언어 · 프레임워크 (#2), 프론트엔드 (#6) — **시스템 성격**(AI 중심 · 플랫폼 · 내부 도구)에 따라 달라진다
- 저장소 구조 (#3) — 규모 · 앱 수에 따라
- 식별자 타입 (#8) — uuid v7 vs BIGINT + ULID. 같은 사람이 두 번 다르게 정했다 → 근거를 정리해 하나로

**3. 레퍼런스 대비 약한 곳**
- **강제 시점**: RAG는 의존 규칙을 문서로만 두어 재작업 8회. SF는 처음부터 depcruise로 강제해 같은 문제가 없었다 → "규칙은 첫날부터 피트니스 함수로"가 킥오프 항목이어야 한다.
- **에러 응답 형식**: 두 프로젝트 모두 자체 형식. RFC 9457을 검토할 가치가 있다.
- **관측성**: Python 프로젝트에 설계가 없다.
- **AI 평가**: "20케이스"는 경험칙. eval 파이프라인 레퍼런스로 근거를 보강해야 한다.
- **규약 드리프트**: constitution을 프로젝트마다 복사 → 이미 달라졌다. 이 저장소가 정본이 되어야 하는 이유.
- **자체 용어**: Brain/Nervous/Body, Consistent Wrapped SDK, Work Mode — 공개 시 업계 용어와 연결해야 한다.

**4. 이미 잘 정리된 자산** — 새로 쓰기보다 링크 · 요약할 것
- SF `docs/notes/error-handling-paradigms.md` (에러 처리 4 패러다임 비교)
- SF explainers 37편 (auth · backend · platform), DV explainers 38편 (멀티테넌시 · 결제 · 보안)
- HK `assumption-registry.md` · `wiki/patterns.md`

---

## 다음 단계 제안

**킥오프 결정 시트 v1 순서 (초안)** — 앞의 결정이 뒤의 결정을 좁히는 순서

1. 시스템 성격 (AI 중심 · 플랫폼/SaaS · 내부 도구) → 2. 언어 · 프레임워크 → 3. 저장소 구조 → 4. 레이어 구조 · 의존 규칙 + **강제 도구** → 5. 런타임 토폴로지 → 6. 프론트엔드 → 7. 주 저장소 → 8. 식별자 → 9. 멀티테넌시 → 10. 인증 · 인가 → 11. 에러 처리 · 검증 → 12. 관측성 → 13. 테스트 전략 → 14. AI 평가 → 15. 문서화 · 에이전트 규약 → 16. 품질 게이트 · 배포

**첫 설계 후보** — 수렴했고(기본값을 세우기 쉬움) 재작업 비용이 컸던 것

1. `layered-architecture` — 의존 규칙 + 강제 도구 (#4) ⭐⭐⭐
2. `error-handling-layering` — 경계 변환 · 응답 형식 · Result vs 예외 (#11 · #12) ⭐⭐⭐
3. `multi-tenancy-pool-rls` — (#8 · #9) ⭐⭐⭐
4. `test-strategy` — 시스템 성격별 테스트 모양 + 실제 의존성 통합 테스트 (#14) ⭐⭐⭐
5. `llm-eval` — 골든 데이터셋 · 프롬프트 관리 (#15) ⭐⭐⭐
