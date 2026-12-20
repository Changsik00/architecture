---
type: decision
design: authentication
status: accepted
decided: 2026-12-20
superseded_by: 없음
tags: [architecture, decision, security]
---

# Authentication — 우리 기본값

## 배경

로그인 방식과 로그인 상태를 정하지 않으면 기능을 만들며 정해지고, 나중에 바꾸기 비싸다. 오래 사는 토큰을 브라우저에 두면 로그아웃 · 탈취 뒤에도 쓰이고 스크립트 하나에 훔쳐진다. 엔드포인트마다 로그인을 확인하면 하나를 빠뜨려 열린다. 웹훅 · 서비스끼리의 호출은 무엇으로 믿는지 기준이 없다. 앞 설계들은 인증을 전제로만 썼다 — 서버가 확인한 로그인 정보(TENANT-002), 아는 것만으로 권한이 되는 값(PERSIST-004), 인증 실패라는 종류(`error-handling`), "누구"는 본문이 아니라 인증에서(`input-validation`).

## 결정

사람의 로그인은 **바깥 로그인 서비스(OIDC)** 에 맡기고, 로그인한 뒤에는 **우리 서버의 세션** — 뜻 없는 ID 를 `HttpOnly` 쿠키로 — 으로 들고 다닌다. 확인은 **들어오는 쪽 한 곳에서, 기본은 거절**로 하고, 코어는 확인된 "누구"를 받는다. 기계는 **보낸 쪽마다 정한 방법**(웹훅 서명 · 받는 서비스를 정한 짧은 토큰 · API 키)으로 증명한다.

## 선택지 비교

| 선택지 | 장점 | 단점 | 언제 고르나 |
|---|---|---|---|
| A. 직접 비밀번호 + 서버 세션 | 바깥 의존 · 비용 없음 | 비밀번호 저장 · 유출 대조 · 재설정 · 실패 제한 · 다중 요소를 모두 만들고 지킨다 | 바깥 서비스를 쓸 수 없을 때 |
| B. 로그인 서비스 + 브라우저가 토큰(JWT)을 쥠 | 서버가 상태를 안 본다 | 끊을 수 없고, 스크립트가 훔친다 ([OWASP JWT](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html) · [브라우저 앱 BCP](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps)) | 고르지 않음 |
| **C. 로그인 서비스 + 우리 서버 세션 (서버가 토큰을 쥠)** | 어려운 일은 맡기고, 로그인 상태는 바로 끊을 수 있다. 업무 앱에 가장 권하는 방식(BFF) | 바깥 의존 · 비용, 세션 저장소 | **기본값** |

세부 선택 (비교 → [authentication-options](../../../../docs/research/authentication-options.md)):

| 정한 것 | 고른 것 | 고르지 않은 것 |
|---|---|---|
| 두는 곳 | 브라우저는 `HttpOnly` · `Secure` · `SameSite` 쿠키, 앱은 OS 보안 저장소 ([OWASP HTML5](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) · [NIST 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) 5.1) | local storage |
| 끊기 | 서버가 만료 · 로그아웃, 로그인 · 권한 변경 때 ID 새로, 한 사람의 세션을 모두 끊기, 민감한 일은 다시 인증 ([OWASP Session](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)) | 쿠키 만료에 맡기기 |
| 기계 | 웹훅은 원문 서명 + 시각 + 키 둘 ([Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md)), 서비스끼리는 대상을 정한 짧은 토큰 ([RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)), API 키는 해시로 · 고객사에 묶음 | 내부 망이면 믿기 |
| 다중 요소 | 권한이 큰 사람만 필수, 패스키 하나는 제공 (NIST AAL2) | 모두 필수 · 프로젝트에 맡김 |
| 시도 제한 | 계정과 출발지마다, 계정이 있는지 드러내지 않음 ([OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)) | IP 로만 |
| 확인 자리 | 들어오는 쪽 한 곳, 기본은 거절 | 엔드포인트마다 · 코어에서 |

## 결과

- **얻는 것**: 비밀번호 · 다중 요소 · 패스키를 만들지 않는다. 로그아웃 · 탈취 때 바로 끊는다. 새 엔드포인트가 저절로 닫혀 있다. 코어는 로그인 기술을 바꿔도 그대로다. 웹훅 · 서비스 호출을 꾸밀 수 없다.
- **잃는 것**: 로그인 서비스에 기대고(멈추면 새 로그인이 안 된다 — 이미 로그인한 세션은 계속), 사용자 수에 따라 돈이 든다. 세션 저장소를 둔다. 쿠키를 쓰니 상태를 바꾸는 요청의 출처를 확인해야 한다.
- **새로 생기는 결정**: 어느 로그인 서비스를 쓸지 · 만료 값(프로젝트) · 누가 무엇을 해도 되나(`authorization`) · 서명 키 · 클라이언트 비밀을 두는 곳(`secrets`).

## 벗어나도 되는 경우

- 망 분리 · 규제로 바깥 서비스를 쓸 수 없다 — 직접 비밀번호(A). 프레임워크의 인증을 쓰고 NIST 비밀번호 규칙(15자 이상 · 유출 목록 대조 · 조합 규칙 · 정기 변경 강요 없음)과 AUTHN-013 · 014 · 015 를 직접 지킨다. ADR 을 남긴다 (AUTHN-001).
- 브라우저 없이 기계만 부르는 API — 세션 대신 API 키나 대상을 정한 짧은 토큰(AUTHN-012)만 쓴다.
- 혼자 쓰는 도구 — 로그인 서비스 대신 앞단의 접근 제한으로 충분할 수 있다. 이유를 남긴다.

## 재검토 조건

- 로그인 서비스 비용이 사용자 수에 비해 지나치게 커진다 — 직접 로그인이나 다른 서비스로 옮길지 본다 (OIDC 라 코어는 그대로다).
- 세션 저장소가 요청마다 병목이 된다 — 캐시 앞단을 두거나, 서명한 짧은 세션 값 + 끊은 목록으로 바꿀지 본다.
- 로그인 서비스의 알림을 받을 수 없어 끊기가 늦는 사고가 난다 — 세션 전체 만료를 줄이거나 서비스를 다시 고른다.
