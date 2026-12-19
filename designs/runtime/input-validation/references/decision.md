---
type: decision
design: input-validation
status: accepted
decided: 2026-12-19
superseded_by: 없음
tags: [architecture, decision, runtime]
---

# Input Validation — 우리 기본값

## 배경

검사를 어디서 할지 정하지 않으면 같은 검사가 컨트롤러 · 서비스 · 엔티티에 흩어지고, 하나만 고쳐 어긋난다. 요청을 도메인 객체에 바로 묶으면 끼워 넣은 칸이 저장되고, 길이 제한이 없으면 큰 값이 DB 까지 간다. 형식 검사와 업무 규칙이 같은 곳에서 같은 에러로 나가면 클라이언트는 고칠 것과 상황을 바꿀 것을 가리지 못한다. 앞 설계들은 조각만 정했다 — HTTP 스키마는 어댑터에(HEX-010), 업무 규칙은 DB 제약이 마지막에(PERSIST-007), 계약의 정본은 한 곳(MONOREPO-008), 입력 잘못은 칸 목록으로(ERR-005).

## 결정

입력은 **세 겹**에서 막는다 — 경계는 계약에 적을 수 있는 모양을, 도메인은 업무 불변식을, DB 제약은 마지막을. 경계는 검사한 결과를 **코어의 타입으로 바꿔** 넘긴다. API **계약을 먼저** 써서 정본으로 두고 서버의 모양 검사는 계약에서 나온다. 받는 요청의 **모르는 칸은 거절**하고, 읽는 쪽은 아는 칸만 읽는다.

## 선택지 비교

| 선택지 | 장점 | 단점 | 언제 고르나 |
|---|---|---|---|
| A. 경계에서 모두(요청 타입에 규칙을 다 단다) | 한 곳 | 업무 규칙이 어댑터에 산다. 다른 입구에서 다시 써야 한다 | 업무 규칙이 거의 없는 CRUD |
| B. 도메인에서 모두 | 업무 규칙이 한 곳 | 모양 검사까지 도메인이 하고, 잘못된 값이 안쪽까지 온다 | 고르지 않음 |
| **C. 세 겹 — 경계 = 모양, 도메인 = 불변식, DB = 마지막** | 같은 검사가 두 번 쓰이지 않는다. 문법 / 의미 구분과 맞는다 ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)) | 모양과 업무를 가르는 기준을 알아야 한다 | **기본값** |

세부 선택 (비교 → [input-validation-options](../../../../docs/research/input-validation-options.md)):

| 정한 것 | 고른 것 | 고르지 않은 것 |
|---|---|---|
| 넘기는 법 | 코어 타입으로 바꿔 넘기기 ([King](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)) | 검사만 하고 원시 값 |
| 계약 | 계약 먼저 — 계약 파일이 정본, 검사는 계약에서 ([OpenAPI Initiative](https://learn.openapis.org/best-practices.html)) | 코드에서 계약 생성 · 따로 쓰기 |
| 모르는 칸 | 받는 요청은 거절, 읽는 쪽은 무시 ([Mass Assignment](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) · [Tolerant Reader](https://martinfowler.com/bliki/TolerantReader.html)) | 요청도 무시 |
| 크기 | 상한을 계약에, 본문은 파싱 전에 ([OWASP API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)) | 상한 없음 |

내가 겪은 것 — rag-ingestion 에서 입력 검증을 응답 형식 · 에러 코드와 함께 뒤늦게(053 → 058) 고쳤다. 컨트롤러와 서비스에 같은 검사가 흩어져 있었다.

## 결과

- **얻는 것**: 검사가 겹마다 한 번이다. 코어는 잘못된 값을 받을 수 없다. 문서와 검사가 어긋나지 않는다. 끼워 넣은 칸과 큰 값이 들어오지 않는다.
- **잃는 것**: 입력 타입 · 값 객체가 는다. 계약을 먼저 써야 한다. 새 칸은 서버를 먼저 배포해야 한다.
- **새로 생기는 결정**: 계약에서 무엇을 생성할지(도구, 프로젝트가 정함) · 권한 확인(Phase 6).

## 벗어나도 되는 경우

- 언어가 같은 앱끼리 계약 패키지를 함께 쓴다 — 그 패키지가 계약 파일의 자리다 (MONOREPO-008).
- 이미 코드에서 계약을 만드는 큰 API — 만든 계약을 커밋하고 CI 에서 다시 만들어 비교한다. 정본은 여전히 하나다.
- 클라이언트를 우리가 배포하지 않고 서버보다 먼저 새 칸을 보낼 수 있다 — 그 칸들에 한해 무시하고, 그 이유를 계약에 적는다.

## 재검토 조건

- 계약에서 생성한 검사로 표현하지 못하는 모양이 늘어난다 — 생성 도구를 다시 본다.
- 업무 규칙이 거의 없어 도메인이 비어 간다 — 경계에서 모두(A)로 줄이는 것을 본다.
- 모르는 칸 거절로 배포 순서 사고가 잦다 — 무시로 바꾸고 끼워 넣기는 입력 타입으로만 막는다.
