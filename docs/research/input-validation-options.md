---
type: research
date: 2026-12-19
status: 결정됨
tags: [architecture, research, runtime, validation]
---

# 들어오는 것을 어디서 막나 — 선택지 비교

> spec-04-02. 킥오프 시트 3번(에러 처리 · 입력 검증)의 입력 검증 쪽에 채울 기본값을 고르기 위한 비교다. 앞에서 정한 것: HTTP 스키마는 주도 어댑터에, 엔티티와 따로 ([hexagonal-architecture](../../designs/structure/hexagonal-architecture/SKILL.md) HEX-010), 주도 어댑터는 피주도 포트를 부르지 않는다(HEX-006), 업무 규칙은 DB 제약이 마지막에 막는다 ([data-persistence](../../designs/data/data-persistence/SKILL.md) PERSIST-007), API 계약의 정본은 한 곳 ([monorepo](../../designs/repository/monorepo/SKILL.md) MONOREPO-008), 입력 잘못은 칸마다 목록으로 한 번에 · 업무 규칙 거절은 따로 ([error-handling](../../designs/runtime/error-handling/SKILL.md) ERR-001 · 005), 메시지 형식은 정본이 있고 버전이 있다 ([transactional-outbox](../../designs/runtime/transactional-outbox/SKILL.md) OUTBOX-009).

## 0. 결정 (2026-12-19)

사용자가 고른 것: **세 겹(경계 · 도메인 · DB) · 코어 타입으로 바꿔 넘기기 · 계약 먼저 · 받는 요청은 모르는 칸 거절, 읽는 쪽은 무시**. 나머지(크기 상한 · ⑤ · ⑥ · 이름)는 권장안대로. 검증 뒤 사용자 결정 둘: 웹훅은 보낸 쪽이 형식을 정하니 읽는 쪽처럼 모르는 칸을 무시한다 · 바깥 응답이 어긋나도 바깥에서 일이 일어났을 수 있으면 결과 모름(ERR-012). 설계 → [input-validation](../../designs/runtime/input-validation/SKILL.md)

## 1. 원전이 말하는 것

| 출처 | 하는 말 |
|---|---|
| [OWASP, Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) | **문법**(타입 · 형식)과 **의미**(시작일 < 종료일)를 모두 검사하고 칸마다 규칙을 정한다. 서버에서 검사하고, 내부 API · 큐에서 온 값도 신뢰 경계를 넘으면 검사한다. 차단 목록 · "정리" 대신 **허용 목록**. 크기는 파싱 **전에** 제한하고 중첩 깊이도. 실패하면 거절하고 반쯤 검사한 값으로 계속하지 않는다 |
| [OWASP, Mass Assignment](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) · [API Security 2023 API3](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) | 요청을 도메인 객체에 바로 묶으면 클라이언트가 `isAdmin` · `total_price` 같은 칸을 끼워 보낸다. **바꿀 수 있는 칸만 담은 입력 전용 타입**을 두고 허용 목록으로. 이것이 권한 검사를 대신하지는 않는다 |
| [OWASP, API Security 2023 API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) | 모든 입력에 **최대 문자열 길이 · 목록 개수 · 업로드 크기 · 페이지당 개수**를 정하고 강제한다. 숫자는 업무에 맞춰 |
| [King, Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) | 검사하고 결과를 버리지 말고, **더 정확한 타입으로 바꿔 돌려준다**. 바깥 입력이 들어오는 경계에서 한 번만 하고, 그 뒤 코드는 다시 검사하지 않는다. 검사를 여기저기 흩는 것(shotgun parsing)은 처리 도중에 잘못을 발견해 되돌리기 어렵다 |
| [Fowler, Value Object](https://martinfowler.com/bliki/ValueObject.html) · [Khorikov, Validation and DDD](https://enterprisecraftsmanship.com/posts/validation-and-ddd/) | 원시 문자열을 값 객체(전화번호 · 금액)로 바꾸면 검사의 자리가 생긴다. 엔티티가 먼저 잘못된 상태가 된 뒤 `IsValid` 로 묻는 것은 불변식을 깬다. 서비스 계층에서만 검사하면 도메인 지식이 샌다 — 엔티티가 스스로 거절하게 |
| [OpenAPI Initiative, Best Practices](https://learn.openapis.org/best-practices.html) · [SmartBear, API-First](https://swagger.io/resources/articles/adopting-an-api-first-approach/) · [Zalando 규칙 100 · 101](https://opensource.zalando.com/restful-api-guidelines/) | **계약을 먼저(design-first)** 권한다 — 코드에서 만든 명세는 코드를 따라가 불완전해지기 쉽다. 어느 쪽이든 **정본은 하나**, 어긋나면 CI 가 잡는다. 계약에서 문서 · 목 · SDK 를 만든다 |
| [JSON Schema, additionalProperties](https://json-schema.org/understanding-json-schema/reference/object#additionalproperties) · [Fowler, Tolerant Reader](https://martinfowler.com/bliki/TolerantReader.html) · Zalando 108 · 109 | 스키마는 기본으로 모르는 칸을 **허용**한다 — 거절하려면 명시해야 한다. 받는 쪽(읽는 쪽)은 필요한 칸만 읽고 나머지는 무시해야 보내는 쪽이 칸을 더할 수 있다. 다만 서비스가 받는 요청은 보수적으로 — 모르는 칸을 거절하는 것은 의도한 예외(Zalando 109) |
| [RFC 9110, 413](https://www.rfc-editor.org/rfc/rfc9110.html#name-413-content-too-large) | 본문이 서버가 처리할 크기보다 크면 413 으로 거절한다 |

**출처들이 함께 권하는 것**: 서버에서 모두 검사 · 허용 목록 · 파싱 전에 크기 제한 · 검사한 값은 더 정확한 타입으로 · 실패하면 거절하고 계속하지 않음.
**갈리는 곳**: 모르는 칸을 거절하나 무시하나(받는 요청 vs 읽는 응답) · 도메인 객체가 스스로 검사하나 경계에서 한 번 하나.

**내가 겪은 것** — rag-ingestion 에서 입력 검증을 응답 형식 · 에러 코드와 함께 뒤늦게(053 → 058) 고쳤다. 컨트롤러 · 서비스에 같은 검사가 흩어져 있었다.

## 2. 정해야 할 것과 권장안

### ① 어디서 무엇을 막나 — 권장: **세 겹, 겹마다 하는 일이 다르다**

| 선택지 | 얻는 것 | 잃는 것 |
|---|---|---|
| A. 경계에서 모두(DTO 에 규칙을 다 단다) | 한 곳이다 | 업무 규칙이 어댑터에 산다(HEX-008). 다른 입구(메시지 · 배치)에서 다시 써야 한다 |
| B. 도메인에서 모두 | 업무 규칙이 한 곳 | 타입 · 크기 같은 모양 검사까지 도메인이 하고, 잘못된 값이 안쪽까지 온다 |
| **C. 경계 = 모양, 도메인 = 업무 불변식, DB = 마지막** | 겹마다 묻는 것이 다르니 같은 검사가 두 번 쓰이지 않는다. OWASP 의 문법 / 의미와 맞는다 | 무엇이 모양이고 무엇이 업무인지 기준을 적어야 한다 |

기준: **계약(스키마)으로 적을 수 있는 것은 경계** — 타입 · 필수 · 길이 · 범위 · 형식 · 허용 값 · 개수 · 크기. **다른 값이나 지금 상태를 봐야 아는 것은 도메인** — 시작 < 끝, 정원, 지난 날짜, 취소 기한. 경계 실패는 입력 잘못(400, 칸 목록), 도메인 실패는 업무 규칙 거절(422). DB 제약은 동시에 들어올 때를 막는 마지막 겹이다(PERSIST-007).

### ② 검사한 값을 어떻게 넘기나 — 권장: **경계가 검사한 결과를 코어의 타입으로 바꿔 넘긴다 (parse, don't validate)**

| 선택지 | 얻는 것 | 잃는 것 |
|---|---|---|
| A. 검사만 하고 원시 값(문자열 · 숫자)을 넘긴다 | 쉽다 | 코어는 검사됐는지 모르니 다시 검사하거나 믿는다 |
| **B. 코어의 입력 타입(명령 · 값 객체)으로 바꿔 넘긴다** | 코어는 잘못된 값을 받을 수 없다. 다른 입구도 같은 타입을 만들어야 하니 검사가 빠지지 않는다 | 타입이 는다 |

값 객체(금액 · 이메일 · 기간)는 만들 때 스스로 지킨다 — 경계를 거치지 않는 입구(배치 · 시험)에서도. 경계는 그 값 객체를 만들다 난 실패를 칸 목록으로 모은다.

### ③ API 계약 — 권장: **계약을 먼저 쓰고, 서버의 모양 검사는 계약에서 나온다**

| 선택지 | 얻는 것 | 잃는 것 |
|---|---|---|
| **A. 계약 먼저 — 계약 파일이 정본, 서버 입력 타입 · 검사는 계약에서 생성하거나 계약 시험으로 맞춘다** | 문서와 검사가 어긋날 수 없다. 프론트와 동시에 일한다. OpenAPI Initiative · Zalando 가 권한다 | 계약을 손으로(편집기로) 먼저 써야 한다 |
| B. 코드 먼저 — 코드의 주석 · 타입에서 계약을 만든다 | 익숙하다. 언어가 같으면 빠르다 | 계약이 코드를 따라가 불완전해지기 쉽다. 만든 계약을 커밋하고 CI 에서 다시 만들어 비교해야 한다 |
| C. 따로 쓴다 | — | 둘이 어긋난다. 고르지 않음 |

MONOREPO-008 은 "정본은 한 곳"만 정했다. 이 결정은 그 정본을 무엇으로 두나다. 언어가 같은 프론트와 백엔드가 계약 패키지를 함께 쓰는 경우(MONOREPO-008 의 앞 경우)는 그 패키지가 계약 파일과 같은 자리다.

### ④ 모르는 칸 · 크기 — 권장: **받는 요청은 모르는 칸을 거절하고, 읽는 쪽은 무시한다. 크기 상한은 계약에**

| 선택지 | 얻는 것 | 잃는 것 |
|---|---|---|
| **A. 요청은 거절(허용 목록), 응답 · 메시지를 읽을 때는 무시** | 끼워 넣기(mass assignment)를 막고, 오타 난 칸을 조용히 버리지 않는다. 보내는 쪽은 칸을 더할 수 있다 | 클라이언트가 새 칸을 먼저 보내면 거절된다 — 서버를 먼저 배포한다 |
| B. 요청도 무시 | 클라이언트 · 서버 배포 순서가 자유롭다 | `isAdmin` 같은 칸이 묶이는 사고를 입력 타입이 막아야 하고, 오타가 성공처럼 보인다 |

크기: 본문 크기 · 문자열 길이 · 목록 개수 · 중첩 깊이 · 페이지당 개수의 상한을 계약(또는 앞단 설정)에 적는다. 본문 크기는 파싱 전에(413).

### ⑤ 메시지 · 웹훅 · 바깥 응답 — 권장: **신뢰 경계를 넘는 것은 모두 검사한다. 엄격함은 누가 보냈는지로**

- **웹훅**(바깥이 보냄): 요청과 같다 — 모양을 검사하고 코어 타입으로. 서명 확인은 Phase 6.
- **우리 모듈의 메시지**: 정본 형식(OUTBOX-009)이 있다. 받는 쪽은 형식 버전을 보고 아는 칸만 읽는다. 형식이 깨졌으면 잘못된 메시지로 바로 실패함(ERR-013).
- **바깥 시스템의 응답**: 피주도 어댑터가 필요한 칸만 읽어 코어 타입으로 바꾼다. 필요한 칸이 없거나 이상하면 고장이다(ERR-004) — 바깥이 준 값을 검사 없이 코어로 넘기지 않는다.

### ⑥ DB 를 봐야 아는 검사 — 권장: **유스케이스 · 도메인이 저장소 포트로 하고, DB 제약이 마지막**

"그 수업이 있나", "같은 이메일이 있나"는 모양이 아니다. 주도 어댑터는 저장소를 부를 수 없다(HEX-006). 유스케이스가 저장소 포트로 읽고, 없으면 "없음", 겹치면 "지금 상태와 부딪힘"으로 알린다. 동시에 들어오는 둘은 DB 유일 제약이 막는다(PERSIST-007).

## 3. 설계 이름과 범위

- 이름: **`input-validation`** (영역 `runtime`), 접두사 **`INPUT`**.
- 응답 모양은 `error-handling`, 계약을 어디에 두나는 `monorepo`, 업무 규칙의 자리는 `hexagonal-architecture` 를 가리킨다.
- 예상 규칙 수: 11개 안팎.
