# phase-01: 규약 재정의 (conventions-reset)

> 본 phase 의 모든 SPEC 을 한 파일에 요점/방향성으로 나열합니다.
> *구체적* 작업 내용은 `specs/spec-01-{seq}-{slug}/spec.md` 에서 다룹니다.
>
> 본 문서는 "이번 phase 에서 무엇을 어디까지 할 것인가" 를 한 번에 보기 위한 *업무 지도* 입니다.

## 📋 메타

| 항목 | 값 |
|---|---|
| **Phase ID** | `phase-01` |
| **상태** | Planning |
| **시작일** | 2026-12-10 |
| **목표 종료일** | 미정 (spec 3개 기준) |
| **소유자** | changsik |
| **Base Branch** | `phase-01-conventions-reset` (첫 hk-ship 시 생성) |

## 🎯 배경 및 목표

### 현재 상황

이 저장소는 "설계를 내가 먼저 알고, 에이전트에게 *이 설계로* 지시한다"를 목표로 한다(README). 그런데 기존 `CONVENTIONS.md`는 목표를 두 번 재정의하는 동안 덧대어져 **규칙이 엉켜 있다** — 예: "수확 후 작성" 같은 삭제된 문서 전제가 `index.md`에 남아 있고, "일반 문서 작업은 main에 바로 커밋"이 새로 설치한 harness-kit의 main 보호와 충돌한다. README가 목표로 세운 **"시나리오로 md 검증"** 은 규약에 형식이 없다.

이전 프로젝트 4곳(design-vault · service-foundry · rag-ingestion · thinking-skills)을 보면 레이어 · 에러 처리 · 멱등성 · 멀티테넌시 · 테스트 전략 같은 결정이 **프로젝트마다 다시 내려졌다**. 이 반복을 끊으려면 설계 내용보다 먼저 **설계를 담는 틀(규약)** 이 굳어야 한다. 틀이 흔들리면 이후 모든 설계가 다시 고쳐진다.

사용자 결정(2026-12-10): 기존 CONVENTIONS · 에이전트용 규칙은 **처음부터 재정의해도 된다**. 여기서 "에이전트용 규칙"은 이 저장소가 배포할 `AGENTS.md` · `SKILL.md` 형식을 뜻한다(harness-kit의 `agent.md`가 아님).

### 목표 (Goal)

새 `CONVENTIONS.md`(및 연관 `index.md`)가 다음 세 가지를 **모호함 없이** 정의한 상태:
1. 설계 단위 · 디렉토리 · 이름 · 규칙 ID — "설계 하나는 무엇으로 이루어지는가"
2. md 검증 방식 — 코드 없이 설계가 맞는지 확인하는 체크리스트 · 시나리오 형식
3. 에이전트용 규칙 형식 — `SKILL.md` · `AGENTS.md` 에 무엇을 넣고 무엇을 넣지 않는가

### 성공 기준 (Success Criteria) — 정량 우선

1. 새 `CONVENTIONS.md` 에 설계 단위를 구성하는 **모든 파일의 템플릿**이 있고, 각 템플릿의 절마다 "무엇을 쓰는가" 한 줄 설명이 있다 (빈 절 0개).
2. md 검증 형식(체크리스트 + 시나리오)에 **예시 1개 이상**이 들어 있고, 체크 항목이 모두 예/아니오로 답할 수 있다.
3. 기존 규약과 harness-kit 규칙 사이 **충돌 0건** (main 직접 커밋 · 커밋 제목 형식 등) — phase 시나리오 2로 확인.
4. `index.md` 에 삭제된 문서 · 폐기된 전제를 가리키는 문구 **0건**.

## 🧩 작업 단위 (SPEC + phase-FF)

> 본 절은 phase 의 *작업 지도* 입니다. phase 설계 시 각 작업을 크기에 맞게 미리 배치합니다 — 실질적/불확실 → **SPEC**(아래 표), 작고 가역적인 1–2 commit → **phase-FF**(맨 아래 목록, spec 산출물 없음, → ADR-004).
> SPEC 은 *요점 + 방향성 + 참조* 까지만 적습니다. 자세한 spec/task 는 `specs/spec-01-{seq}-{slug}/` 에서 작성합니다.
> sdd 가 `<!-- sdd:specs:start --> ~ <!-- sdd:specs:end -->` 사이를 자동 갱신하므로 마커는 그대로 두세요.

<!-- sdd:specs:start -->
| ID | 슬러그 | 우선순위 | 상태 | 디렉토리 |
|---|---|:---:|---|---|
| `spec-01-01` | design-unit | P? | Merged | `specs/spec-01-01-design-unit/` |
| `spec-01-02` | md-verification | P? | Merged | `specs/spec-01-02-md-verification/` |
| `spec-01-03` | agent-facing-format | P? | Merged | `specs/spec-01-03-agent-facing-format/` |
<!-- sdd:specs:end -->

> 상태 허용값: `Backlog` / `In Progress` / `Merged`
> sdd가 ship 시 자동으로 `Merged`로 갱신합니다. `In Progress`는 active spec에 자동 마킹됩니다.

### spec-01-01 — 설계 단위 · 디렉토리 재정의 (`design-unit`)

- **요점**: "설계 하나"를 이루는 파일 구성 · 디렉토리 · 이름 규칙 · 규칙 ID 체계를 새로 정하고 `CONVENTIONS.md` 골격을 다시 쓴다.
- **방향성**: 기존 4파일(explainer · decision · SKILL · checklist) 구조를 **유지할지부터 다시 결정**한다. 비교 대상 — design-vault(explainer · decisions · glossary 분리), service-foundry(ADR 번호 + explainer), Agent Skills 규격, arc42 · MADR. 결정은 선택지 비교 표로 남긴다. `index.md` 구조도 함께 재구성.
- **참조**:
  - `README.md` §목표 · §무엇을 담나
  - `docs/research/benchmark.md` §반영 결정
  - design-vault `WIKI.md` · `db-design/platform_db/CONVENTIONS.md`, service-foundry `docs/CONVENTIONS.md`
- **연관 모듈**: `CONVENTIONS.md`, `index.md`

### spec-01-02 — md 검증 방식 정의 (`md-verification`)

- **요점**: 코드를 돌리지 않고 설계를 검증하는 형식 — 체크리스트 + 시나리오(Given/When/Then 등) — 을 정의한다.
- **방향성**: design-vault의 `bdd-scenarios`(화이트박스) · `e2e-journeys`(블랙박스) · `requirements` 추적 매트릭스, Well-Architected 점검 질문을 비교해 이 저장소용 형식을 고른다. "에이전트가 낸 설계안을 이 체크리스트와 대조한다"(README 사용법)가 실제로 가능한지 예시 1개로 보인다.
- **참조**:
  - design-vault `core/bdd-scenarios.md` · `core/e2e-journeys.md` · `core/requirements.md`
  - Google Cloud Well-Architected (benchmark.md §B)
- **연관 모듈**: `CONVENTIONS.md` (검증 절)

### spec-01-03 — 에이전트용 규칙 형식 (`agent-facing-format`)

- **요점**: `SKILL.md` 에 담을 것 / 담지 않을 것 · 분량, 그리고 프로젝트 `AGENTS.md` 와 설계 스킬의 관계(프로젝트가 쓰는 설계를 어디에 어떻게 선언하나)를 정한다.
- **범위 조정 (2026-12-10)**: 골격 · 규칙 표 · 수정 지시 흐름은 spec-01-01/02 에서 확정. 설치 · 복사 · 링크 방식은 실제 설계가 쌓인 뒤 근거를 갖고 정하도록 Phase 10 으로 이관 (사용자 승인).
- **방향성**: Agent Skills 공개 스펙 · AGENTS.md 표준 · ruler/rulesync(정본 1개 → 도구별 파일)를 기준으로, "모델이 모르는 것(우리 선택 · 규칙 · 흔한 실수)만 짧게" 원칙(2026-12-09 결정)을 유지할지 재검토한다. Thingking ↔ rag-ingestion 사이 규칙 복사 · 드리프트 사례를 근거로 쓴다.
- **참조**:
  - `docs/research/benchmark.md` §A
  - `docs/research/past-projects.md` §2 (규칙 복사 · 드리프트)
- **연관 모듈**: `CONVENTIONS.md` (에이전트용 절)

### phase-FF 예정 항목 (spec 미생성)

> 작고 가역적인 1–2 commit 항목. spec 산출물 없이 phase base 브랜치에 직접 커밋(phase-FF, → ADR-004). phase 승인이 항목 실행을 위임하므로 항목별 재승인 불필요. 착수 시 §11.3 재검증으로 크기를 재확인하고, 커질 경우 SPEC 으로 승격합니다. (draft — 진행 중 조정 가능)

| 항목 | 요점 | 예상 commit |
|---|---|:---:|
| ✅ 작업 · 커밋 방식 정리 | CONVENTIONS `운영` 절을 harness-kit 규칙(브랜치 · 커밋 제목 · SDD)과 맞추고 충돌 문구 제거 | 1 |
| ✅ 저장소 위생 | `.gitignore` · `CLAUDE.md` · `.claude/` 추적 여부 정리 (설치 부산물) — `9ec986e` | 1 |
| ✅ CHANGELOG 기록 | 규약 재정의를 `[MAINT]`/`[DECISION]` 으로 기록 | 1 |

## 📌 결정 기록 (Review)

> Phase PR review 중 발생한 결정·합의·발견을 누적합니다. Spec walkthrough 의 결정 기록과 동일 패턴이며 Phase 레벨 living decision log 역할 (→ agent.md §6.3.2).

| 이슈 | 선택지 | 결정 | 이유 |
|---|---|---|---|
| 기존 CONVENTIONS 처리 | 보수 / 재정의 | 재정의 | 사용자: "기존 룰이 엉망이라 다시 시도하는 것" (2026-12-10) |
| "AGENT 규칙"의 의미 | harness-kit `agent.md` / 배포용 `AGENTS.md` · `SKILL.md` | 배포용 형식 | 사용자 선택 (2026-12-10). harness-kit 파일은 `sdd update` 로 덮어써짐 |
| 백로그 기록 방식 | FF(Icebox만) / SDD-P | SDD-P | 규약은 이후 모든 설계의 틀이라 PR 리뷰를 거친다 (사용자 선택) |
| 설계 단위 (spec-01-01) | A 4파일 / B 층 분리 / C 단일 문서 / D 3파일 | D 3파일 | 배포성 + 규칙 정본 한 곳. `checklist.md` 폐지, 규칙 표에 `확인 방법` 열 (사용자 선택, `docs/research/design-unit-options.md`) |
| md 검증 방식 (spec-01-02) | ⓐ 규칙 체크 / ⓑ 변경 시나리오 / ⓒ Gherkin / ⓓ 점검 질문 / ⓔ 자동화 | ⓐ+ⓑ+ⓔ + 가이드 점검표 | 정적(ⓐ) · 동적(ⓑ) 상호 보완, 둘 다 코드 없이 예/아니오. Gherkin 은 구체 시스템 필요, 점검 질문은 킥오프로 (사용자 선택, `docs/research/md-verification-options.md`) |
| spec-01-03 범위 | 줄여서 spec / 원래 범위 / phase-FF | 줄여서 spec — 설치 방식은 Phase 10 | 골격 · 규칙 표는 이미 확정. 설치 방식은 설계가 쌓여야 근거가 생김. `AGENTS.md` 관계는 Phase 2 지시 장면의 전제라 지금 필요 (사용자 승인) |
| 에이전트용 형식 (spec-01-03) | (가) G1 규격 상한 / G2 150줄 / G3 150줄+규칙 15 · (나) N1 선언 목록 / N2 규칙 인라인 / N3 스킬 단독 | G3 · N1 | 정본 한 곳(드리프트 방지) · 확실한 스킬 활성화 · 규칙 ID 단위 벗어남 기록. N1 표가 Phase 2 킥오프 시트의 산출물 (사용자 선택, `docs/research/agent-facing-format-options.md`) |
| 세 결정의 ADR 이관 | ADR 로 옮김 / 비교 문서 + CHANGELOG 유지 | 유지 | 저장소 운영 결정용 ADR 자리가 규약에 없음(`decision.md` 는 설계용). 비교 문서가 결정 절을 갖고 CHANGELOG `[DECISION]` 이 링크 — 정본 한 곳 |
| 세 결정의 ADR 이관 — **재결정** (phase-ship) | 유지 / ADR 추가 | ADR-001~003 추가 | phase-ship 시나리오 2 에서 constitution §6.3 과 충돌 발견 → 위 행의 '유지' 결정을 대체 (사용자 Go 조건) |
| 규약 모호점 5건 (phase-ship 시나리오 1) | 지금 수정 / Phase 2 이월 | Phase 2 이월 | 영역 겹침 · 접두사 · aliases 위치 · status 중복 · 제목 형식 — 실제 설계 1개로 정하는 편이 추측보다 정확 (사용자 선택) |
| harness-kit 설치 파일 추적 (phase-FF) | 전부 추적 / 진입점만 / 추적 안 함 | 전부 추적 | 다른 기기에서 clone 만으로 훅 · 커맨드 동작. `harness.config.json` gitignore=false 로 `sdd update` 후에도 유지. 공개 전 비밀값 없음 확인 (사용자 선택) |
| CHANGELOG 기록 시점 (phase-FF) | 항목마다 / phase 끝에 일괄 | phase 끝에 일괄 | spec-01-01~03 결정을 한 번에 기록하는 편이 이력이 깔끔함 |

## 🧪 통합 테스트 시나리오 (간결)

> 이 저장소는 코드가 없으므로 통합 테스트 = **문서 대조 검증**이다. 실행 명령 대신 사람/에이전트가 아래 시나리오를 수행하고 결과를 "검증 결과"에 남긴다.

### 시나리오 1: 새 규약만 보고 설계 골격을 만들 수 있다
- **Given**: 새 `CONVENTIONS.md` 만 주어진 에이전트 (이전 대화 맥락 없음)
- **When**: "`hexagonal-architecture` 설계 폴더 골격을 규약대로 만들어 줘"라고 지시
- **Then**: 디렉토리 · 파일 이름 · 절 구성이 규약과 100% 일치하고, 규약에 없는 파일을 만들지 않는다
- **연관 SPEC**: spec-01-01, spec-01-03

### 시나리오 2: 규약과 작업 규칙 사이 충돌이 없다
- **Given**: 새 `CONVENTIONS.md` 와 `.harness-kit/agent/constitution.md`
- **When**: 브랜치 · 커밋 제목 · 문서 언어 · 산출물 위치 규칙을 항목별로 대조
- **Then**: 서로 모순되는 항목 0건
- **연관 SPEC**: spec-01-01, phase-FF(작업 · 커밋 방식 정리)

### 시나리오 3: 검증 형식이 예/아니오로 끝난다
- **Given**: spec-01-02 에서 정의한 체크리스트 · 시나리오 예시
- **When**: 임의의 설계안(예: 에이전트가 낸 레이어 구조 한 장)을 대조
- **Then**: 모든 항목이 예/아니오로 판정되고, 판정 불가 항목 0건
- **연관 SPEC**: spec-01-02

### 통합 테스트 실행
```text
수동 대조 검증 — 실행 코드 없음. 결과는 본 문서 "📊 검증 결과" 에 기록.
```

## 🔗 의존성

- **선행 phase**: 없음
- **외부 시스템**: 없음
- **연관 ADR**: 없음 (규약 결정은 이 phase 결정 기록 + CHANGELOG `[DECISION]` 으로 남김)

## 📝 위험 요소 및 완화

| 위험 | 영향 | 완화책 |
|---|---|---|
| 목표 해석이 다시 어긋남 (이력 2회) | 규약을 또 다시 씀 | spec마다 결정 지점을 선택지 표로 제시하고 사용자 확인 후 확정 |
| 규약을 과하게 설계 | 실제 설계 작성 전에 지침만 비대해짐 | 다음 phase(형식 시범)에서 설계 1개로 검증 후 보정. 이 phase 에서는 "필요한 최소"만 |
| 이전 프로젝트 방식을 정답처럼 차용 | 더 나은 업계 방식 누락 | 비교 표에 업계 레퍼런스를 반드시 포함 (README 원칙) |

## 🏁 Phase Done 조건

- [ ] 모든 SPEC 이 merge (`phase-01-conventions-reset` → main)
- [ ] 통합 테스트(문서 대조) 전 시나리오 PASS
- [ ] 성공 기준 측정 결과를 아래 "검증 결과" 섹션에 기록
- [ ] 사용자 최종 승인

## 📊 검증 결과 (phase 완료 시 작성)

**2026-12-10 `/hk-phase-ship`**

| 성공 기준 | 결과 | 증거 |
|---|:---:|---|
| 1. 템플릿 빈 절 0개 | ✅ | 자리 표시 0건, 템플릿 절 모두 `←` 설명 |
| 2. 예/아니오 예시 1개 이상 | ✅ | 판정 행 6개 (CONVENTIONS 가상 설계안 대조) |
| 3. harness-kit 충돌 0건 | ✅ (보정 후) | 최초 1건(결정 기록 위치) → ADR-001~003 추가로 해소. 커밋 범위 `phase-NN` 은 constitution 미규정(훅 통과) |
| 4. index 폐기 전제 0건 | ✅ | grep 0건 |

| 시나리오 | 결과 | 증거 |
|---|:---:|---|
| 1. 규약만으로 골격 생성 | ✅ | 맥락 없는 서브에이전트가 `designs/structure/hexagonal-architecture/` 3파일 + `scenarios.md` 생성, 절 순서 일치, 규약 밖 파일 0. 모호점 5건 → Phase 2 이월 |
| 2. 규약 ↔ harness-kit 충돌 | ✅ (보정 후) | 기준 3 과 동일 |
| 3. 예시 예/아니오 판정 | ✅ | 4항목 판정, 판정 불가 0 |
