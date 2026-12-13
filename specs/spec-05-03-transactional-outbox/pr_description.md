# docs(spec-05-03): 이벤트와 중복 처리 설계 — 저장과 알림, 두 번 처리

## 📋 Summary

### 배경 및 목적

저장한 뒤 알리다 죽으면 알림이 사라지고, 다시 보내면 결제가 두 번 된다. 앞 설계들이 이 문제를 모두 여기로 넘겼다. 이 PR 은 기본값을 정한다: **잃으면 안 되는 알림은 업무 데이터와 같은 트랜잭션에 아웃박스로, 받는 쪽은 모두 멱등하게, 돈이 움직이는 요청은 멱등 키, 결과를 모르는 대기는 마무리 작업이**.

### 주요 변경 사항
- [x] `designs/runtime/transactional-outbox/` — 규칙 13개(76줄), 결정, 시나리오 3개, 학습 문서
- [x] `designs/runtime/idempotency/` — 규칙 12개(78줄), 결정, 시나리오 3개, 학습 문서
- [x] 킥오프 시트 10번이 채워졌다 (`❓` 7 → 6개). 시트 2절에 "나중 행도 설명에 답이 있으면 기본값을 채택"을 적었다
- [x] 채운 예(회의실 예약)가 두 설계를 채택한다
- [x] 앞 설계 학습 문서의 "예정" 링크를 실제 설계로 바꿨다. 용어집에 9개 추가

### Phase 컨텍스트
- **Phase**: `phase-05` (데이터 · 런타임)
- **본 SPEC 의 역할**: 세 spec 중 마지막. phase-03 에서 넘어온 문제(아웃박스의 주인 · 모듈 호출 실패 · 떼어 낸 서비스의 이벤트 형식)에 답한다

## 🎯 Key Review Points

1. **OUTBOX-006**: 모놀리스에서는 브로커 없이, 전달기가 같은 프로세스의 받는 쪽을 직접 부른다. 브로커는 서비스를 떼어 낼 때 더한다.
2. **OUTBOX-009**: 이벤트의 형식은 보내는 모듈, 나중에 할 일의 형식은 받는 모듈이 주인이다 — 검증에서 나온 순환을 사용자 결정으로 풀었다.
3. **IDEM-002 · 004**: 돈이 움직이는 요청만 멱등 키. 다시 온 키에는 "이미 있다" 오류가 아니라 처음과 같은 결과를 준다.
4. **IDEM-009 · 안내**: 시간 초과는 실패가 아니라 결과 모름 — 대기로 두고 마무리 작업이 결제사에 묻는다.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/transactional-outbox-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 7/7 |
| 지시하기 — 온라인 강의 판매 서비스의 설계안 | OUTBOX · IDEM 규칙과 시나리오 모두 통과. 앞 설계 MUST 2개(ARCHTEST-001 · PERSIST-007)를 쓴 에이전트가 빠뜨림 |
| 지키기 — 심은 위반 11곳을 찾나 | 놓친 것 0, 판정 불가 0. 4행이 정답표와 달랐다 — 2행은 정답표가 놓친 위반, 2행은 보정 |
| 여덟 설계가 부딪치는 규칙 | 조건부 1쌍(IDEM-012 ↔ MODMONO-004) → 사용자 결정으로 해소 |

시험에서 나온 문구를 고친 뒤 다시 시험하지는 않았다 — phase 통합 테스트에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/runtime/{transactional-outbox,idempotency}/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/transactional-outbox-options.md`: 선택지 비교 · 결정
- `docs/research/transactional-outbox-verification.md`: 블라인드 검증
- `specs/spec-05-03-transactional-outbox/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `README.md`, `index.md`, `glossary.md`
- `designs/{data,structure}/*/explainer.md`: 예정 링크를 실제 설계로
- `backlog/phase-05.md`: 결정 기록 · phase-FF 항목

## ✅ Definition of Done

- [x] 문서 대조 · 블라인드 검증 통과
- [x] 사용자가 기본값 선택
- [x] `walkthrough.md` · `pr_description.md` ship commit

## 🔗 관련 자료

- Phase: `backlog/phase-05.md`
- Walkthrough: `specs/spec-05-03-transactional-outbox/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)
