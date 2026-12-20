# docs(spec-06-01): 인증 설계 — 로그인은 맡기고, 세션은 서버에, 확인은 한 곳에서

## 📋 Summary

### 배경 및 목적

로그인을 직접 만들면 비밀번호 · 재설정 · 다중 요소를 모두 지켜야 하고, 토큰을 브라우저에 두면 끊을 수 없고 스크립트에 털리고, 엔드포인트마다 확인하면 하나를 빠뜨린다. 이 PR 은 기본값을 정한다: **사람의 로그인은 바깥 로그인 서비스(OIDC), 로그인한 뒤는 우리 서버 세션(`HttpOnly` 쿠키), 확인은 들어오는 쪽 한 곳에서 기본 거절, 코어는 주체를 받고, 기계는 보낸 쪽마다 정한 방법으로**.

### 주요 변경 사항
- [x] `designs/security/authentication/` — 규칙 15개(97줄), 결정, 시나리오 3개, 학습 문서
- [x] 킥오프 시트 1번에 인증 쪽 기본값 — 인가 · 비밀 관리는 아직 ❓
- [x] 채운 예(회의실 예약)가 `authentication` 을 채택한다
- [x] 앞 설계 4곳의 연결(`error-handling` · `input-validation` · `transactional-outbox`). 용어집에 5개 추가

### Phase 컨텍스트
- **Phase**: `phase-06` (보안 — 인증 · 인가 · 비밀 관리)
- **본 SPEC 의 역할**: 세 spec 중 첫째. 인가가 받을 "주체"와, 비밀 관리가 다룰 서명 키 · 클라이언트 비밀을 정한다

## 🎯 Key Review Points

1. **AUTHN-003 · 004**: 클라이언트는 뜻 없는 세션 ID 만 갖는다. 로그인 서비스 토큰은 서버가 쥔다(BFF). `SameSite` 만으로는 출처 확인이 아니다.
2. **AUTHN-007**: 한 사람의 세션을 모두 끊는 길과 신호. 탈취 · 정지 · 퇴사면 로그인 서비스 세션도 끝낸다 — 검증 뒤 사용자 결정.
3. **AUTHN-009 · 010**: 한 곳에서 기본 거절, 열 것은 목록으로. 코어는 주체를 받고 본문 · 주소의 사용자 ID 로 사람을 정하지 않는다.
4. **AUTHN-011**: 받은 그대로의 바이트 · 시각 · 같은 시간 비교 · 두 키. 로그인 서비스 알림도 웹훅이다 — 검증 뒤 사용자 결정.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/authentication-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 7/7 |
| 지키기 — 심은 위반 12곳을 찾나 | 놓친 것 0, 판정 불가 0. 1행 다름 — 정답표가 너그러웠던 곳 |
| 지시하기 — 반려동물 미용실 설계안 + 판정 | 시나리오 3개 통과. AUTHN-011 아니오 → 가이드의 빈칸을 사용자 결정으로 고침 |

시험에서 나온 문구를 고친 뒤 다시 시험하지는 않았다 — phase 통합 테스트(설계 사이의 논리)에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/security/authentication/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/authentication-options.md`: 선택지 비교 · 결정
- `docs/research/authentication-verification.md`: 블라인드 검증
- `specs/spec-06-01-authentication/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `index.md`, `glossary.md`, `backlog/phase-06.md`
- `designs/runtime/{error-handling,input-validation,transactional-outbox}/…`: 연결

🤖 Generated with [Claude Code](https://claude.com/claude-code)
