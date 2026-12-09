---
name: api-error-model
description: HTTP API 에러 응답을 RFC 9457 Problem Details(application/problem+json) + 안정 코드(code)로 통일한다. FastAPI 엔드포인트 · 예외 처리 · 입력 검증을 만들거나 고칠 때, 또는 React 클라이언트에서 API 에러를 처리할 때 쓴다.
metadata:
  area: backend
  rule-prefix: APIERR
  status: proposed
---

# api-error-model

모든 HTTP 에러는 **RFC 9457 Problem Details + `code`** 한 가지 모양으로 나간다. 도메인은 예외만 던지고, HTTP 변환은 API 계층의 예외 핸들러 한 곳에서 한다.

## 언제 적용하나

- 새 API 엔드포인트 · 라우터를 만들 때
- 예외 클래스 · 예외 처리 · 입력 검증을 추가하거나 고칠 때
- 클라이언트(React)에서 API 에러를 표시 · 분기할 때
- 리뷰에서 에러 응답 형식이 엔드포인트마다 다를 때

## 규칙

| ID | 강도 | 규칙 |
|---|---|---|
| APIERR-001 | MUST | 모든 에러 응답은 `Content-Type: application/problem+json`이고 `type` · `title` · `status` · `detail` · `code`를 가진다. |
| APIERR-002 | MUST | 본문 `status`는 HTTP 상태 코드와 같다. |
| APIERR-003 | MUST | `code`는 `UPPER_SNAKE_CASE`(≤63자)이며 **에러 코드 레지스트리 한 곳**에 정의한다. 공개한 코드의 의미는 바꾸지 않는다. |
| APIERR-004 | MUST NOT | 도메인 · 애플리케이션 계층에서 `HTTPException`을 던지거나 HTTP 상태 코드를 다루지 않는다. `AppError` 하위 예외를 던진다. |
| APIERR-005 | MUST | 예외 → HTTP 상태 매핑은 API 계층의 예외 핸들러에서만 한다. |
| APIERR-006 | MUST NOT | 엔드포인트에서 `try/except Exception`으로 감싸 직접 에러 응답을 만들지 않는다. |
| APIERR-007 | MUST | 핸들러 4종을 등록한다: `AppError` · `RequestValidationError` · `starlette.exceptions.HTTPException` · `Exception`. |
| APIERR-008 | MUST | 입력 검증 실패는 422 `VALIDATION_FAILED`이며 `errors[]`에 필드별 위치와 사유를 담는다. JSON 파싱 실패만 400 `MALFORMED_REQUEST`. |
| APIERR-009 | MUST NOT | 5xx 응답에 예외 메시지 · 스택 트레이스 · SQL · 내부 경로를 노출하지 않는다. 상세는 `trace_id`와 함께 서버 로그로. |
| APIERR-010 | SHOULD | 모든 에러 응답에 `trace_id`를 넣는다. |
| APIERR-011 | SHOULD | 현재 상태와의 충돌은 409, 요청 내용의 비즈니스 규칙 위반은 422로 구분한다. |
| APIERR-012 | MUST NOT | 성공 응답을 `{"status": "success", "data": ...}` 래퍼로 감싸지 않는다. 리소스를 그대로 반환한다. |
| APIERR-013 | SHOULD | 라우트의 `responses=`에 `ProblemDetail` 모델을 선언해 OpenAPI에 에러 형식이 나타나게 한다. |
| APIERR-014 | MUST | 클라이언트는 `code`로 분기한다. `title` · `detail` 문자열을 비교 · 파싱하지 않는다. |
| APIERR-015 | SHOULD | 외부 의존성 실패는 502(잘못된 응답) · 503(사용 불가) · 504(시간 초과)로 보낸다. 500과 섞지 않는다. |

상태 매핑 기본표와 선택 근거: [references/decision.md](references/decision.md)

## 적용 절차

1. **에러 코드 레지스트리**를 만든다 — `app/core/errors.py` 한 파일에 `AppError` 기반 클래스와 코드별 하위 예외(각각 `code` · `status` · `title`)를 둔다.
2. **도메인 예외는 `AppError`를 상속**한다. 도메인 코드에서는 HTTP 관련 import 없이 `raise OrderNotFound(order_id)`만 한다.
3. **핸들러 4종**을 `app/api/problem.py`에 두고 앱 생성 시 등록한다 (아래 골격).
4. 라우트에 `responses={404: {"model": ProblemDetail}, ...}`를 선언한다.
5. React 클라이언트의 fetch 래퍼에서 `application/problem+json`을 파싱해 `ApiError(code, status, detail, errors)`로 던진다. 화면은 `code` → 메시지 매핑으로 표시한다.
6. [references/checks.md](references/checks.md)의 테스트를 추가한다.

골격 (FastAPI · Pydantic v2):

```python
# app/core/errors.py — 레지스트리 (HTTP import 없음. status는 숫자 메타데이터일 뿐)
class AppError(Exception):
    code = "INTERNAL_ERROR"; status = 500; title = "서버 오류"
    def __init__(self, detail: str | None = None, **ext):
        super().__init__(detail or self.title)
        self.detail = detail or self.title
        self.ext = ext                      # 응답 확장 필드 (예: order_id)

class NotFound(AppError):  status = 404
class Conflict(AppError):  status = 409
class RuleViolation(AppError): status = 422

class OrderNotFound(NotFound):
    code = "ORDER_NOT_FOUND"; title = "주문을 찾을 수 없습니다"
```

```python
# app/api/problem.py — 핸들러 4종
PROBLEM = "application/problem+json"

def problem(request, *, status, code, title, detail, type_=None, **ext):
    body = {"type": type_ or f"{settings.problem_base_uri}/{code.lower().replace('_', '-')}",
            "title": title, "status": status, "detail": detail,
            "instance": request.url.path, "code": code,
            "trace_id": current_trace_id(), **ext}
    return JSONResponse(body, status_code=status, media_type=PROBLEM)

def install(app: FastAPI) -> None:
    @app.exception_handler(AppError)
    async def _app(req, exc: AppError):
        return problem(req, status=exc.status, code=exc.code, title=exc.title,
                       detail=exc.detail, **exc.ext)

    @app.exception_handler(RequestValidationError)
    async def _validation(req, exc):
        if any(e["type"] == "json_invalid" for e in exc.errors()):
            return problem(req, status=400, code="MALFORMED_REQUEST",
                           title="요청 본문을 해석할 수 없습니다", detail="JSON 형식이 올바르지 않습니다.")
        return problem(req, status=422, code="VALIDATION_FAILED", title="입력값이 올바르지 않습니다",
                       detail=f"{len(exc.errors())}개 필드가 올바르지 않습니다.",
                       errors=[to_error_item(e) for e in exc.errors()])

    @app.exception_handler(StarletteHTTPException)   # fastapi.HTTPException 아님 — 라우팅 404/405까지 잡는다
    async def _http(req, exc):
        return problem(req, status=exc.status_code, code=HTTP_CODES.get(exc.status_code, "HTTP_ERROR"),
                       title=HTTPStatus(exc.status_code).phrase, detail=str(exc.detail), type_="about:blank")

    @app.exception_handler(Exception)
    async def _unhandled(req, exc):
        log.exception("unhandled", extra={"trace_id": current_trace_id()})
        return problem(req, status=500, code="INTERNAL_ERROR", title="서버 오류",
                       detail="요청을 처리하지 못했습니다.")   # exc 내용 노출 금지 (APIERR-009)
```

`to_error_item`: Pydantic `loc`이 `("body", "items", 0, "qty")`이면 `{"pointer": "#/items/0/qty", "detail": msg}`, `("query", "limit")`이면 `{"parameter": "limit", "in": "query", "detail": msg}`.

## 하지 말 것

- **`fastapi.HTTPException`에만 핸들러 등록** → 존재하지 않는 경로의 404와 405는 Starlette 예외라 기본 `{"detail": "Not Found"}`로 샌다. `starlette.exceptions.HTTPException`에 등록한다.
- **`RequestValidationError` 핸들러 누락** → FastAPI 기본 422(`{"detail": [...]}`)만 다른 모양으로 남는다. rag-ingestion이 이것 때문에 두 번째 재작업을 했다.
- **서비스에서 `raise HTTPException(404)`** → 도메인이 HTTP에 묶이고, 배치 · 워커에서 같은 서비스를 쓸 때 의미 없는 예외가 된다 (APIERR-004).
- **`status` 필드를 `"error"` 문자열로** → RFC 9457의 `status`는 숫자이며 HTTP 상태와 같아야 한다.
- **`detail`에 `str(exc)`** → 5xx에서 내부 정보가 샌다. 4xx도 `AppError.detail`처럼 의도해서 쓴 문장만 넣는다.
- **`code`를 그때그때 문자열로** (`raise AppError(code="ORDER_NOTFOUND")`) → 오타 · 중복이 생긴다. 레지스트리의 클래스만 던진다.
- **모든 실패를 400으로** → 검증 실패(422) · 충돌(409) · 없음(404)을 클라이언트가 구분할 수 없다.

## 완료 확인

[references/checks.md](references/checks.md)의 다음이 통과해야 끝이다.

- 형식 테스트: `AppError` · 검증 실패 · 깨진 JSON · 없는 경로 · 405 · 처리 안 된 예외 → 모두 `application/problem+json`, `status` = HTTP 상태, `code` 존재
- 노출 테스트: 처리 안 된 예외의 응답에 예외 메시지가 없음
- 계층 검사: 도메인 · 애플리케이션 패키지에 `fastapi` · `starlette` import 없음
- 레지스트리 테스트: `code` 중복 없음 · 형식 `^[A-Z][A-Z0-9_]{0,62}$`

## 참고

- 결정 근거 · 상태 매핑 표 · 벗어나도 되는 경우: [references/decision.md](references/decision.md)
- 규칙별 검증 · 테스트 예시: [references/checks.md](references/checks.md)
- 원전: [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) · [Google AIP-193](https://google.aip.dev/193)
