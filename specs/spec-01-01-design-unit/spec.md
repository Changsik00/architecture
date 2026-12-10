# spec-01-01: 설계 단위 · 디렉토리 재정의

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-01-01` |
| **Phase** | `phase-01` |
| **Branch** | `spec-01-01-design-unit` |
| **Base 브랜치** | `phase-01-conventions-reset` (첫 hk-ship 시 생성 — 그 전까지는 `main` 에서 분기) |
| **상태** | Planning |
| **타입** | Research + Refactor (문서) |
| **작성일** | 2026-12-10 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

`CONVENTIONS.md`(약 15KB)는 이 저장소의 설계 단위를 **4파일 Agent Skill 폴더**로 정의한다 — `designs/<영역>/<설계-이름>/` 아래 `SKILL.md`(지시하기) · `references/decision.md`(정하기) · `references/checklist.md`(지키기) · `explainer.md`(알기). 여기에 `kickoff/` · `glossary.md` · `docs/experiments/` 를 더하고, 규칙 ID(`PREFIX-NNN` + RFC 2119), 원전 이름 우선, 스택 콜아웃, 성숙도 표기를 정해 두었다.

`index.md` 는 이 규약에 맞춰 영역 10개를 비워 둔 카탈로그이며, 여러 칸이 "수확 후 작성"이라는 **삭제된 문서(`harvest.md`) 전제**로 남아 있다.

### 문제점

1. **규칙이 엉켜 있다** — 목표를 두 번 재정의하며 덧댄 결과, 사용자 판단으로 "엉망"인 상태. 사용자는 처음부터 재정의를 허락했다(2026-12-10).
2. **설계 단위가 검증되지 않았다** — 4파일 구조로 끝까지 쓴 설계가 하나도 없다(`api-error-model` 초안은 코드 수준이라 삭제). 이 구조가 "알고 지시하기"에 맞는지 근거가 없다.
3. **이전 프로젝트들은 서로 다른 단위를 썼다** — design-vault는 `decisions/` · `explainers/` · `glossary` 를 **주제와 분리된 층**으로 두었고, service-foundry는 `docs/adr/NNNN` + `docs/explainers/<영역>/` 로 나누었다. 이 저장소는 반대로 **설계 하나에 네 면을 묶었다**. 어느 쪽이 나은지 비교 없이 정해졌다.
4. **`index.md` 에 폐기된 전제가 남아 있다** — "수확 후 작성" 3곳, "이전 후보(재선정 대기)" 절.

### 해결 방안

선택지(최소 3개)를 업계 레퍼런스 · 이전 프로젝트와 비교한 **결정 문서**를 먼저 쓰고, 사용자가 선택한 단위로 `CONVENTIONS.md` 의 *구조 절*(디렉토리 · 설계 단위 · 이름 · 규칙 ID · 상태 표기 · 문서 작성)을 다시 쓴다. 검증 형식(spec-01-02)과 에이전트용 형식(spec-01-03)은 자리만 남긴다. `index.md` 를 새 구조에 맞게 다시 짠다.

## 요구사항

1. **선택지 비교 문서** `docs/research/design-unit-options.md` 를 작성한다.
   - 선택지 최소 3개 — 후보: ① 설계 폴더에 여러 면을 묶음(현 4파일 · Agent Skill 폴더) ② 층 분리(design-vault · service-foundry 식: decisions / explainers / skills 를 따로) ③ 단일 문서(설계 하나 = md 1개, 절로 구분) — 조사 중 더 나은 안이 나오면 추가.
   - 비교 축: "알고 지시하기"(사람 학습 · 에이전트 지시를 둘 다 만족하나), 에이전트에 넘기기 쉬움, 유지 비용(중복 · 드리프트), Pages 공개 적합성, 업계 표준과의 정합(Agent Skills · MADR · arc42 · Diátaxis 등).
   - 각 선택지에 업계 레퍼런스 근거 링크 1개 이상. 이전 프로젝트는 "참고" 칸으로만 넣는다(정답 아님 — README 원칙).
   - 권장안 1개와 그 이유.
2. **사용자 결정 게이트**: 비교 문서 작성 후 실행을 멈추고 사용자가 선택지를 고른다. 결정은 phase-01 결정 기록에 남긴다.
3. **`CONVENTIONS.md` 재작성** — 선택된 단위 기준으로 다음 절을 다시 쓴다.
   - 디렉토리 구조 · 영역 목록
   - 설계 단위를 이루는 파일(또는 절)과 각각의 템플릿, 템플릿의 절마다 "무엇을 쓰는가" 한 줄
   - 설계 이름 규칙, 규칙 ID 체계, 상태(성숙도) 표기, 다루는 높이(아키텍처까지), 스택 표기, 문서 작성 규칙
   - 검증 형식 · 에이전트용 형식 절은 **자리만**: `spec-01-02 에서 정의` / `spec-01-03 에서 정의` 로 표시
   - 기존 규약에서 **유지 · 변경 · 폐기**한 항목을 문서 끝(또는 CHANGELOG)에 표로 남긴다
4. **`index.md` 재구성** — 새 디렉토리 구조와 일치시키고, 삭제된 문서 · 폐기된 전제를 가리키는 문구를 모두 제거한다. 접두사 등록부의 `APIERR` 재사용 금지 기록은 유지한다.
5. `README.md` 의 `📁 구성` · `🧩 무엇을 담나` 표가 새 구조와 모순되면 해당 줄만 고친다(목표 · 원칙 절은 건드리지 않는다).

## Out of Scope

- md 검증 형식(체크리스트 · 시나리오) 정의 → spec-01-02
- `SKILL.md` · `AGENTS.md` 의 내용 · 분량 규칙 → spec-01-03
- 작업 · 커밋 방식(CONVENTIONS `운영` 절의 harness-kit 정합) → phase-FF
- `.gitignore` · `CLAUDE.md` · `.claude/` 정리 → phase-FF
- 실제 설계(`hexagonal-architecture` 등) 작성 → 다음 phase
- README 목표 · 원칙 수정

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **설계 단위 선택** — Task 2 완료 후 실행을 멈추고 `docs/research/design-unit-options.md` 의 선택지 중 하나를 사용자가 고른다. 이 선택이 Task 3~4 의 내용을 결정한다.
> - [ ] 비교 축 5개(위 요구사항 1)가 사용자 의도와 맞는지 — Plan 검토 시 확인.

> [!WARNING]
> - [ ] `CONVENTIONS.md` 를 사실상 전면 교체한다. 기존 규칙(4파일 · `references/` 폴더 · `kickoff/` 등)이 폐기될 수 있다. 기존 본문은 git 이력에 남는다.

## 핵심 전략

```mermaid
flowchart LR
    A[선택지 조사 · 비교<br/>design-unit-options.md] --> B{사용자 선택}
    B --> C[CONVENTIONS.md<br/>구조 절 재작성]
    C --> D[index.md 재구성<br/>+ README 표 정합]
    D --> E[Ship]
    C -. 자리만 .-> F[spec-01-02 검증 형식]
    C -. 자리만 .-> G[spec-01-03 에이전트 형식]
```

| 컴포넌트 | 전략 | 이유 |
|:---:|:---|:---|
| **결정 기록 위치** | `docs/research/design-unit-options.md` | 규약 결정은 설계(designs/)가 아니라 저장소 운영 결정. 기존 조사 문서 자리(`docs/research/`)를 그대로 쓴다. 새 규약에서 결정 문서 위치가 바뀌면 그때 옮긴다 |
| **결정 방식** | 비교 → 멈춤 → 사용자 선택 | 목표 해석이 두 번 어긋난 이력. 규약은 이후 모든 설계의 틀 |
| **재작성 범위** | 구조 절만, 검증 · 에이전트 절은 자리만 | spec 분할 경계를 지켜 한 PR 크기 유지 |
| **"테스트"** | 문서 대조 검증 (grep · 체크리스트) | 코드 없는 저장소. 실행 테스트 대신 성공 기준을 기계적으로 확인 |

## Proposed Changes

#### [NEW] `docs/research/design-unit-options.md`
설계 단위 선택지 비교 · 권장안 · 사용자 결정 기록.

#### [MODIFY] `CONVENTIONS.md`
선택된 설계 단위 기준으로 구조 절 재작성. 검증 · 에이전트용 절은 자리 표시. 유지 · 변경 · 폐기 대조표.

#### [MODIFY] `index.md`
새 디렉토리 · 단위 구조에 맞춘 카탈로그. "수확 후 작성" · "이전 후보(재선정 대기)" 등 폐기 전제 제거.

#### [MODIFY] `README.md` (필요 시)
`📁 구성` · `🧩 무엇을 담나` 표 중 새 구조와 모순되는 줄만.

#### [MODIFY] `backlog/phase-01.md`
결정 기록 표에 설계 단위 결정 추가. (Task 1 에서 phase · queue 초안도 함께 커밋)

## 검증 계획

```bash
# 폐기 전제가 index.md 에 남아 있지 않은가 (기대: 0건)
grep -nE "수확|harvest|재선정 대기" index.md

# 검증 · 에이전트용 절이 자리 표시로 남아 있는가 (기대: 각 1건 이상)
grep -n "spec-01-02" CONVENTIONS.md
grep -n "spec-01-03" CONVENTIONS.md

# index.md 가 가리키는 로컬 링크가 모두 존재하는가 (수동 확인 대상 목록 출력)
grep -oE "\]\(\./[^)]+\)" index.md README.md
```

수동 검증 시나리오:
1. 새 `CONVENTIONS.md` 의 각 템플릿을 열어 절마다 "무엇을 쓰는가" 설명이 있는지 확인 — 기대 결과: 빈 절 0개 (spec-01-02 · 01-03 자리 표시 제외).
2. `index.md` · `README.md` 의 디렉토리 · 파일 이름이 `CONVENTIONS.md` 의 디렉토리 절과 일치하는지 대조 — 기대 결과: 불일치 0건.
3. 비교 문서의 선택지마다 업계 레퍼런스 링크가 1개 이상 있는지 — 기대 결과: 모두 있음.

## 롤백 계획

- 문서만 변경. `git revert` 로 되돌린다. state 영향 없음, 외부 부수효과 없음.

## ADR 후보

- [x] ADR 가치 있는 결정 있음 → 후보: `design-unit` (type: decision) — 단, 이 저장소의 ADR 위치 · 형식 자체가 이 spec 에서 정해지므로, 결정은 우선 `docs/research/design-unit-options.md` + phase-01 결정 기록 + CHANGELOG `[DECISION]` 에 남기고 ADR 이관 여부는 Ship 시 판단한다.
- [ ] 없음

## ✅ Definition of Done

- [ ] 검증 계획의 grep 검증 · 수동 시나리오 모두 PASS
- [ ] 사용자가 설계 단위 선택지를 명시적으로 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-01-01-design-unit` 브랜치 push 완료
