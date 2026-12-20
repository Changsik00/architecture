# spec-x-testing-method: 설계마다 시험하는 법

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-x-testing-method` |
| **Phase** | 없음 (spec-x) |
| **Branch** | `spec-x-testing-method` |
| **Base 브랜치** | `main` |
| **상태** | In Progress |
| **타입** | Docs |
| **작성일** | 2026-12-19 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

설계 10개 가운데 `input-validation` 만 `## 시험하는 법` 절이 있다. 사용자가 정한 방향: 예시를 다 만들 수는 없지만 **방법은 제시해야 한다** — 혼자 시험하는 법, 기대는 것이 바뀔 때 무엇이 깨지는지.

### 문제점

1. **나머지 9개 설계는 시험을 말하지 않는다.** 흩어진 한 줄(HEX-011 대체 구현, PERSIST "진짜 DB 로 시험", TENANT-005 · 006, ARCHTEST-009)만 있다. 에이전트가 시험을 쓸 때 어느 겹에서 무엇으로 시험할지 프로젝트마다 다시 정한다.
2. **의존이 바뀔 때 어디가 깨져야 맞는지 없다.** 바깥 응답이 바뀌었는데 코어 시험이 깨지면 경계를 어긴 신호인데, 그 신호를 읽는 법이 적혀 있지 않다.
3. **새 설계가 이 절을 빠뜨려도 막을 것이 없다.** 템플릿과 점검표에 없다.

### 해결 방안

9개 설계의 `SKILL.md` 에 `## 시험하는 법` 절을 더하고, `CONVENTIONS.md` 템플릿과 가이드 점검표에 넣는다. 맥락 없는 에이전트가 설계만 보고 변경 시나리오의 시험을 고르게 해서 확인한다.

## 요구사항

1. **절 하나에 담을 것** — 설계마다 그 설계에서만 생기는 시험만 쓴다.
   - **혼자 시험하는 법**: 겹(층 · 모듈 · 앱)마다 그 겹만 할 수 있는 것, 무엇으로 대신하는지(대체 구현 · 진짜 DB · 고정 데이터).
   - **의존이 바뀔 때**: 무엇이 바뀌면 어느 시험만 깨져야 맞는지, 다른 곳이 깨지면 어느 규칙을 어긴 신호인지.
   - 끝에 "테스트 모양 전체는 테스트 설계가 정한다"와 같은 뜻 한 줄. 비율 · 도구 · 시험 코드는 쓰지 않는다.
2. **설계끼리 같은 말을 다르게 하지 않는다** — 이미 다른 설계가 정한 것(대체 구현 = HEX-011, 동시성 = 진짜 DB)은 ID 로 가리킨다.
3. **자리** — `## 규칙`(과 그 뒤 고유 절, 예: `검사가 실패하면`) 다음, `## 하지 말 것` 앞. `input-validation` 과 같다.
4. **분량** — 절마다 15줄 안팎, `SKILL.md` 150줄 이하 유지. 규칙(ID)은 더하지 않는다 — 안내다.
5. **규약** — `CONVENTIONS.md` SKILL 템플릿에 `## 시험하는 법` 줄, 가이드 점검표에 항목 하나.

## Out of Scope

- `explainer.md` 에 시험 단락 더하기 (사용자 선택에 따름 — 🛑 참고)
- 테스트 설계(`testing` 영역) 자체 — 비율 · 도구 · 대체 구현 관리
- 규칙 뜻 바꾸기 — 검증에서 필요해지면 멈추고 묻는다

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [x] **explainer 범위**: **SKILL 만** (사용자 선택). 이번엔 `SKILL.md` 에만 — 분량이 작고 검증 대상이 하나다

## Proposed Changes

#### [MODIFY] 9개 `designs/*/*/SKILL.md`
`hexagonal-architecture` · `modular-monolith` · `architecture-tests` · `monorepo` · `data-persistence` · `multi-tenancy` · `transactional-outbox` · `idempotency` · `error-handling` 에 `## 시험하는 법`.

#### [MODIFY] `CONVENTIONS.md`
SKILL 템플릿 · 가이드 점검표(10 → 11항목).

#### [MODIFY] `CHANGELOG.md` · `backlog/queue.md` · `backlog/phase-04.md`
기록. phase-04 마감 표시(`sdd phase done` 결과)를 첫 커밋에 함께 넣는다.

#### [NEW] `docs/research/testing-method-verification.md`
정답지(먼저 커밋, 고치지 않음) · 결과 · 보정.

## 검증 계획

블라인드 — 정답지를 먼저 커밋한다.

1. **따르기**: 맥락 없는 에이전트 C 가 10개 `SKILL.md` 만 보고, 설계를 넘나드는 변경 시나리오 3개마다 "무엇을 어느 겹에서 무엇으로 시험하나 · 이미 있는 시험 중 무엇이 깨져야 맞나"를 쓴다.
   - S1 한도 규칙 더하기(동시 요청 · 고객사), S2 결제사 응답 형식 변경, S3 알림 모듈을 서비스로 떼어 내기
2. **판정**: 에이전트 J 가 정답지와 대조 — 정답지 항목을 놓친 것 0 이 목표. 놓친 것은 원인이 설계 문장이면 고친다.
3. **부딪힘**: 맥락 없는 에이전트 1개가 10개 `시험하는 법` 과 모든 규칙에서 서로 어긋나는 것을 찾는다 → 0쌍.
4. **점검표**: 9개 설계 모두 11항목 예 · 150줄 이하.

## 롤백 계획

- `git revert`. 문서만 바뀐다.

## ADR 후보

- [x] 없음 — 규칙이 아니라 안내를 더한다

## ✅ Definition of Done

- [x] 검증 1~4 통과
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-x-testing-method` 브랜치 push · PR (base `main`)
