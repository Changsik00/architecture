---
type: decision
design: api-error-model
status: proposed
decided: 2026-12-10
superseded_by: 없음
tags: [architecture, decision, backend, api, error-handling]
---

# api-error-model — 우리 기본값

## 배경

HTTP API의 에러 응답은 프레임워크 기본값 · 개발자 취향 · 에이전트마다 제각각이 되기 쉽다. FastAPI만 해도 `HTTPException`은 `{"detail": "..."}`, 검증 실패는 `{"detail": [ {...} ]}`, 처리 안 된 예외는 평문 `Internal Server Error`로 서로 다른 모양을 낸다. 클라이언트(React)는 에러마다 다른 파싱을 해야 하고, 사람이 읽는 메시지를 문자열 비교하는 코드가 생긴다.

rag-ingestion에서는 이것을 두 번 고쳤다 — 053에서 catch-all 500을 걷어내고 자체 래퍼(`status` · `error_code` · `message`)를 만들었고, 058에서 빠져 있던 422 · 404 · 405까지 같은 모양으로 맞췄다. **처음부터 형식 · 코드 체계 · 매핑 위치를 정했으면 한 번에 끝날 일이었다.**

## 결정

1. **에러 응답 형식은 [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)** (`application/problem+json`)를 쓴다. 확장 필드로 **`code`(기계용 안정 코드)**, 검증 실패 시 **`errors[]`**, 추적용 **`trace_id`** 를 더한다.
2. **클라이언트는 `code`로 분기한다.** `title` · `detail`은 사람용이며 파싱하지 않는다.
3. **도메인 계층은 HTTP를 모른다.** 도메인 예외에 `code`만 붙이고, HTTP 상태 매핑은 API 계층의 **한 곳(예외 핸들러)** 에서만 한다.
4. 성공 응답은 **리소스를 그대로** 반환한다. `{"status": "success", "data": ...}` 래퍼를 쓰지 않는다.

```json
HTTP/1.1 404 Not Found
Content-Type: application/problem+json

{
  "type": "https://example.com/problems/order-not-found",
  "title": "주문을 찾을 수 없습니다",
  "status": 404,
  "detail": "주문 ord_123이 없습니다.",
  "instance": "/v1/orders/ord_123",
  "code": "ORDER_NOT_FOUND",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

## 선택지 비교

| 선택지 | 장점 | 단점 | 언제 고르나 |
|---|---|---|---|
| **RFC 9457 Problem Details** ✅ | IETF 표준 · 미디어 타입이 있어 도구 · 게이트웨이 · 라이브러리가 인식. 확장 필드 허용. Zalando 등 공개 가이드라인이 채택 | `type` URI를 정해야 함. 필드 이름이 표준에 묶임 | **기본값.** 공개 · 내부 REST API 모두 |
| FastAPI 기본 (`{"detail": ...}`) | 추가 코드 없음 | 에러 종류마다 모양이 다름(문자열 / 배열 / 평문). 기계용 코드 없음 | 프로토타입 · 일회성 스크립트 |
| 자체 래퍼 (`status` · `error_code` · `message`) | 자유로움. 팀에 익숙 | 표준이 아님 → 프로젝트마다 이름이 달라짐(`error_code` vs `code` vs `errorCode`). HTTP 상태와 `status` 필드가 중복 | 이미 이 형식으로 굳은 외부 계약이 있을 때만 |
| Google AIP-193 (`google.rpc.Status` + `ErrorInfo`) | `reason` + `domain`으로 코드 체계가 잘 정리됨. gRPC와 일관 | REST JSON에선 표준 미디어 타입 아님. 구조가 깊음 | gRPC가 주력이거나 Google 스타일 API를 따를 때 |
| JSON:API `errors[]` | 다중 에러가 기본 | JSON:API 전체를 채택할 때만 자연스러움 | 이미 JSON:API를 쓸 때 |

**코드 체계는 AIP-193에서 빌린다** — `code`는 `UPPER_SNAKE_CASE`, 최대 63자, 한 번 공개하면 의미를 바꾸지 않는다 (AIP-193 `ErrorInfo.reason`과 같은 규칙).

### 상태 코드 매핑 기본값

| 상황 | 상태 | 예시 `code` |
|---|---|---|
| 요청 스키마 · 값 검증 실패 (Pydantic) | **422** | `VALIDATION_FAILED` |
| JSON 파싱 불가 등 요청 자체가 깨짐 | 400 | `MALFORMED_REQUEST` |
| 인증 없음 · 실패 | 401 | `UNAUTHENTICATED` |
| 권한 없음 | 403 | `PERMISSION_DENIED` |
| 리소스 없음 | 404 | `ORDER_NOT_FOUND` |
| 현재 상태와 충돌 (중복 · 상태 전이 불가 · 버전 충돌) | **409** | `ORDER_ALREADY_PAID` |
| 요청은 올바르나 비즈니스 규칙 위반 | **422** | `INSUFFICIENT_STOCK` |
| 요청 과다 | 429 | `RATE_LIMITED` |
| 처리 못 한 예외 | 500 | `INTERNAL_ERROR` |
| 외부 의존성(LLM · 결제 · 스크래퍼) 실패 | 502 / 503 / 504 | `UPSTREAM_FAILED` · `UPSTREAM_UNAVAILABLE` · `UPSTREAM_TIMEOUT` |

- **409 vs 422 경계**: "리소스의 *현재 상태* 때문에 안 된다"(다시 조회하면 결과가 바뀔 수 있음)면 409, "요청 *내용*이 규칙에 맞지 않는다"면 422.
- 400은 좁게 쓴다. 의미 검증 실패를 400으로 보내지 않는다 (FastAPI 기본과 맞춤).

## 결과

- **긍정**: 클라이언트 에러 처리가 `code` 하나로 통일된다. 에이전트가 새 엔드포인트를 만들어도 예외만 던지면 형식이 자동으로 맞는다. 문서(OpenAPI)에 에러 응답이 한 스키마로 나타난다.
- **부정**: 도메인 예외 → 상태 매핑 표를 관리해야 한다. 처음 설정 코드(핸들러 4종)가 필요하다.
- **중립**: `code` 목록이 사실상 공개 계약이 된다 → 추가는 자유, 변경 · 삭제는 신중하게.

## 벗어나도 되는 경우

- 이미 다른 에러 형식으로 클라이언트가 배포된 **외부 계약**이 있을 때 — 그 형식을 유지하고 내부만 이 모델을 따른다(경계에서 변환).
- gRPC가 주력인 서비스 → AIP-193(`google.rpc.Status`)을 따른다.
- GraphQL 엔드포인트 → GraphQL `errors[]` 규약을 따르고 `extensions.code`에 같은 코드를 쓴다.

## 재검토 조건

- RFC 9457이 다시 개정되거나 후속 표준이 나올 때.
- FastAPI가 Problem Details를 기본 지원하게 되면 → 직접 만든 핸들러를 걷어낼지 검토.
- 클라이언트가 여러 언어 · 다국어 UI가 되어 `title` · `detail` 지역화가 필요해질 때.

근거 출처: RFC 9457 (2023-07, RFC 7807 대체) · Google AIP-193 · Zalando RESTful API Guidelines rule 176 · FastAPI "Handling Errors" 문서 · rag-ingestion spec 053 · 058.
