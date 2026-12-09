---
type: checks
design: api-error-model
tags: [architecture, checks, backend, api, error-handling]
---

# api-error-model — 검증

| 규칙 ID | 검증 수단 | 어디서 |
|---|---|---|
| APIERR-001 | 형식 테스트: 에러 6종 → `application/problem+json` + 필수 필드 | pytest (`TestClient`) |
| APIERR-002 | 형식 테스트: `body["status"] == response.status_code` | pytest |
| APIERR-003 | 레지스트리 테스트: `AppError` 하위 클래스 전체 순회 → `code` 형식 · 중복 없음 | pytest |
| APIERR-004 | 계층 검사: `app/domain` · `app/application`에서 `fastapi` · `starlette` import 금지 | import-linter (CI) |
| APIERR-005 | 리뷰: `HTTPException` 사용처가 `app/api` 밖에 없음 | 리뷰 · grep |
| APIERR-006 | 정적 검사: `app/api` 안 `except Exception` 금지 | grep (CI) · 리뷰 |
| APIERR-007 | 형식 테스트: 없는 경로(404) · 잘못된 메서드(405) · 처리 안 된 예외(500) 포함 | pytest |
| APIERR-008 | 검증 테스트: 422 + `errors[].pointer` / 깨진 JSON → 400 | pytest |
| APIERR-009 | 노출 테스트: 처리 안 된 예외 메시지가 응답 본문에 없음 | pytest |
| APIERR-010 | 형식 테스트: `trace_id` 존재 | pytest |
| APIERR-011 | 리뷰 체크리스트 | 리뷰 |
| APIERR-012 | 리뷰 · OpenAPI 스냅샷: 성공 스키마 최상위에 `status`/`data` 래퍼 없음 | 리뷰 |
| APIERR-013 | OpenAPI 테스트: 모든 라우트에 4xx 응답 스키마 선언 | pytest (경고 수준부터) |
| APIERR-014 | 리뷰 · grep: 프론트엔드에서 `.detail`/`.title` 문자열 비교 없음 | 리뷰 · grep |
| APIERR-015 | 리뷰 체크리스트 + 외부 클라이언트 예외 → `Upstream*` 매핑 단위 테스트 | 리뷰 · pytest |

## 테스트 예시

pytest · FastAPI `TestClient` 기준. `create_app()`이 핸들러를 설치한 앱을 돌려준다고 가정한다.

```python
# tests/api/test_problem_format.py
import re
import pytest
from fastapi import APIRouter
from fastapi.testclient import TestClient

from app.main import create_app
from app.core.errors import AppError, OrderNotFound

PROBLEM = "application/problem+json"
REQUIRED = {"type", "title", "status", "detail", "code", "instance", "trace_id"}


@pytest.fixture
def client():
    app = create_app()
    probe = APIRouter()

    @probe.get("/_probe/not-found")
    def _nf():
        raise OrderNotFound("주문 ord_1이 없습니다.", order_id="ord_1")

    @probe.get("/_probe/boom")
    def _boom():
        raise RuntimeError("password=secret at /srv/app/db.py")

    @probe.post("/_probe/items")
    def _items(body: dict[str, int]):
        return body

    app.include_router(probe)
    return TestClient(app, raise_server_exceptions=False)


def assert_problem(r, status, code):
    assert r.headers["content-type"].startswith(PROBLEM)          # APIERR-001
    body = r.json()
    assert REQUIRED <= body.keys()                                 # APIERR-001 · 010
    assert body["status"] == r.status_code == status               # APIERR-002
    assert body["code"] == code
    return body


def test_app_error(client):
    body = assert_problem(client.get("/_probe/not-found"), 404, "ORDER_NOT_FOUND")
    assert body["order_id"] == "ord_1"


def test_unknown_route_is_problem(client):                          # APIERR-007
    assert_problem(client.get("/no-such-path"), 404, "NOT_FOUND")


def test_method_not_allowed_is_problem(client):                     # APIERR-007
    assert_problem(client.delete("/_probe/not-found"), 405, "METHOD_NOT_ALLOWED")


def test_validation_failed(client):                                 # APIERR-008
    body = assert_problem(client.post("/_probe/items", json={"a": "x"}), 422, "VALIDATION_FAILED")
    assert body["errors"][0]["pointer"] == "#/a"


def test_malformed_json(client):                                    # APIERR-008
    r = client.post("/_probe/items", content=b"{bad", headers={"content-type": "application/json"})
    assert_problem(r, 400, "MALFORMED_REQUEST")


def test_unhandled_does_not_leak(client):                           # APIERR-009
    r = client.get("/_probe/boom")
    assert_problem(r, 500, "INTERNAL_ERROR")
    assert "secret" not in r.text and "/srv/app" not in r.text


def _all_subclasses(cls):
    for sub in cls.__subclasses__():
        yield sub
        yield from _all_subclasses(sub)


def test_code_registry():                                           # APIERR-003
    codes = [c.code for c in _all_subclasses(AppError) if "code" in c.__dict__]
    assert len(codes) == len(set(codes)), "중복 code"
    assert all(re.fullmatch(r"[A-Z][A-Z0-9_]{0,62}", c) for c in codes)
```

> ⚠️ `TestClient(app, raise_server_exceptions=False)`가 없으면 처리 안 된 예외가 테스트에서 그대로 다시 던져져 500 응답을 검사할 수 없다.

계층 검사 (import-linter, `pyproject.toml`):

```toml
[tool.importlinter]
root_package = "app"

[[tool.importlinter.contracts]]
name = "도메인 · 애플리케이션은 웹 프레임워크를 모른다 (APIERR-004)"
type = "forbidden"
source_modules = ["app.domain", "app.application"]
forbidden_modules = ["fastapi", "starlette"]
```

엔드포인트 catch-all 검사 (APIERR-006, CI 한 줄):

```bash
! grep -rnE "except (Exception|BaseException)\b|except:" app/api/ --include='*.py'
```

## 리뷰 체크리스트

- [ ] 새 실패 상황마다 레지스트리에 **새 예외 클래스**를 추가했나? (문자열 `code` 직접 사용 금지)
- [ ] 409 / 422 구분이 맞나? — "다시 조회하면 결과가 달라질 수 있는 *상태* 충돌"이면 409, "*요청 내용*이 규칙 위반"이면 422 (APIERR-011)
- [ ] 외부 호출(LLM · 결제 · HTTP 클라이언트) 실패가 500이 아니라 502 / 503 / 504로 나가나? (APIERR-015)
- [ ] 4xx `detail`이 사용자에게 보여도 되는 문장인가? 내부 ID · 쿼리가 섞이지 않았나?
- [ ] 성공 응답이 래퍼 없이 리소스 그대로인가? (APIERR-012)
- [ ] 프론트엔드는 `code` → 메시지 매핑으로 표시하나? `detail` 문자열 비교가 없나? (APIERR-014)
- [ ] 기존에 공개한 `code`의 의미를 바꾸지 않았나? 바꿔야 하면 새 코드를 만든다 (APIERR-003)
