# docs(spec-04-01): 에러 처리 설계 — 실패를 나누고 한 모양으로 알리기

## 📋 Summary

### 배경 및 목적

에러 응답의 모양과 바꾸는 곳을 정하지 않고 API 를 만들면, 엔드포인트마다 모양이 다르고 SQL 이 새고 업무 실패와 고장이 섞인다. 이전 프로젝트에서는 이것을 여섯 spec 에 걸쳐 고쳤다. 이 PR 은 기본값을 정한다: **실패는 클라이언트가 할 일로 나누고, 코어는 업무 실패에만 이름을 붙이고, 한 곳에서 RFC 9457 한 모양으로, 없어도 되는 의존은 끊고 계속한다**.

### 주요 변경 사항
- [x] `designs/runtime/error-handling/` — 규칙 13개(94줄), 결정, 시나리오 3개, 학습 문서
- [x] 킥오프 시트 3번에 에러 쪽 기본값 (`❓` 6 → 5개). 입력 검증은 spec-04-02 가 같은 행에 더한다
- [x] 채운 예(회의실 예약)가 `error-handling` 을 채택한다
- [x] `idempotency` 가 "API 에러 설계가 정한다"고 미뤄 둔 곳을 이 설계로 이었다. 용어집에 7개 추가

### Phase 컨텍스트
- **Phase**: `phase-04` (횡단 정책 — 에러 처리 · 입력 검증)
- **본 SPEC 의 역할**: 두 spec 중 첫째. 입력 검증(spec-04-02)이 이 설계의 응답 모양을 쓴다

## 🎯 Key Review Points

1. **ERR-001 종류 표**: 입력 잘못 · 없음 · 업무 규칙 거절 · 지금 상태와 부딪힘 · 결과 모름 · 바깥이 멈춤 · 고장. 상태 코드 대응은 콜아웃(규칙 아님).
2. **ERR-002 · 003**: 코어는 응답 상태를 모르고, 바꾸는 곳은 전역 처리기 하나. 멱등 키로 다시 줄 것은 응답이 아니라 결과로 저장한다(검증에서 나온 빈틈).
3. **ERR-010**: 바깥 의존마다 꼭 필요 / 없어도 됨. 없어도 되는 것은 짧은 시간 제한 뒤 빼고 응답하거나 나중에.
4. **ERR-012 · 013**: 시간 초과는 실패가 아니라 "받았고 확인 중". 다시 해도 같은 실패는 다시 시도하지 않는다.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/error-handling-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 7/7 |
| 지시하기 — 헬스장 수업 예약 설계안 + 판정 | ERR 11개 · 시나리오 3개 통과. ERR-002 · 003 아니오 → 멱등과 함께 읽을 때의 빈틈을 안내로 보정 |
| 지키기 — 심은 위반을 찾나 | 놓친 것 0, 판정 불가 0. 시나리오 2행 다름(정답표 오류 1 · 갈릴 곳 1) |

시험에서 나온 문구를 고친 뒤 다시 시험하지는 않았다 — phase 통합 테스트(설계 사이의 논리)에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/runtime/error-handling/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/error-handling-options.md`: 선택지 비교 · 결정
- `docs/research/error-handling-verification.md`: 블라인드 검증
- `specs/spec-04-01-error-handling/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `index.md`, `glossary.md`
- `designs/runtime/idempotency/{SKILL,explainer}.md`, `references/decision.md`: 응답 모양을 이 설계로

🤖 Generated with [Claude Code](https://claude.com/claude-code)
