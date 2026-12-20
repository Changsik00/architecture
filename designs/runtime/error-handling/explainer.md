---
type: explainer
design: error-handling
difficulty: 하
aliases: [에러 처리, 에러 응답, Problem Details]
tags: [architecture, explainer, runtime, errors]
---

# Error Handling (에러 처리)

> **대상**: 바깥에 API 를 내놓는 백엔드를 만드는 개발자 · **원전**: [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) · [OWASP, Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

## 상황

동네 병원 예약 앱의 백엔드를 만든다. 환자는 진료 시간을 골라 예약하고, 예약금을 카드로 낸다. 예약되면 문자를 보낸다. 엔드포인트는 서른 개쯤 된다.

## 문제

석 달 뒤 앱 개발자가 이런 목록을 들고 온다.

1. **에러 응답이 엔드포인트마다 다르다.** 어떤 곳은 `{error: "..."}`, 어떤 곳은 `{success: false, message: "..."}`, 어떤 곳은 200 에 `{code: -1}`. 앱은 엔드포인트마다 실패를 따로 처리한다.
2. **"시간이 이미 찼음"과 "DB 끊김"이 둘 다 500 이다.** 앱은 다시 시도해야 할지, 다른 시간을 고르라고 해야 할지 모른다.
3. **에러 화면에 SQL 이 보였다.** 한 엔드포인트가 예외를 잡지 않았다.
4. **결제사의 영어 에러 문장이 그대로 나간다.** 결제사가 문장을 바꾸자, 문장으로 분기하던 앱이 깨졌다.
5. **문자 업체가 멈추자 예약이 안 된다.** 문자를 못 보내면 예약 전체를 실패시켰다.
6. **결제사가 시간 초과로 답하지 않았을 때 "결제 실패"라고 했다.** 실제로는 결제가 됐고, 환자가 다시 결제했다.

## 고려할 힘

- **클라이언트의 할 일** — 앱은 실패마다 "고친다 / 기다린다 / 포기한다" 중 하나를 골라야 한다. 상태 코드 하나로는 모자란다.
- **보여 줄 것 vs 숨길 것** — 고칠 수 있게 충분히 알려야 하지만, 안쪽 사정은 공격자에게도 보인다.
- **예상한 실패 vs 예상 밖의 실패** — 잔액 부족은 설계에 있는 일이고, DB 끊김은 아니다. 같은 길로 보내면 둘 다 흐려진다.
- **멈출 수 있는 바깥** — 바깥 시스템마다 없으면 안 되는 것과 없어도 되는 것이 다르다.

## 해법

```mermaid
flowchart LR
    C["코어<br/>업무 실패에 이름"] -->|"시간이 참"| H["한 곳<br/>전역 처리기"]
    D["피주도 어댑터<br/>DB · 결제사"] -->|"유일 제약 위반 → 부딪힘<br/>시간 초과 → 결과 모름"| C
    D -->|"그 밖의 고장"| H
    H -->|"RFC 9457 한 모양<br/>종류별 상태 · 에러 코드 · 추적 ID"| APP["앱"]
    H -.->|"상세 · 같은 추적 ID"| LOG["서버 로그"]
```

### 1. 앱이 할 일로 나눈다

실패를 계층(도메인 / 인프라 예외)이 아니라 **앱이 무엇을 해야 하나**로 나눈다 — 입력 잘못(고쳐서 다시) · 없음 · 업무 규칙 거절(상황을 바꿔야) · 지금 상태와 부딪힘(새로 읽고 다시) · 결과 모름(같은 키로 다시) · 바깥이 멈춤(기다렸다 다시) · 고장(우리 잘못). 종류마다 응답 상태를 하나씩 정하면 앱은 상태만 보고도 할 일을 안다. (ERR-001)

### 2. 코어는 업무 실패에 이름을 붙인다

"시간이 참" · "예약금 부족"은 업무 규칙이 거절한 것이니(업무 규칙 거절, 422) 코어가 **이름 붙인 실패**로 알린다. 예외로 하든 결과 값으로 하든 언어에 맞게 고르되, 코어는 그것이 404 인지 422 인지 모른다. DB 끊김 같은 고장은 코어가 잡지 않고 위로 올린다 — 삼키면 성공도 실패도 아닌 채 사라진다. 피주도 어댑터는 기술 에러 가운데 업무 뜻이 있는 것(유일 제약 위반, 시간 초과)만 코어의 말로 바꾼다. (ERR-002 · 004)

### 3. 한 곳에서, 한 모양으로

응답으로 바꾸는 곳은 **전역 처리기 하나**다. 엔드포인트마다 try/catch 로 응답을 만들면 모양이 갈라지고, 하나를 빠뜨리면 SQL 이 나간다. 모양은 표준인 **RFC 9457 Problem Details** — `type` · `title` · `status` · `detail` 에 기계가 가르는 `code` 를 더한다. 입력이 여러 군데 틀렸으면 한 번에 모두 알린다. (ERR-003 · 005)

```json
{
  "type": "/problems/slot-taken",
  "title": "이미 찬 시간",
  "status": 422,
  "detail": "10:30 은 이미 예약됐습니다. 다른 시간을 골라 주세요.",
  "code": "booking.slot-taken",
  "traceId": "4bf92f35..."
}
```

### 4. 에러 코드는 약속이다

앱은 문장이 아니라 `code` 로 분기한다. 그래서 코드는 계약(OpenAPI)에 적고, 한 번 낸 코드의 뜻은 바꾸지 않는다. 새 코드를 더하는 것은 괜찮다 — 앱은 모르는 코드를 상태로 처리한다. 코드는 그 실패를 내는 모듈이 갖는다. 공용 목록 하나에 모으면 모든 모듈이 그 파일에 기댄다. (ERR-006 · 007)

### 5. 숨기고, 추적 ID 로 잇는다

스택 · SQL · 파일 경로 · 결제사의 원문 문장 · 다른 고객사가 있다는 사실은 응답에 싣지 않는다. 고장이면 "잠시 뒤 다시 시도해 주세요"와 **추적 ID** 만 준다. 같은 추적 ID 로 서버 로그에서 상세를 찾는다. (ERR-008 · 009)

### 6. 바깥이 멈춰도 계속되는 것을 정한다

바깥 의존마다 **꼭 필요 / 없어도 됨**을 적는다. 문자는 없어도 되니, 문자 업체가 멈춰도 예약은 성공하고 문자는 아웃박스로 나중에 보낸다. 결제사는 꼭 필요하니 멈추면 "바깥이 멈춤"(503)으로 답하고 언제 다시 할지 알린다. 회로 차단기는 부르는 양이 많은 동기 의존에만 둔다. (ERR-010 · 011)

결제사가 시간 안에 답하지 않았으면 실패가 아니라 **결과 모름**이다. "받았고 확인 중"과 확인할 곳을 주고, 마무리는 멱등 설계의 마무리 작업이 한다. (ERR-012)

### 7. 메시지도 같은 종류로

환불 메시지가 "이미 환불됨"으로 거절됐다면 다섯 번 다시 해도 같다. 다시 해도 같은 실패는 바로 실패함에 넣고, 바깥이 멈춤 · 고장만 다시 시도한다. (ERR-013)

## 결과

**얻는 것**
- 엔드포인트를 더해도 에러 처리 코드를 다시 쓰지 않는다 ([SCN-ERR-01](references/scenarios.md)).
- 문자 업체가 멈춰도 예약은 된다 ([SCN-ERR-02](references/scenarios.md)).
- 시간 초과에 "실패"라고 해서 두 번 결제되는 일이 없다 ([SCN-ERR-03](references/scenarios.md)).

**잃는 것**
- 업무 실패마다 이름과 코드를 만들어야 한다.
- 바깥 의존마다 구분을 적어야 한다.
- 에러 코드를 계약으로 관리해야 한다.

**새로 생기는 결정**
- 입력을 어디서 막나 (→ [[input-validation]])
- 인증 · 권한 실패의 판단 (→ `authentication` · 인가는 Phase 6)
- 추적 ID 를 만드는 법과 로그 도구 (→ Phase 7)

## 대안과 비교

| 방식 | 핵심 | 언제 |
|---|---|---|
| 상태 코드만 | 본문은 자유 | 고르지 않음 — 같은 400 안에서 할 일을 못 가린다 |
| **앱이 할 일로 나누고 한 곳에서 RFC 9457** | 표준 모양 + 에러 코드 | 기본값 |
| 자체 형식 | `{error:{code,message}}` | 이미 그 형식을 쓰는 API 에 붙일 때 |
| 성공 · 실패 한 봉투, 늘 200 | `{success,data,error}` | 고르지 않음 — 지표와 앞단 장비가 실패를 못 본다 |

Google 은 기계용 식별자 없이 문장만 있으면 문장을 고치는 것도 깨지는 변경이 된다고 한다. Azure 는 같은 조건에서 다른 코드가 나오는 것을 깨지는 변경으로 본다.

## 내 프로젝트에선

> 🗂️ **내 프로젝트에선** (rag-ingestion, 스펙 053 → 058): 응답 DTO · 공통 응답 형식 · 전역 예외 처리 · 에러 코드 · 입력 검증을 여섯 spec 에 걸쳐 차례로 고쳤다. 엔드포인트를 몇십 개 만든 뒤에 모양을 정해서 모두 다시 손댔다. 여기서는 첫 엔드포인트 전에 모양 하나와 바꾸는 곳 하나를 정한다(ERR-003 · 005).

## 용어 정리

> 정본은 [용어집](../../../glossary.md)이다.

| 용어 | 정의 |
|---|---|
| 업무 실패 | 업무 규칙이 거절한 실패. 잔액 부족 · 시간 겹침처럼 예상한 일이다 |
| 고장 | 예상 밖의 실패. DB 끊김 · 프로그램 버그처럼 다시 해도 소용없을 수 있다 |
| 결과 모름 | 바깥 시스템을 불렀는데 답이 없어 됐는지 모르는 상태. 실패가 아니다 |
| 에러 코드 (Error Code) | 에러 응답에 싣는, 기계가 가르는 구체 사유. 사람이 읽는 문장과 따로 둔다 |
| 추적 ID (Trace ID) | 요청 하나에 붙여 응답과 로그를 잇는 값 |
| Problem Details | HTTP API 의 에러 본문 표준 모양 — `type` · `title` · `status` · `detail` · `instance` |
| 회로 차단기 (Circuit Breaker) | 바깥 호출의 실패가 쌓이면 잠시 부르지 않고 바로 실패시키는 장치 |

## 더 읽기

- [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) — 표준 칸과 확장, 보안 고려
- [Google AIP-193, Errors](https://google.aip.dev/193) — 기계용 식별자와 사람용 문장 나누기
- [Microsoft Azure REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md) — 에러 코드는 계약, 깨지는 변경
- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/#176) — 모든 4xx · 5xx 에 problem JSON, 스택 금지
- [OWASP, Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — 전역 처리기, 숨길 것
- [Wlaschin, Against Railway-Oriented Programming](https://fsharpforfunandprofit.com/posts/against-railway-oriented-programming/) — 도메인 에러 · 패닉 · 인프라 에러
- [Fowler, Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html) — 끊겼을 때 무엇을 할지

## 내 질문

_아직 없음 — 직접 읽으며 채운다. 이 절이 채워지기 전까지 이 문서는 에이전트 초안이다._

## 연결된 설계

- [[hexagonal-architecture]] — 코어는 바깥 형식을 모른다, 주도 어댑터가 바꾼다
- [[idempotency]] — 결과 모름, 처리 중 답, 다시 시도
- [[transactional-outbox]] — 없어도 되는 의존은 나중에, 끝내 실패한 메시지
- [[multi-tenancy]] — 남의 것은 없는 것과 같은 답
- [[modular-monolith]] — 에러 코드의 주인, 공용 폴더에 모으지 않기
- [[input-validation]] — 입력을 어느 겹에서 막나
