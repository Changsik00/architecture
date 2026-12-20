# Backlog Queue

> 본 문서는 *대시보드* 입니다. "지금 무엇을 하고 있고, 다음에 무엇을 해야 하는가"를 한눈에 보기 위함.
>
> **자동 갱신 마커**: `active`, `specx`, `done` — 마커 (`<!-- sdd:... -->`) 사이는 sdd 가 관리하므로 그대로 두세요.
> **사람 편집 섹션**: `🧊 Icebox`, `📋 대기 Phase` — 자유 메모.

## 📦 진행 중 Phase

<!-- sdd:active:start -->
- **phase-06** — 보안 — 인증 · 인가 · 비밀 관리 (security) — 1 spec — 다음: spec-06-01-authentication
<!-- sdd:active:end -->

## 📥 spec-x 대기

<!-- sdd:specx:start -->
없음
<!-- sdd:specx:end -->

## 🧊 Icebox

> 아이디어·보류 항목 보관소. 실행 불가. 관련 항목이 쌓이면 Phase로, 단발이면 spec-x로 승격.
> 이 섹션은 sdd가 건드리지 않습니다. 자유롭게 편집하세요.

<!-- 예시:
- [ ] 아이디어: sdd stale detection 자동화
- [ ] 보류: spec-05-02 (dependency 해소 후 재검토)
-->

## 📋 대기 Phase

> 다음에 진행할 phase 를 자유롭게 메모합니다 (사람이 직접 편집).
> 자동 갱신되지 않습니다 — Icebox 와 동일한 정책.

> 2026-12-10 초안. 근거: 이전 프로젝트 4곳에서 반복된 결정 + `docs/research/benchmark.md`. 순서는 "재작업 비용이 컸던 순 · 킥오프 결정 순". phase-01 결과에 따라 재검증한다.

| 순서 | 주제 | 담을 것 (설계 이름은 원전 이름 우선) | 이전 프로젝트 근거 |
|:---:|---|---|---|
| 2 | 형식 시범 + 킥오프 골격 | 새 규약으로 `hexagonal-architecture` 1개 완주 → 규약 보정, 킥오프 결정 시트(= ADR-003 선언 표를 채우는 순서, 점검 질문 포함) · `glossary.md` 골격. **phase-01 이월 모호점 5건**: 영역 겹침(structure/repository) · 접두사(`LAYER`/`HEX`) · `aliases` 위치 · `SKILL.md` `status` 중복 · 제목 형식. 가이드 점검표 실사용 보정 | — |
| 3 | 구조 · 저장소 | 레이어 · 의존 방향 강제 · `modular-monolith` · monorepo 패키지 구조 · **헥사고날 보정 3건(phase-02 검증 결과 이월)** | Thingking Clean 4계층 · rag-ingestion 재작업 ~12 spec · service-foundry ADR 0002/0003/0015 |
| 4 | 횡단 정책 | 에러 처리 계층(`APIERR` 접두사 재사용 금지) · 경계 입력 검증 · 계약 위치 | rag-ingestion 053~058 · service-foundry ADR 0008/0009/0010/0011/0020/0027 |
| 5 | 데이터 · 런타임 | 식별자 · `unit-of-work` · `idempotency-key` · `transactional-outbox` · 멀티테넌시 · 큐 · 비동기 작업 | design-vault decisions · service-foundry ADR 0022/0024/0028 · rag-ingestion dedup |
| 6 | 보안 | 인증 · 세션 · 인가 모델(RBAC/ReBAC · fail-closed · BOLA) · 비밀 관리 | service-foundry ADR 0006/0013/0014/0023 · design-vault 3-gate |
| 7 | 테스트 · 관측성 | `test-shape-by-system` · 실제 DB 통합 테스트 · 로그 · 트레이스 · 메트릭 · request-id | Thingking Mock 교훈 · design-vault BDD/e2e · service-foundry otel |
| 8 | 프론트엔드 | 레이어(FSD 등) · 상태 경계 · HTTP 클라이언트 경계 · 디자인 토큰 | service-foundry `docs/frontend/` · DESIGN/TOKEN |
| 9 | AI | RAG 파이프라인 구조 · 에이전트 상태 머신 · `llm-eval-golden-dataset` | rag-ingestion ADR 020(LangGraph) · rag_pipeline · Thingking |
| 10 | 배포 · 공개 | `AGENTS.md` 생성 · Skills 설치 · **자동 설치 · 새 버전 받기(spec-01-03 에서 이관. 지금은 손으로 복사 — spec-x-kickoff-usage)** · **설계안 대조 절차를 프로젝트에 전달하는 방법(spec-02-02 에서 이관)** · **백엔드만 · 프론트만 골라 설치(설계의 `target`, spec-02-03)** · Pages 공개 · 라이선스 | design-vault lecture |

## ✅ 완료

<!-- sdd:done:start -->
- **phase-01** — 규약 재정의 (conventions-reset) — completed 2026-12-10
- **phase-02** — 형식 시범 + 킥오프 골격 (format-pilot) — completed 2026-12-11
- **phase-03** — 구조 · 저장소 (structure-repository) — completed 2026-12-11
- [x] spec-x-kickoff-usage (완료)
- **phase-05** — 데이터 · 런타임 (data-runtime) — completed 2026-12-13
- **phase-04** — 횡단 정책 — 에러 처리 · 입력 검증 (cross-cutting) — completed 2026-12-19
- [x] spec-x-testing-method (완료)
<!-- sdd:done:end -->

---

## 📖 사용 방법

| 명령 | 동작 |
|---|---|
| `sdd phase new <slug>` | 새 Phase 생성 → 진행 중으로 등록 |
| `sdd phase new <slug> --base` | Phase base branch 모드로 생성 (opt-in) |
| `sdd spec new <slug>` | 진행 중 Phase에 다음 spec 등록 |
| `sdd plan accept` | spec Plan Accept → 실행 모드 진입 |
| `sdd ship` | spec 완료 처리 → Merged 갱신 + state 초기화 + NEXT 안내 |
| `sdd phase done <N>` | Phase 완료 → 완료 섹션으로 이동 |

자세한 사용법: `agent/constitution.md` §3 Work Type Model, `agent/agent.md`
