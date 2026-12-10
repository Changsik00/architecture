# spec-01-03: 에이전트용 형식 — SKILL.md 내용 규칙 · AGENTS.md 관계

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-01-03` |
| **Phase** | `phase-01` |
| **Branch** | `spec-01-03-agent-facing-format` |
| **Base 브랜치** | `phase-01-conventions-reset` |
| **상태** | Planning |
| **타입** | Research + Refactor (문서) |
| **작성일** | 2026-12-10 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

README 목표 2는 "**알고 지시한다 — 일괄 적용**": 정해 둔 설계를 에이전트에게 문서 그대로 주고, 어느 에이전트 · 어느 프로젝트든 같은 설계가 적용되게 한다. spec-01-01 · 01-02 를 거쳐 다음이 정해졌다.

- 설계 하나 = 폴더(Agent Skill 규격) — `SKILL.md` · `references/decision.md` · `explainer.md` (+ 선택 `references/scenarios.md`)
- `SKILL.md` 골격(언제 적용하나 · 규칙 · 하지 말 것 · 참고)과 규칙 표 4열(ID · 강도 · 규칙 · 확인 방법)
- 설계안 대조 후 **규칙 ID 로 수정 지시**를 돌려주는 흐름

`CONVENTIONS.md` 의 `🤖 에이전트용 형식` 절과 `SKILL.md` 템플릿 머리 메모는 "spec-01-03 에서 정의" 자리 표시다.

### 문제점

1. **`SKILL.md` 에 무엇을 얼마나 담는지 정해지지 않았다** — 2026-12-09 결정("모델이 모르는 것만 짧게, 150줄 이하")은 기존 규약에 있었지만 재정의 때 근거와 함께 다시 확인되지 않았다. 너무 짧으면 지시가 흔들리고, 길면 컨텍스트를 낭비하고 학습 문서와 겹친다.
2. **프로젝트에서 "이 설계를 쓴다"를 어디에 선언하는지 없다** — 설계 스킬 폴더만 있으면 에이전트가 언제 그것을 꺼내야 하는지, 프로젝트가 어떤 설계를 채택했고 무엇을 벗어났는지 알 수 없다. 이것이 정해지지 않으면 Phase 2 형식 시범에서 "`hexagonal-architecture` 대로 해줘" 장면을 확인할 수 없다.
3. **이전 프로젝트의 실패 사례** — Thingking ↔ rag-ingestion 은 클린 아키텍처 규칙 · 프롬프트 표준을 프로젝트 constitution 마다 **복사**했고, 두 프로젝트 사이에서 이미 달라졌다(past-projects.md §2). "정본은 한 곳, 프로젝트는 가리킨다"가 구조로 보장돼야 한다.

### 해결 방안

`SKILL.md` 내용 규칙과 `AGENTS.md` 관계의 선택지를 업계 레퍼런스와 비교한 결정 문서를 쓰고, 사용자가 고른 방식으로 `CONVENTIONS.md` `🤖 에이전트용 형식` 절을 채운다. **프로젝트 `AGENTS.md` 에 들어갈 모양의 예시 1개**를 함께 넣는다.

## 요구사항

1. **선택지 비교 문서** `docs/research/agent-facing-format-options.md` 를 작성한다.
   - **(가) `SKILL.md` 내용 규칙**: 담을 것 · 담지 않을 것 · 분량 기준 · `description` 작성 기준(에이전트가 언제 꺼낼지 결정하는 문장). 비교 근거: Agent Skills 규격(점진적 공개, 분량 권고), 모델 제공사 스킬 작성 가이드, 2026-12-09 결정.
   - **(나) `AGENTS.md` 관계** — 후보 (조사 중 더 나은 안이 나오면 추가):
     - 선언 목록형: 프로젝트 `AGENTS.md` 에 채택 설계 목록 + 벗어난 것만 적고 스킬 폴더를 가리킨다 (Golden Path · Spec Kit constitution 식)
     - 규칙 인라인형: 채택 설계의 규칙을 `AGENTS.md` 에 직접 펼친다 (ruler · rulesync 생성물 식)
     - 스킬 단독형: `AGENTS.md` 에는 언급하지 않고 스킬의 `description` 자동 발견에 맡긴다
   - 비교 축: 에이전트 중립(도구가 바뀌어도 동작), 드리프트(정본 한 곳), 벗어남 기록 가능, 컨텍스트 비용, Phase 2 지시 장면 재현 가능.
   - 선택지마다 업계 레퍼런스 링크 1개 이상. 이전 프로젝트는 "참고"로만.
   - 권장안 1개와 이유.
2. **사용자 결정 게이트**: 비교 문서 작성 후 실행을 멈추고 사용자가 고른다. 결정은 phase-01 결정 기록에 남긴다.
3. **`CONVENTIONS.md` 작성**:
   - `🤖 에이전트용 형식` 절: `SKILL.md` 내용 규칙(담을 것 · 뺄 것 · 분량 · `description` 기준) + `AGENTS.md` 관계 + **프로젝트 `AGENTS.md` 예시 1개**
   - `SKILL.md` 템플릿 머리의 "spec-01-03 에서 정의" 메모를 실제 규칙 링크로 교체
   - 대조표의 `에이전트용 형식 | 보류` 행을 결정 결과로 갱신
4. `index.md` 조사 기록 표에 비교 문서를 등재한다.

## Out of Scope

- 설치 · 복사 · 링크 방식(`npx skills add`, 정본 → 도구별 파일 생성 등) → **Phase 10** (2026-12-10 사용자 승인으로 이관)
- 실제 설계 스킬 작성 → Phase 2 (형식 시범)
- 이 저장소 자체의 `AGENTS.md` (저장소 작업 규칙은 harness-kit `CLAUDE.md` 가 담당)
- CHANGELOG 기록 → phase 마지막 phase-FF

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **(가) · (나) 선택** — Task 2 완료 후 실행을 멈추고 `docs/research/agent-facing-format-options.md` 의 선택지 중에서 사용자가 고른다. Task 3 내용이 이 선택으로 정해진다.
> - [ ] 범위 조정(설치 방식 → Phase 10)이 의도와 맞는지 — Plan 검토 시 확인.

> [!WARNING]
> - [ ] (나) 결정에 따라 Phase 2 킥오프 시트의 산출물(프로젝트에 무엇을 남기나)이 정해진다 — 킥오프 시트 설계의 전제가 된다.

## 핵심 전략

```mermaid
flowchart LR
    A[가: SKILL.md 내용 규칙<br/>나: AGENTS.md 관계] --> B[비교 문서<br/>agent-facing-format-options.md]
    B --> C{사용자 선택}
    C --> D[CONVENTIONS 🤖 절<br/>+ AGENTS.md 예시]
    D --> E[Ship → phase-01 마무리]
```

| 컴포넌트 | 전략 | 이유 |
|:---:|:---|:---|
| **결정 기록 위치** | `docs/research/agent-facing-format-options.md` | spec-01-01 · 01-02 와 같은 자리 · 형식 |
| **결정 방식** | 비교 → 멈춤 → 사용자 선택 | 앞 두 spec 과 동일 |
| **예시** | 프로젝트 `AGENTS.md` 발췌 1개 | Phase 2 지시 장면을 미리 보이고, phase 시나리오 1(새 규약만 보고 골격 생성)의 입력이 됨 |
| **"테스트"** | 문서 대조 검증 (grep · 예시 대조) | 코드 없는 저장소 |

## Proposed Changes

#### [NEW] `docs/research/agent-facing-format-options.md`
(가) `SKILL.md` 내용 규칙 · (나) `AGENTS.md` 관계 선택지 비교 · 권장안 · 사용자 결정.

#### [MODIFY] `CONVENTIONS.md`
`🤖 에이전트용 형식` 절 작성, `SKILL.md` 템플릿 메모 교체, 대조표 갱신.

#### [MODIFY] `index.md`
조사 기록 표에 비교 문서 한 줄 추가.

#### [MODIFY] `backlog/phase-01.md` · `backlog/queue.md`
spec-01-03 범위 조정 기록(Task 1), 결정 기록 추가(Task 3). Phase 10 에 설치 방식 이관 표시.

## 검증 계획

```bash
# 자리 표시가 모두 사라졌는가 (기대: 0건)
grep -n "spec-01-03 에서 정의" CONVENTIONS.md

# 대조표에 보류 행이 남지 않았는가 (기대: 0건)
grep -n "| 보류 |" CONVENTIONS.md

# 조사 기록 등재 (기대: 1건)
grep -n "agent-facing-format-options" index.md
```

수동 검증 시나리오:
1. CONVENTIONS 의 `AGENTS.md` 예시가 결정된 관계 방식과 일치하는지 대조 — 기대 결과: 불일치 0건.
2. `SKILL.md` 내용 규칙이 spec-01-01 골격 · spec-01-02 규칙 표와 모순되지 않는지 — 기대 결과: 모순 0건.
3. 비교 문서 선택지마다 업계 레퍼런스 링크 확인 — 기대 결과: 모두 1개 이상.

## 롤백 계획

- 문서만 변경. `git revert` 로 되돌린다. state 영향 없음, 외부 부수효과 없음.

## ADR 후보

- [x] ADR 가치 있는 결정 있음 → 후보: `agent-facing-format` (type: convention) — 이 spec 으로 phase-01 의 세 결정(설계 단위 · 검증 · 에이전트 형식)이 모두 나온다. ADR 로 옮길지는 phase 마무리 시 일괄 판단.
- [ ] 없음

## ✅ Definition of Done

- [ ] 검증 계획의 grep 검증 · 수동 시나리오 모두 PASS
- [ ] 사용자가 (가) · (나) 를 명시적으로 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-01-03-agent-facing-format` 브랜치 push 완료
