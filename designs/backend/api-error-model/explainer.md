---
type: explainer
design: api-error-model
difficulty: 초
aliases: [API 에러 모델, 에러 응답 표준, Problem Details, problem+json, RFC 7807, RFC 9457]
tags: [architecture, explainer, backend, api, error-handling, rfc9457]
---

# api-error-model (API 에러 응답 모델)

> **대상**: HTTP API를 만들거나 쓰는 개발자 · 에러 처리를 "그때그때" 해 온 사람 · **원전**: [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457) (IETF, 2023) · 코드 체계는 [Google AIP-193](https://google.aip.dev/193)

## 상황

API는 성공보다 실패할 때 더 많은 말을 해야 한다. 성공은 "여기 주문 있어요" 하나지만, 실패는 이유가 다양하다.

- 입력이 틀렸다 (수량이 음수, 이메일 형식 오류)
- 찾는 게 없다 (없는 주문 ID)
- 지금 상태로는 안 된다 (이미 결제된 주문을 다시 결제)
- 권한이 없다
- 우리 서버가 터졌다
- 우리가 부른 외부 서비스(LLM · 결제사)가 터졌다

클라이언트(React 화면, 다른 서비스, 모바일 앱)는 이 이유에 따라 **다르게 반응**해야 한다. 입력 오류면 해당 필드에 빨간 글씨를, 충돌이면 "새로고침 후 다시 시도"를, 서버 오류면 "잠시 후 다시"를 보여 준다. 그러려면 에러 응답이 **기계가 읽을 수 있는 일정한 모양**이어야 한다.

## 문제

아무것도 정하지 않으면 에러 응답은 자연스럽게 제각각이 된다. FastAPI 하나만으로도 이렇게 된다.

```text
raise HTTPException(404, "not found")   → {"detail": "not found"}
Pydantic 검증 실패                        → {"detail": [{"loc": [...], "msg": ..., "type": ...}]}
없는 경로                                 → {"detail": "Not Found"}
처리 안 된 예외                           → Internal Server Error   (JSON도 아닌 평문)
개발자 A가 만든 엔드포인트                → {"error": "ORDER_NOT_FOUND"}
개발자 B · 에이전트 B                     → {"success": false, "message": "주문 없음"}
```

같은 서버에서 `detail`이 문자열이기도, 배열이기도 하고, 아예 JSON이 아니기도 하다. 그러면 클라이언트에는 이런 코드가 생긴다.

```ts
if (typeof err.detail === "string" && err.detail.includes("not found")) { ... }   // 😱 메시지 문구가 바뀌면 깨진다
```

그리고 흔한 지름길 하나가 더 있다 — **"모든 예외를 잡아서 500"**.

```python
@router.post("/orders")
def create(req: OrderIn):
    try:
        return service.create(req)
    except Exception as e:
        return JSONResponse({"error": str(e)}, status_code=500)   # 입력 실수도 500, 내부 정보도 노출
```

사용자 실수(4xx)와 진짜 장애(5xx)가 구분되지 않으니 모니터링 경보가 의미를 잃고, `str(e)`로 DB 쿼리나 파일 경로가 바깥에 샌다.

## 고려할 힘

| 힘 | 한쪽 | 다른 쪽 |
|---|---|---|
| **사람 vs 기계** | 사람이 읽기 좋은 메시지 | 프로그램이 분기하기 좋은 안정 코드 |
| **표준 vs 자유** | 업계 표준을 따르면 도구 · 라이브러리가 알아본다 | 우리 입맛대로 필드를 짓고 싶다 |
| **정보 vs 보안** | 디버깅하려면 자세할수록 좋다 | 바깥에 내부 구조를 보이면 위험하다 |
| **계층 분리 vs 편의** | 도메인은 HTTP를 몰라야 재사용된다 | 서비스에서 바로 `HTTPException(404)` 던지는 게 편하다 |
| **세밀함 vs 단순함** | 상태 코드를 상황마다 정확히 | 다 400/500으로 퉁치면 고민이 없다 |

## 해법

세 가지를 정한다: **모양(형식)**, **이름(코드)**, **변환 위치(계층)**.

### 1. 모양 — RFC 9457 Problem Details

IETF가 정한 HTTP 에러 응답 표준이다. 2016년 RFC 7807로 나왔고 2023년 RFC 9457로 개정됐다. 미디어 타입 `application/problem+json`과 다섯 개의 표준 필드를 정한다.

| 필드 | 뜻 | 예 |
|---|---|---|
| `type` | 문제 종류를 식별하는 URI. 문서 페이지를 가리키면 좋다 (없으면 `about:blank`) | `https://example.com/problems/order-not-found` |
| `title` | 문제 종류의 짧은 요약. 같은 `type`이면 같은 `title` | `주문을 찾을 수 없습니다` |
| `status` | HTTP 상태 코드 (숫자) | `404` |
| `detail` | **이번** 발생에 대한 사람용 설명 | `주문 ord_123이 없습니다.` |
| `instance` | 이번 발생을 가리키는 URI (보통 요청 경로) | `/v1/orders/ord_123` |

그리고 **확장 필드**를 자유롭게 더할 수 있다. 우리는 세 개를 더한다.

- `code` — 기계용 안정 코드 (`ORDER_NOT_FOUND`). 클라이언트는 이것만 보고 분기한다.
- `errors[]` — 검증 실패 시 필드별 상세 (RFC 9457 본문 예시와 같은 모양: `pointer` + `detail`)
- `trace_id` — 서버 로그와 연결하는 추적 ID

```json
{
  "type": "https://example.com/problems/validation-failed",
  "title": "입력값이 올바르지 않습니다",
  "status": 422,
  "detail": "2개 필드가 올바르지 않습니다.",
  "instance": "/v1/orders",
  "code": "VALIDATION_FAILED",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "errors": [
    { "pointer": "#/items/0/quantity", "detail": "0보다 커야 합니다" },
    { "pointer": "#/email", "detail": "이메일 형식이 아닙니다" }
  ]
}
```

> 💡 **`type`과 `code`가 겹치지 않나?** 겹친다. RFC 9457 입장에서 문제 종류의 식별자는 `type`(URI)이다. 다만 URI는 길고 도메인이 바뀌면 같이 바뀌어서, 실무에서는 짧은 `code`를 따로 두고 `type`은 `code`에서 만들어 쓰는 경우가 많다. 우리도 `type = <base>/<code를 kebab-case로>`로 둘을 묶는다.

### 2. 이름 — 안정 코드 체계

`code`는 **공개 계약**이다. 클라이언트가 `if (code === "ORDER_ALREADY_PAID")`로 분기하는 순간 바꿀 수 없다. 그래서 Google AIP-193의 `ErrorInfo.reason` 규칙을 빌린다.

- `UPPER_SNAKE_CASE`, 63자 이하
- 한 번 공개하면 의미를 바꾸지 않는다 (바꿔야 하면 새 코드를 만든다)
- 코드는 **한 곳(레지스트리)** 에만 정의한다 → 오타 · 중복 방지

### 3. 변환 위치 — 도메인은 HTTP를 모른다

```mermaid
flowchart LR
    subgraph domain[도메인 · 애플리케이션]
        S[OrderService] -- "raise OrderNotFound" --> E((AppError))
    end
    subgraph api[API 계층]
        R[Router] --> S
        H[예외 핸들러 4종]
    end
    E -- 전파 --> H
    V[Pydantic 검증 실패] --> H
    X[없는 경로 · 405] --> H
    U[처리 안 된 예외] --> H
    H -- "application/problem+json" --> C[클라이언트]
    C -- "code로 분기" --> UI[화면]
```

- 서비스는 `raise OrderNotFound(...)` 만 한다. 이 예외는 `code`와 "어떤 종류인지(없음 · 충돌 · 규칙 위반)"만 안다.
- **HTTP 상태 결정 · 응답 생성은 API 계층의 예외 핸들러 한 곳**에서 한다.
- 이렇게 하면 같은 서비스를 배치 작업 · 메시지 워커 · CLI에서 불러도 HTTP와 무관한 예외로 자연스럽게 쓸 수 있다.

FastAPI에서는 핸들러를 **네 종류** 등록해야 모든 출구가 막힌다.

| 핸들러 대상 | 잡는 것 | 빠뜨리면 |
|---|---|---|
| `AppError` | 우리가 의도해서 던진 예외 | 500으로 떨어짐 |
| `RequestValidationError` | Pydantic 검증 실패 · 깨진 JSON | FastAPI 기본 `{"detail": [...]}` 모양으로 샘 |
| `starlette.exceptions.HTTPException` | 없는 경로(404) · 잘못된 메서드(405) · 직접 던진 `HTTPException` | 기본 `{"detail": "Not Found"}` 모양으로 샘 |
| `Exception` | 그 밖의 모든 것 | 평문 `Internal Server Error` |

> ⚠️ 세 번째가 함정이다 (FastAPI 0.166에서 직접 확인). `fastapi.HTTPException`은 Starlette 것을 상속한 자식이라, **자식(fastapi 것)에 등록하면 라우팅 단계에서 Starlette가 직접 던지는 404 · 405는 못 잡는다.** 부모(starlette 것)에 등록해야 둘 다 잡힌다.

### 상태 코드 고르기

```mermaid
flowchart TD
    A[실패] --> B{요청을 해석할 수 있나?}
    B -- "JSON 깨짐" --> S400[400 MALFORMED_REQUEST]
    B -- 예 --> C{스키마 · 값 검증 통과?}
    C -- 아니오 --> S422a[422 VALIDATION_FAILED]
    C -- 예 --> D{누구인지 · 권한?}
    D -- 인증 없음 --> S401[401]
    D -- 권한 없음 --> S403[403]
    D -- 통과 --> E{대상이 있나?}
    E -- 없음 --> S404[404]
    E -- 있음 --> F{실패 원인}
    F -- "리소스의 현재 상태와 충돌" --> S409[409]
    F -- "요청 내용이 규칙 위반" --> S422b[422]
    F -- "외부 서비스 문제" --> S5xx[502 · 503 · 504]
    F -- "우리 버그" --> S500[500]
```

가장 헷갈리는 건 **409 vs 422**다.

- **409 Conflict** — "지금 그 리소스의 *상태*가 이걸 허락하지 않는다." 이미 결제된 주문 결제, 이미 있는 이메일로 가입, 버전 충돌. *다시 조회하면 상황이 달라져 있을 수 있다.*
- **422 Unprocessable Content** — "요청 *내용* 자체가 규칙에 맞지 않는다." 재고보다 많은 수량, 시작일이 종료일보다 늦음. *같은 요청은 몇 번을 보내도 안 된다.*

## 결과

**얻는 것**
- 클라이언트 에러 처리가 하나로 줄어든다: `problem+json`이면 파싱 → `code`로 분기.
- 새 엔드포인트를 누가 만들든(사람이든 에이전트든) **예외만 던지면 형식이 자동으로 맞는다.**
- 4xx와 5xx가 정확히 갈려서 모니터링 경보가 의미를 갖는다.
- 5xx에서 내부 정보가 새지 않는다 — 상세는 `trace_id`로 로그에서 찾는다.

**잃는 것 · 비용**
- 처음 한 번 핸들러 4종과 레지스트리를 만들어야 한다 (100줄 남짓).
- 실패 상황마다 예외 클래스를 만들어야 해서 "그냥 문자열로 던지기"보다 손이 간다.

**새로 생기는 결정**
- `type` URI의 기준 주소를 무엇으로 할지, 실제 문서 페이지를 둘지.
- `title` · `detail`을 지역화(다국어)할지.
- `code` 목록을 클라이언트와 어떻게 공유할지 (OpenAPI · 공유 상수 파일 · 문서).

## 대안과 비교

| 방식 | 모양 | 언제 |
|---|---|---|
| **RFC 9457** (우리 기본) | `type · title · status · detail · instance` + 확장 | 대부분의 REST API |
| **프레임워크 기본** | FastAPI `{"detail": ...}` · Spring `{"timestamp", "status", "error", "path"}` 등 | 프로토타입. 프레임워크마다 다르니 일관성이 없다 |
| **자체 래퍼** | `{"success": false, "error": {"code", "message"}}` | 이미 외부에 배포된 계약이 있을 때. 프로젝트마다 이름이 달라지는 게 단점 |
| **Google AIP-193** | `{"error": {"code": 404, "status": "NOT_FOUND", "message", "details": [{"@type": "...ErrorInfo", "reason", "domain", "metadata"}]}}` | gRPC 중심 · Google 스타일 API. `reason`+`domain` 코드 체계는 훌륭해서 우리도 빌림 |
| **JSON:API** | `{"errors": [{"status", "code", "title", "detail", "source": {"pointer"}}]}` | JSON:API 사양 전체를 쓸 때 |
| **GraphQL** | HTTP 200 + `{"errors": [{"message", "path", "extensions": {"code"}}]}` | GraphQL. HTTP 상태를 쓰지 않으므로 `extensions.code`가 유일한 분기 수단 |

> 🔁 Spring Boot 3부터는 `ProblemDetail` 클래스로 RFC 9457을 기본 지원한다. 반면 FastAPI는 기본 지원이 없어 핸들러를 직접 만든다 (FastAPI 0.166 기준, 2026-12 확인).

> 🟦 **TypeScript(Node) 서버라면**: Fastify · NestJS 모두 전역 에러 핸들러(`setErrorHandler` · `ExceptionFilter`)에서 같은 모양을 만들면 된다. 원칙(도메인 예외 → 핸들러 한 곳)은 같다.

## 우리가 겪은 일

> 🗂️ **우리가 겪은 일** (rag-ingestion spec 053): 엔드포인트마다 `try/except Exception` → 500으로 감싸고 딕셔너리를 그대로 반환했다. `ValueError` 같은 단순 입력 실수도 500이 되어 *사용자 실수와 시스템 장애를 구분할 수 없었다.* 전역 예외 핸들러와 공통 `ErrorResponse`(`status: "error"` · `error_code` · `message`)를 도입하고, 엔드포인트의 catch-all을 걷어냈다.

> 🗂️ **우리가 겪은 일** (rag-ingestion spec 058): 053에서 도메인 예외는 정리했지만, **FastAPI 기본 422(검증 실패)와 Starlette 404 · 405는 여전히 다른 모양**으로 나가고 있었다. `RequestValidationError` · `HTTPException` 핸들러를 추가하고 `VALIDATION_ERROR` · `INVALID_PARAMETER` · `UPSTREAM_ERROR`(502) 코드를 만들어 두 번째로 고쳤다.

**교훈**
1. 에러 형식은 "도메인 예외 핸들러"만으로 끝나지 않는다 — **프레임워크가 스스로 만드는 에러(검증 · 라우팅 · 처리 안 된 예외)까지** 처음부터 막아야 한다. 그래서 규칙에 "핸들러 4종"을 명시했다 (APIERR-007).
2. 자체 래퍼의 `status: "error"`는 HTTP 상태와 중복이고, 필드 이름(`error_code`)은 다음 프로젝트에서 또 달라졌을 것이다. **표준(RFC 9457)을 따르면 이름 고민이 사라진다.**
3. 성공 응답에도 `status: "success"` 래퍼를 둘렀는데, 이것도 HTTP 상태와 중복이라 클라이언트 코드만 한 겹 늘었다 (APIERR-012).

## 용어 정리

| 용어 | 뜻 |
|---|---|
| **Problem Details** | RFC 9457이 정한 HTTP API 에러 응답 형식. `application/problem+json` |
| **RFC 7807** | Problem Details의 첫 판(2016). RFC 9457(2023)이 대체 |
| **확장 필드 (extension member)** | 표준 5필드 외에 API가 추가하는 필드. 우리는 `code` · `errors` · `trace_id` |
| **안정 코드 (stable code)** | 기계가 분기에 쓰는 문자열. 의미가 바뀌지 않음을 약속한 것 |
| **JSON Pointer** | JSON 안의 위치를 가리키는 문법 ([RFC 6901](https://www.rfc-editor.org/rfc/rfc6901)). `#/items/0/quantity` |
| **예외 핸들러 (exception handler)** | 프레임워크가 처리 안 된 예외를 응답으로 바꾸는 지점. FastAPI `@app.exception_handler` |
| **trace_id** | 한 요청을 로그 · 트레이스에서 따라가는 ID. 보통 W3C Trace Context의 trace-id |
| **4xx / 5xx** | 4xx는 클라이언트 쪽 원인(고치면 성공 가능), 5xx는 서버 쪽 원인 |

## 더 읽기

- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457) — 원전. 짧고 예시가 많다. 3장(멤버)과 부록만 읽어도 충분
- [Google AIP-193 — Errors](https://google.aip.dev/193) — 코드(`reason`) 체계 · 메시지 작성 원칙
- [Zalando RESTful API Guidelines — rule 176 "Use problem JSON"](https://opensource.zalando.com/restful-api-guidelines/#176) — 실무 가이드라인에서 RFC 9457을 MUST로 둔 사례
- [FastAPI — Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/) — 핸들러 등록 · `RequestValidationError` 오버라이드
- [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) — 상태 코드 사전

## 내 질문

> 공부하며 떠오른 질문과 답을 여기에 쌓는다. 비어 있는 동안은 아직 "알기"가 아니다.

- Q.
  - A.

## 연결된 설계

- [[clean-architecture]] — "도메인은 HTTP를 모른다"는 계층 규칙의 근거 (APIERR-004)
- [[idempotency-key]] — 재시도 시 409 · 422 응답도 같은 Problem 형식으로
- [[integration-test-real-db]] — 409(중복 · 제약 위반) 매핑은 실제 DB 제약으로 검증해야 믿을 수 있다
