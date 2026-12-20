# spec-06-01: 누가 왔나 (authentication)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-06-01` |
| **Phase** | `phase-06` |
| **Branch** | `spec-06-01-authentication` |
| **Base 브랜치** | `phase-06-security` |
| **상태** | In Progress |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-20 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

킥오프 시트 1번(인증 · 인가 · 비밀 관리)이 `❓` 다. 앞 설계들은 인증을 전제로만 쓴다.

- `multi-tenancy`: 고객사는 "서버가 확인한 로그인 정보"에서 정한다 (TENANT-002). 웹훅은 "서명을 확인한 뒤". 확인을 어떻게 하는지는 없다.
- `hexagonal-architecture`: 주도 어댑터가 요청을 받는다. 로그인 확인이 어댑터의 일인지 코어의 일인지는 없다.
- `input-validation`: "누구"는 인증에서 온다 — 요청 본문의 사용자 ID 를 믿지 않는다.
- `error-handling`: 인증 실패 · 요청 수 제한(너무 많음)은 종류로 두되 판단은 인증 설계가 한다.
- `data-persistence`: 재설정 링크처럼 아는 것만으로 권한이 되는 값은 식별자와 따로, 추측할 수 없게 (PERSIST-004).

### 문제점

1. **로그인 방식과 로그인 상태를 프로젝트마다 다시 고른다.** 직접 비밀번호를 저장할지 바깥 서비스에 맡길지, 서버 세션인지 토큰인지가 기능을 만들며 정해지고 나중에 바꾸기 비싸다.
2. **로그인 상태를 끊을 수 없다.** 오래 사는 토큰을 쓰면 로그아웃 · 비밀번호 변경 · 탈취 뒤에도 계속 쓰인다.
3. **기계가 보낸 요청을 믿는 기준이 없다.** 웹훅 서명 · 서비스끼리의 호출을 무엇으로 확인하는지 없다.
4. **확인이 흩어진다.** 엔드포인트마다 로그인 확인을 따로 하고, 하나를 빠뜨리면 열린다.

### 해결 방안

원전을 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 결과를 `designs/security/authentication/` 에 쓰고 맥락 없는 에이전트로 검증한 뒤 시트 1번에 인증 쪽을 더한다.

## 요구사항

1. **선택지 비교 문서** `docs/research/authentication-options.md` — 원전(OWASP ASVS · Authentication / Session Management Cheat Sheet, NIST SP 800-63B, OAuth 2.0 Security BCP · OIDC 등)을 직접 읽고 쓴다.
   - 정해야 할 것: ① 사람은 무엇으로 로그인하나(직접 비밀번호 / 바깥 로그인 서비스 / 비밀번호 없이) ② 로그인 상태를 무엇으로 들고 다니나(서버 세션 / 서명한 토큰 / 섞어서) ③ 브라우저 · 앱에서 어디에 두나 ④ 끊기(로그아웃 · 만료 · 비밀번호 변경 · 재설정) ⑤ 기계는 어떻게 증명하나(웹훅 서명 · 서비스끼리 · 바깥 고객의 API 키) ⑥ 시도 제한과 추가 확인(다중 요소) ⑦ 확인하는 자리(주도 어댑터 한 곳 / 코어는 확인된 "누구"를 받음)
2. **🛑 사용자 결정** — 권장안을 보이고 사용자가 고른다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. `target: common`, 규칙 15개 이하, `SKILL.md` 150줄 이하, `## 시험하는 법` 포함.
   - 제품 · 프레임워크 이름 없이 쓴다. 달라지는 곳만 콜아웃. 암호 알고리즘 · 설정값은 원전을 가리킨다.
   - 앞 설계가 정한 것(TENANT-002 · PERSIST-004 · ERR 종류)은 ID 로 가리킨다.
4. **시트 1번**에 인증 쪽 기본값을 더하고, 채운 예를 맞춘다. 인가 · 비밀 관리는 뒤 spec 이 채운다.
5. **블라인드 검증** — 정답표를 먼저 커밋한다.
   - **고르기**: 로그인 · 세션 · 웹훅 서명 지시에 이 설계를 꺼내고, "이 사람이 이 예약을 취소해도 되나"(인가) · 비밀 값 지시에는 꺼내지 않는지.
   - **지시하기**: 앞 설계들과 함께 쓴 설계안이 이 설계의 `MUST` 를 모두 지킨다.
   - **지키기**: 어긴 설계안에서 놓친 위반 0, 판정 불가 0.
6. **연결** — `index.md`, `glossary.md`, `backlog/phase-06.md`, 앞 설계의 가리킴.

## Out of Scope

- 누가 무엇을 해도 되나(인가) → spec-06-02
- 비밀 값을 두는 곳 · 바꾸기 → spec-06-03
- 로그인 서비스 · 라이브러리 고르기, 암호 알고리즘 · 설정값
- 화면 쪽 로그인 흐름 → 프론트 설계 (여기서는 브라우저에 무엇을 어디 두는지까지)

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

## Proposed Changes

#### [NEW] `docs/research/authentication-options.md` · `authentication-verification.md`
선택지 비교와 결정 / 블라인드 검증 기록.

#### [NEW] `designs/security/authentication/`
`SKILL.md` · `references/{decision,scenarios}.md` · `explainer.md`

#### [MODIFY] `kickoff/{sheet,example}.md` · `index.md` · `glossary.md` · 앞 설계의 연결

## 검증 계획

```text
SKILL.md ≤150줄 · 규칙 ≤15개 · MUST 계열마다 문서:/구조: 확인 방법 · 시험하는 법 있음
decision.md status = accepted · 시트 1번에 인증 쪽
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
- [ ] `spec-06-01-authentication` 브랜치 push 완료
