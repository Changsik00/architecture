# docs(spec-04-02): 입력 검증 설계 — 세 겹으로 막고 타입으로 넘기기

## 📋 Summary

### 배경 및 목적

검사를 어디서 할지 정하지 않으면 같은 검사가 컨트롤러 · 서비스 · 엔티티에 흩어지고, 요청을 엔티티에 바로 묶으면 끼워 넣은 칸이 저장되고, 문서와 서버의 필수 칸이 어긋난다. 이 PR 은 기본값을 정한다: **경계는 모양, 도메인은 업무 불변식, DB 는 마지막. 검사한 값은 코어 타입으로, 계약을 먼저, 우리가 정한 요청의 모르는 칸은 거절**.

### 주요 변경 사항
- [x] `designs/runtime/input-validation/` — 규칙 11개(81줄), 결정, 시나리오 3개, 학습 문서
- [x] 킥오프 시트 3번에 입력 검증 쪽 기본값 — 3번 행이 두 설계로 채워졌다
- [x] 채운 예(회의실 예약)가 `input-validation` 을 채택한다 ("그때 묻는다" 삭제)
- [x] `error-handling` 학습 문서의 연결. 용어집에 5개 추가

### Phase 컨텍스트
- **Phase**: `phase-04` (횡단 정책 — 에러 처리 · 입력 검증)
- **본 SPEC 의 역할**: 두 spec 중 둘째. `error-handling` 의 입력 잘못 · 업무 규칙 거절을 어느 겹이 내는지 정한다

## 🎯 Key Review Points

1. **겹 표 · INPUT-002**: 계약에 적을 수 있는 것은 경계, 다른 값이나 지금 상태를 봐야 아는 것은 도메인. 경계 실패는 입력 잘못(400), 도메인 실패는 업무 규칙 거절(422).
2. **INPUT-003 · 004**: 경계는 코어 입력 타입(명령 · 값 객체)을 만들어 넘긴다. 값 객체의 형식은 계약 시험으로 계약과 맞춘다.
3. **INPUT-006 · 007**: 우리가 계약을 정한 요청은 모르는 칸 거절, 보낸 쪽이 정한 것(바깥 응답 · 메시지 · 웹훅)은 무시 — 웹훅은 검증 뒤 사용자 결정.
4. **INPUT-010**: 어긋난 바깥 응답은 고장, 단 결제 · 환불처럼 바깥에서 일이 일어났을 수 있으면 결과 모름(ERR-012) — 검증 뒤 사용자 결정.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/input-validation-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 7/7 |
| 지키기 — 심은 위반 10곳을 찾나 | 놓친 것 0, 판정 불가 0. 1행 다름 — 정답표가 놓친 위반 |
| 지시하기 — 학원 수강 신청 설계안 + 판정 | 시나리오 3개 통과. INPUT-006 · 010 아니오 → 가이드의 부딪힘을 사용자 결정으로 고침 |

시험에서 나온 문구를 고친 뒤 다시 시험하지는 않았다 — phase 통합 테스트(설계 사이의 논리)에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/runtime/input-validation/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/input-validation-options.md`: 선택지 비교 · 결정
- `docs/research/input-validation-verification.md`: 블라인드 검증
- `specs/spec-04-02-input-validation/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `index.md`, `glossary.md`
- `designs/runtime/error-handling/explainer.md`: 연결

🤖 Generated with [Claude Code](https://claude.com/claude-code)
