# spec-04-02: 들어오는 것을 어디서 막나 (input-validation)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-04-02` |
| **Phase** | `phase-04` |
| **Branch** | `spec-04-02-input-validation` |
| **Base 브랜치** | `phase-04-cross-cutting` |
| **상태** | Planning |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-19 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

킥오프 시트 3번(에러 처리 · 입력 검증)은 에러 쪽만 기본값이 있다. 입력 검증은 앞 설계들에 조각으로만 있다.

- `hexagonal-architecture`: HTTP 스키마는 주도 어댑터에, 엔티티와 따로 (HEX-010). 무엇을 어디서 막는지는 없다.
- `data-persistence`: 업무 규칙은 DB 제약으로 마지막에 막는다 (PERSIST-007).
- `monorepo`: API 계약의 정본은 한 곳 (MONOREPO-008). 계약을 먼저 쓰나 코드에서 만드나는 없다.
- `error-handling`: 입력 잘못은 칸마다 위치와 사유를 목록으로 한 번에 (ERR-005). 어디서 막는지는 여기로 넘겼다.
- `transactional-outbox` · `error-handling`: 잘못된 메시지는 다시 시도하지 않는다 (ERR-013). 메시지를 어디서 검사하는지는 없다.
- 이전 프로젝트: 입력 검증을 응답 형식 · 에러 코드와 함께 뒤늦게 고쳤다(`past-projects.md` 053~058).

### 문제점

1. **같은 검사가 여러 곳에 흩어진다.** 컨트롤러 · 서비스 · 엔티티가 같은 "이메일 형식"을 따로 검사하고, 하나만 고쳐 어긋난다.
2. **검사하지 않은 값이 안쪽까지 들어간다.** 길이 제한 없는 문자열이 DB 까지 가거나, 음수 수량이 계산에 쓰인다.
3. **형식 검사와 업무 규칙이 섞인다.** "날짜 형식"과 "지난 날짜는 예약 불가"가 같은 곳에서 같은 에러로 나간다.
4. **계약과 코드가 어긋난다.** 문서의 필수 칸과 실제 검사가 다르다.

### 해결 방안

원전을 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 결과를 `designs/runtime/input-validation/` 에 쓰고 맥락 없는 에이전트로 검증한 뒤 시트 3번에 입력 검증 쪽을 더한다.

## 요구사항

1. **선택지 비교 문서** `docs/research/input-validation-options.md` — 원전을 직접 읽고 쓴다.
   - 정해야 할 것: ① 어디서 무엇을 막나(경계의 모양 · 형식 / 도메인의 불변식 / DB 의 마지막 제약) ② 검사한 값을 어떻게 넘기나(검사만 / 타입으로 바꿔 넘기기 — parse, don't validate) ③ API 계약을 먼저 쓰나 코드에서 만드나 ④ 모르는 칸 · 크기 · 개수 제한 ⑤ 메시지 · 웹훅 · 바깥 시스템의 응답도 검사하나 ⑥ DB 를 봐야 아는 검사(있나 · 겹치나)는 어디서
2. **🛑 사용자 결정** — 권장안을 보이고 사용자가 고른다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. `target: backend`, 규칙 15개 이하, `SKILL.md` 150줄 이하.
   - 검증 라이브러리 · 프레임워크 이름 없이 쓴다. 달라지는 곳만 콜아웃.
   - 앞 설계가 정한 것(HEX-010 · PERSIST-007 · MONOREPO-008 · ERR-005)은 다시 적지 않고 ID 로 가리킨다.
4. **시트 3번**에 입력 검증 쪽 기본값을 더하고, 채운 예를 맞춘다.
5. **블라인드 검증** — 정답표를 먼저 커밋한다.
   - **고르기**: "같은 검사가 세 군데 있어" · "음수 수량이 DB 에 들어갔어"에 이 설계를 꺼내고, 에러 응답 모양 · 중복 결제 지시에는 꺼내지 않는지.
   - **지시하기**: 앞 설계들과 함께 쓴 설계안이 이 설계의 `MUST` 를 모두 지킨다.
   - **지키기**: 어긴 설계안에서 놓친 위반 0, 판정 불가 0.
6. **연결** — `index.md`, `glossary.md`, `backlog/phase-04.md`, 앞 설계의 가리킴.

## Out of Scope

- 검증 라이브러리 고르기 · 스키마 코드
- 인증 · 권한 확인 → Phase 6
- 화면 쪽 입력 검사 → 프론트 설계
- 에러 응답의 모양 → `error-handling` (이미 정함)

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

## Proposed Changes

#### [NEW] `docs/research/input-validation-options.md` · `input-validation-verification.md`
선택지 비교와 결정 / 블라인드 검증 기록.

#### [NEW] `designs/runtime/input-validation/`
`SKILL.md` · `references/{decision,scenarios}.md` · `explainer.md`

#### [MODIFY] `kickoff/{sheet,example}.md` · `index.md` · `glossary.md` · 앞 설계의 연결

## 검증 계획

```text
SKILL.md ≤150줄 · 규칙 ≤15개 · MUST 계열마다 문서:/구조: 확인 방법
decision.md status = accepted · 시트 3번에 두 설계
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
- [ ] `spec-04-02-input-validation` 브랜치 push 완료
