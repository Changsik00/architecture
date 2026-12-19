# spec-04-01: 실패를 어떻게 나누고 알리나 (error-handling)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-04-01` |
| **Phase** | `phase-04` |
| **Branch** | `spec-04-01-error-handling` |
| **Base 브랜치** | `phase-04-cross-cutting` |
| **상태** | Planning |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-19 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

킥오프 시트 3번(에러 처리 · 입력 검증)은 기본값이 없다. 앞 설계들이 "에러로 답한다"고만 하고 모양은 여기로 넘겼다.

- `hexagonal-architecture`: 주도 어댑터가 바깥 형식으로 바꾼다(HEX-010). 에러를 어디서 무엇으로 바꾸는지는 없다.
- `multi-tenancy`: 남의 데이터는 없는 것과 같은 답(TENANT-012).
- `idempotency`: 시간 초과는 실패가 아니라 결과 모름, 같은 키에 다른 내용은 거절, 처리 중이면 처리 중이라고 답(IDEM-004).
- `transactional-outbox`: 끝내 실패한 메시지는 실패함과 알림(OUTBOX-011).
- 이전 프로젝트: 응답 형식 · 전역 예외 · 에러 코드를 여섯 spec 에 걸쳐 고쳤다(`past-projects.md` 053~058).

### 문제점

1. **에러 응답이 곳마다 다르다.** 엔드포인트마다 모양이 달라 클라이언트가 경우마다 따로 처리한다.
2. **안쪽 사정이 새어 나간다.** 스택 · SQL · 바깥 업체의 메시지가 응답에 그대로 나간다.
3. **업무 실패와 고장이 섞인다.** "잔액 부족"과 "DB 끊김"이 같은 길로 가서, 다시 시도할지 · 알릴지 · 사용자에게 무엇을 보일지 가릴 수 없다.
4. **바깥 시스템이 멈추면 무엇이 계속 돼야 하는지** 정해 두지 않아, 멈출 때마다 전체가 실패한다.

### 해결 방안

원전을 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 결과를 `designs/runtime/error-handling/` 에 쓰고 맥락 없는 에이전트로 검증한 뒤 시트 3번의 에러 쪽을 채운다. 입력 검증은 spec-04-02 에서 이 설계의 응답 모양을 쓴다.

## 요구사항

1. **선택지 비교 문서** `docs/research/error-handling-options.md` — 원전을 직접 읽고 쓴다.
   - 정해야 할 것: ① 에러의 종류를 어디서 나누나(업무 실패 / 입력 잘못 / 고장 / 결과 모름) ② 코어가 실패를 알리는 법(예외 / 결과 값) ③ 응답 모양(RFC 9457 Problem Details / 자체 형식) ④ 에러 코드를 누가 정하고 어떻게 늘리나 ⑤ 무엇을 숨기고 무엇을 남기나(로그 · 추적 ID) ⑥ 바깥 시스템이 멈출 때 계속 돼야 하는 것과 끊는 법 ⑦ 메시지 · 백그라운드 작업의 실패를 어디로 보내나
2. **🛑 사용자 결정** — 권장안을 보이고 사용자가 고른다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. `target: backend`, 규칙 15개 이하, `SKILL.md` 150줄 이하.
   - 프레임워크 이름 없이 쓴다. 달라지는 곳만 콜아웃.
   - 앞 설계가 정한 것은 다시 적지 않고 규칙 ID 로 가리킨다.
   - 접두사는 `APIERR` 를 쓰지 않는다.
4. **시트 3번**에 에러 쪽 기본값을 채운다 (`❓` 6개 → 5개). 입력 검증 쪽은 spec-04-02 가 같은 행에 더한다.
5. **블라인드 검증** — 정답표를 먼저 커밋한다.
   - **고르기**: "에러 응답이 엔드포인트마다 달라" · "결제사가 죽으니 전체가 500"에 이 설계를 꺼내고, 중복 결제 · 고객사 격리 지시에는 꺼내지 않는지(그때는 `idempotency` · `multi-tenancy`).
   - **지시하기**: 앞 설계들과 함께 쓴 설계안이 이 설계의 `MUST` 를 모두 지킨다.
   - **지키기**: 어긴 설계안에서 놓친 위반 0, 판정 불가 0.
6. **연결** — `index.md`, `glossary.md`, `backlog/phase-04.md`, 앞 설계의 "Phase 4" 가리킴.

## Out of Scope

- 에러 코드 목록 자체 · 프레임워크별 예외 처리 코드
- 입력 검증의 위치와 방법 → spec-04-02
- 로그 · 트레이스 · 지표 도구 → Phase 7
- 인증 실패 · 권한 없음의 판단 → Phase 6 (응답 모양만 여기서)

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

## Proposed Changes

#### [NEW] `docs/research/error-handling-options.md` · `error-handling-verification.md`
선택지 비교와 결정 / 블라인드 검증 기록.

#### [NEW] `designs/runtime/error-handling/`
`SKILL.md` · `references/{decision,scenarios}.md` · `explainer.md`

#### [MODIFY] `kickoff/{sheet,example}.md` · `index.md` · `glossary.md` · `README.md` · 앞 설계의 연결

## 검증 계획

```text
SKILL.md ≤150줄 · 규칙 ≤15개 · MUST 계열마다 문서:/구조: 확인 방법
decision.md status = accepted
정답표 커밋이 에이전트 실행보다 먼저
```

에이전트 4개: 고르기 · 지시하기 · 지키기 · 지시하기 결과의 판정.

## 롤백 계획

- `git revert`. 문서만 바뀐다.

## ADR 후보

- [x] 없음 — 설계의 결정은 `decision.md` 에 남긴다

## ✅ Definition of Done

- [ ] 문서 대조 · 블라인드 검증 통과
- [ ] 사용자가 기본값 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-04-01-error-handling` 브랜치 push 완료
