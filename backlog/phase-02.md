# phase-02: 형식 시범 + 킥오프 골격 (format-pilot)

> 본 phase 의 모든 SPEC 을 한 파일에 요점/방향성으로 나열합니다.
> *구체적* 작업 내용은 `specs/spec-02-{seq}-{slug}/spec.md` 에서 다룹니다.
>
> 본 문서는 "이번 phase 에서 무엇을 어디까지 할 것인가" 를 한 번에 보기 위한 *업무 지도* 입니다.

## 📋 메타

| 항목 | 값 |
|---|---|
| **Phase ID** | `phase-02` |
| **상태** | Planning |
| **시작일** | 2026-12-10 |
| **목표 종료일** | 미정 (spec 3개 기준) |
| **소유자** | changsik |
| **Base Branch** | `phase-02-format-pilot` |

## 🎯 배경 및 목표

### 현재 상황

phase-01 에서 규약(설계 단위 3파일 · md 검증 · 에이전트용 형식)을 새로 정하고 ADR-001~003 으로 남겼다. 하지만 **이 규약으로 끝까지 써 본 설계는 아직 0개**다. 이전 규약이 무너진 이유도 같았다 — 틀만 있고 실제로 채워 본 적이 없었다.

phase-ship 시나리오 1(맥락 없는 에이전트가 골격 생성)에서 규약만으로는 정할 수 없는 **모호점 5건**이 나왔다: 영역 겹침(`structure` / `repository`) · 규칙 접두사(`LAYER` / `HEX`) · `aliases` 위치 · `SKILL.md` `status` 와 `decision.md` 의 중복 · 제목 형식. 추측으로 정하지 않고 실제 설계 1개를 쓰면서 정하기로 이월했다.

README 목표 4(킥오프 간소화)의 입구인 **킥오프 결정 시트**와 용어집도 아직 자리만 있다.

### 목표 (Goal)

1. `hexagonal-architecture` 1개가 새 규약대로 **완성(성숙도 ✅)** 되어, 이후 설계의 본보기가 된다.
2. 시범 중 드러난 모호점 · 빈틈이 규약에 반영되어 **두 번째 설계부터는 규약만 보고 쓸 수 있다**.
3. 킥오프 결정 시트 · 용어집 골격으로 "새 프로젝트에서 설계를 고르고 `AGENTS.md` 선언 표를 만드는" 흐름이 한 번 돈다.

### 성공 기준 (Success Criteria) — 정량 우선

1. `designs/structure/hexagonal-architecture/` 가 **가이드 점검표 모든 항목 예** (spec-02-01 게이트 B 로 9항목), `SKILL.md` 150줄 · 규칙 15개 이하, `decision.md` status `accepted`.
2. phase-01 이월 모호점 5건이 **모두 `CONVENTIONS.md` 에 결정으로 반영** (미정 0건), 각 결정의 이유가 phase 결정 기록에 있음.
3. 맥락 없는 에이전트가 이 설계의 `SKILL.md` 만으로 설계안을 판정할 때 **판정 불가 0건** (시나리오 2).
4. 킥오프 결정 시트 · `glossary.md` 에 빈 절 0개, 시트로 만든 `AGENTS.md` 선언 표 예시가 규칙을 **복사한 행 0개**.

## 🧩 작업 단위 (SPEC + phase-FF)

> 본 절은 phase 의 *작업 지도* 입니다. phase 설계 시 각 작업을 크기에 맞게 미리 배치합니다 — 실질적/불확실 → **SPEC**(아래 표), 작고 가역적인 1–2 commit → **phase-FF**(맨 아래 목록, spec 산출물 없음, → ADR-004).
> SPEC 은 *요점 + 방향성 + 참조* 까지만 적습니다. 자세한 spec/task 는 `specs/spec-02-{seq}-{slug}/` 에서 작성합니다.
> sdd 가 `<!-- sdd:specs:start --> ~ <!-- sdd:specs:end -->` 사이를 자동 갱신하므로 마커는 그대로 두세요.

<!-- sdd:specs:start -->
| ID | 슬러그 | 우선순위 | 상태 | 디렉토리 |
|---|---|:---:|---|---|
| `spec-02-01` | hexagonal-architecture | P? | Merged | `specs/spec-02-01-hexagonal-architecture/` |
| `spec-02-02` | pilot-verification | P? | Merged | `specs/spec-02-02-pilot-verification/` |
| `spec-02-03` | kickoff-skeleton | P? | Merged | `specs/spec-02-03-kickoff-skeleton/` |
<!-- sdd:specs:end -->

> 상태 허용값: `Backlog` / `In Progress` / `Merged`
> sdd가 ship 시 자동으로 `Merged`로 갱신합니다. `In Progress`는 active spec에 자동 마킹됩니다.

### spec-02-01 — 헥사고날 아키텍처 시범 작성 (`hexagonal-architecture`)

- **요점**: `designs/structure/hexagonal-architecture/` 를 3파일(+ `references/scenarios.md`)로 완성하고, 쓰는 동안 모호점 5건을 결정해 `CONVENTIONS.md` 에 반영한다.
- **방향성**: 원전 조사 먼저(Cockburn 원문 · Onion · Clean 과의 관계) → 비교 문서 `docs/research/` → `decision.md` → `SKILL.md` 규칙 표 → `explainer.md`. 과거 프로젝트(Thingking Clean 4계층 · service-foundry)는 참고 사례로만, 답으로 쓰지 않는다. 모호점은 막히는 지점에서 선택지를 비교해 결정.
- **참조**:
  - `docs/decisions/ADR-001-design-unit.md` · `ADR-002-md-verification.md` · `ADR-003-agent-facing-format.md`
  - `backlog/phase-01.md` 📊 검증 결과 (모호점 5건)
- **연관 문서**: `designs/structure/hexagonal-architecture/**` · `CONVENTIONS.md` · `index.md`

### spec-02-02 — 시범 검증 · 규약 보정 (`pilot-verification`)

- **요점**: 완성된 설계를 ① 가이드 점검표로, ② 대조 절차로(에이전트가 낸 설계안 · 일부러 위반한 설계안) 검증하고, 실패 지점을 규약 또는 설계에 반영한다.
- **방향성**: 맥락 없는 서브에이전트 2개 — 하나는 "이 설계로 주문 모듈 설계안을 짜줘"(지시하기), 하나는 그 설계안을 규칙 표로 판정(지키기). 판정 불가 · 모호한 확인 방법을 고친다. `description` 이 키워드로 잘 잡히는지도 확인.
- **참조**: `CONVENTIONS.md` ✅ 검증 절 (대조 절차 · 가이드 점검표)
- **연관 문서**: `designs/structure/hexagonal-architecture/**` · `CONVENTIONS.md`

### spec-02-03 — 킥오프 결정 시트 · 용어집 골격 (`kickoff-skeleton`)

- **요점**: `kickoff/`(새 프로젝트에서 설계를 고르는 순서 + 점검 질문 → `AGENTS.md` 선언 표) 와 `glossary.md` 골격을 만들고, 가상 프로젝트 1개로 한 번 채워 본다.
- **방향성**: ADR-003 의 선언 목록형 `AGENTS.md` 를 출력물로 두고 거꾸로 설계. Well-Architected 식 점검 질문은 여기로(ADR-002 에서 이관). 설계가 1개뿐이므로 나머지 영역은 "아직 없음" 행으로 두고 형식만 확정.
- **참조**: `docs/decisions/ADR-003-agent-facing-format.md` · `docs/research/md-verification-options.md` (점검 질문 이관)
- **연관 문서**: `kickoff/` · `glossary.md` · `index.md`

### phase-FF 예정 항목 (spec 미생성)

> 작고 가역적인 1–2 commit 항목. spec 산출물 없이 phase base 브랜치에 직접 커밋(phase-FF, → ADR-004). phase 승인이 항목 실행을 위임하므로 항목별 재승인 불필요. 착수 시 §11.3 재검증으로 크기를 재확인하고, 커질 경우 SPEC 으로 승격합니다. (draft — 진행 중 조정 가능)

| 항목 | 요점 | 예상 commit |
|---|---|:---:|
| queue 정리 | `sdd phase done` 이 남긴 `backlog/queue.md` 완료 섹션 갱신 커밋 | 1 |
| CHANGELOG | phase 결과(첫 설계 · 규약 보정 · 킥오프) 기록 | 1 |

## 📌 결정 기록 (Review)

> Phase PR review 중 발생한 결정·합의·발견을 누적합니다. Spec walkthrough 의 결정 기록과 동일 패턴이며 Phase 레벨 living decision log 역할 (→ agent.md §6.3.2).
> review 핑퐁으로 success criterion / 통합 테스트 시나리오 / spec 구성이 바뀌면 본 문서 해당 섹션을 직접 갱신하고, *왜* 그렇게 결정했는지의 이유를 본 표에 추가로 남깁니다.

| 이슈 | 선택지 | 결정 | 이유 |
|---|---|---|---|
| 기록 방식 | SDD-P / 일괄 | SDD-P, base-branch 모드 | phase-01 과 같은 흐름 유지 (사용자 선택 "Phase 2 시작") |
| 헥사고날 우리 기본값 (spec-02-01 게이트 A) | A 순수 헥사고날 / B 헥사고날 + 코어 2층 / C 클린 4원 고정 | B | 바깥 경계는 원전(Cockburn)대로 `MUST`, 코어 안 도메인 ← 애플리케이션 2층은 `SHOULD`. Onion · Clean 과 어휘가 통하고 작은 서비스는 이유를 남기고 생략 가능. C 는 원전보다 엄격(Martin: "4개라는 규칙은 없다")하고 이전 프로젝트 재작업 사례 (사용자 선택) |
| 형식 시범 모호점 5건 (spec-02-01 게이트 B) | 비교 문서 선택지별 | 권장안 5건 모두 — ① 규칙 structure · 강제 수단 repository ② 접두사 = 설계 이름(`HEX`) ③ `aliases` 정본 = `explainer.md` ④ `SKILL.md` status 제거 ⑤ 제목 = 원전 표시 이름 | 스택 중립 · 규칙 ID 1:1 · Agent Skills `metadata` 문자열 제약 · 한 사실은 한 곳에 · 원전 이름 우선 (사용자 선택). 예시는 `EX` 접두사로 분리 |
| 클린 아키텍처와의 관계 (spec-02-01 PR 리뷰) | 이름 유지 + 클린 키워드 / `clean-architecture` 로 개명 / 별도 설계 | **이름 유지 + 클린 · 어니언 키워드** | 내용(포트 · 어댑터 용어의 MUST)과 이름을 맞추고, 실무에서 부르는 이름(클린)으로도 활성화되게. 개명은 에이전트가 4원 고정 모델로 읽을 위험. `aliases` 에는 넣지 않음 — 동의어가 아니라 같은 계열 (사용자 선택) |
| 시범 검증 보정 (spec-02-02 게이트) | F1~F6 · C1 · C2 중 선택 | 모두 반영 | 오탐 1(HEX-007) · 미탐 후보 1(HEX-006)의 원인이 확인 방법 문구. 판정 기준 엇갈림(본문 vs 확인 방법) · 정답표 오류(HEX-009) 재발 방지 (사용자 선택) |
| 설계안에 없는 정보의 판정 (spec-02-02 재검증) | 없으면 없는 것 / 판정 불가 = 보완 요청 | 없으면 없는 것 | 존재형은 아니오 · 금지형은 예, 판정 불가는 자기모순일 때만. 판정이 한 번에 끝나고 설계안이 근거 책임을 짐 (사용자 선택) |
| 킥오프 결정 표의 구성 (spec-02-03) | 영역 10행 / 결정 12행 | 결정 12행, 되돌리기 비싼 순 | 영역 하나에 결정이 여럿이라 한 줄로 끝나지 않음. Phase 3~9 가 채울 목록이 됨 (사용자 승인) |
| 쓰지 않는 설계 · 미정인 결정 (spec-02-03) | ADR-003 그대로 / 미채택 · 미정도 적기 | `AGENTS.md` 에 미채택 · 미정도 적기 | 적지 않으면 에이전트가 설계를 잘못 꺼내거나 정하지 않은 것을 추측함 (사용자 승인) |
| 킥오프 시트를 보는 단위 (PR #7 리뷰) | 12행 순서대로 / 만드는 것별 묶음 | **공통 · 백엔드 · 프론트 · AI 묶음** + 시작 / 나중 구분, 시트는 에이전트가 읽음 | 쓰는 쪽은 백엔드만 · 프론트만일 수 있고 하나씩 읽기엔 무리 (사용자 지적 · 승인). 설계에도 `target` 을 표시해 Phase 10 에서 묶음별 설치가 가능 |

## 🧪 통합 테스트 시나리오 (간결)

> 코드 없는 저장소 — 통합 테스트 = 문서 대조 검증 (`CONVENTIONS.md` ✅ 검증 절).

### 시나리오 1: 지시하기 — 설계 이름만으로 설계안 생성
- **Given**: 맥락 없는 에이전트가 `designs/structure/hexagonal-architecture/` 만 읽을 수 있다
- **When**: "hexagonal-architecture 로 주문 모듈 설계안을 짜줘" 라고 지시한다
- **Then**: 설계안이 규칙 표의 `MUST` · `MUST NOT` 을 모두 충족한다 (대조 절차 판정표로 확인)
- **연관 SPEC**: spec-02-01, spec-02-02

### 시나리오 2: 지키기 — 위반 설계안 탐지
- **Given**: 의존 방향 · 포트 위치 등을 일부러 어긴 설계안
- **When**: 맥락 없는 에이전트가 `SKILL.md` 규칙 표로 판정한다
- **Then**: 어긴 지점마다 해당 규칙 ID 를 지목하고, 판정 불가 행이 0개다
- **연관 SPEC**: spec-02-02

### 시나리오 3: 킥오프 → `AGENTS.md`
- **Given**: 가상 프로젝트 1개 (스택 · 팀 규모 · 요구 몇 줄)
- **When**: 킥오프 결정 시트에서 만드는 것에 해당하는 묶음을 채운다 (PR #7 리뷰로 변경 — 이전: 위에서부터 채운다)
- **Then**: 채택 설계 + 일탈(규칙 ID + ADR) + 미정인 결정만 담긴 `AGENTS.md` 선언 표가 나오고, 규칙 본문을 복사한 행이 0개다
- **연관 SPEC**: spec-02-03

### 통합 테스트 실행
```text
코드 없음 — phase-ship 시 맥락 없는 서브에이전트로 시나리오 1~3 을 수행하고 판정표를 📊 검증 결과에 기록
```

## 🔗 의존성

- **선행 phase**: phase-01 (규약 재정의)
- **외부 시스템**: 없음
- **연관 ADR**:
  - `docs/decisions/ADR-001-design-unit.md`
  - `docs/decisions/ADR-002-md-verification.md`
  - `docs/decisions/ADR-003-agent-facing-format.md`

## 📝 위험 요소 및 완화

| 위험 | 영향 | 완화책 |
|---|---|---|
| 시범이 여러 설계로 번짐 (Onion · Clean 까지 각각 작성) | phase 가 늘어짐 | 이번엔 1개만. 관계는 `explainer.md` 비교 절과 `aliases` 로 처리 |
| 과거 프로젝트 방식을 답으로 옮겨 적음 | 업계 기준과 어긋난 기본값 | 원전 조사 먼저, 과거 사례는 비교 문서의 한 행으로만 |
| 시범 결과로 ADR 이 뒤집힘 | phase-01 결정 재작업 | 뒤집을 땐 새 ADR 로 대체(supersede), 기존 ADR 은 수정하지 않음 |

## 🏁 Phase Done 조건

- [ ] 모든 SPEC 이 merge (`phase-02-format-pilot` → main)
- [x] 통합 테스트 전 시나리오 PASS
- [x] 성공 기준 정량 측정 결과 (본 문서 하단 "검증 결과" 섹션에 기록)
- [x] 사용자 최종 승인 (2026-12-11 Go)

## 📊 검증 결과 (phase 완료 시 작성)

> 2026-12-11 측정.

### 성공 기준

| # | 기준 | 결과 | 증거 |
|:---:|---|:---:|---|
| 1 | `hexagonal-architecture` 완성 | ✅ PASS | 가이드 점검표 10/10 · `SKILL.md` 65줄 · 규칙 11개 · `decision.md` `accepted` |
| 2 | 모호점 5건 결정 | ✅ PASS | 5건 모두 `CONVENTIONS.md` 에 반영, 이유는 위 결정 기록 |
| 3 | 판정 불가 0건 | ✅ PASS | 시나리오 1 · 2 의 판정 28칸에서 0건 |
| 4 | 킥오프 · 용어집 빈 절 0, 규칙 복사 0 | ✅ PASS | 빈 절 0개 · 복사한 행 0개 |

### 통합 테스트 — 맥락 없는 에이전트 4개

| # | 시나리오 | 결과 | 증거 |
|:---:|---|:---:|---|
| 1 | 지시하기 | ✅ PASS | 새로 쓴 주문 모듈 설계안을 다른 에이전트가 판정 — 규칙 11개 · 시나리오 3개 모두 예 |
| 2 | 지키기 | ✅ PASS | 위반 설계안 B — 놓친 것 0, 판정 불가 0. 기대와 다른 판정 1칸(HEX-008, 아래) |
| 3 | 킥오프 | ✅ PASS | 질문 4개 → 답 → `AGENTS.md`. 규칙 복사 0. 기대와 다른 칸 1개(인증, 아래) |

**기대와 달랐던 2칸**
- **HEX-008** (시나리오 2): 기대는 예, 판정은 아니오. 조회 조율이 핸들러에 있어 규칙 본문을 어긴다는 판정이고, 판정자가 맞다. 확인 방법이 불변식의 자리만 묻고 조율의 자리는 묻지 않는다.
- **인증** (시나리오 3): 기대는 "정함(일부)", 에이전트는 "미정 + 들은 요구". 들은 내용은 남았으므로 잃은 것은 없다.

**한계**: 시나리오마다 한 번씩만 돌렸고, 시나리오 2 의 설계안 B 는 spec-02-02 에서 쓴 것을 다시 썼다.

### 이월 (Phase 3)

- HEX-008 확인 방법에 "조율이 애플리케이션에 있나" 추가
- SCN-HEX-01 은 "아니오"가 통과라 판정 칸과 반대 — 판정자 2명이 모두 헷갈린다고 함
- 코어를 부르지 않는 백그라운드 프로세스(아웃박스 전달기)를 주도 · 피주도 중 무엇으로 볼지
