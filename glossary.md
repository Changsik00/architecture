---
type: glossary
tags: [architecture, glossary]
---

# 용어집

이 저장소에서 쓰는 용어의 **단일 정본**. 다른 문서의 정의가 여기와 다르면 여기를 따른다. 실제로 쓴 용어만 넣는다.

> 순서: 한글 가나다 → 영문 알파벳. 원전이 없는 우리 말은 `우리 용어` 라고 적는다.

| 용어 | 뜻 (한 줄) | 원전 | 설계 |
|---|---|---|---|
| 값 객체 (Value Object) | 금액 · 이메일 · 기간처럼 값으로 같은지 가리고, 만들 때 스스로 지키는 작은 타입 | [Fowler 2016](https://martinfowler.com/bliki/ValueObject.html) | [[input-validation]] |
| 강도 | 규칙을 얼마나 꼭 지켜야 하는지 — `MUST` · `MUST NOT` · `SHOULD` · `SHOULD NOT` · `MAY` | [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) (1997) | [규약](./CONVENTIONS.md) |
| 결과 모름 | 바깥 시스템을 불렀는데 답이 없어 됐는지 모르는 상태. 실패가 아니다 | [Stripe](https://docs.stripe.com/error-handling) | [[idempotency]] · [[error-handling]] |
| 계약 먼저 (Design-first) | API 계약을 구현보다 먼저 써서 정본으로 두고, 구현이 그것을 따르게 하는 방식 | [OpenAPI Initiative](https://learn.openapis.org/best-practices.html) | [[input-validation]] |
| 고객사 (Tenant) | 서비스를 함께 쓰는 회사 하나. 테넌트라고도 한다 | [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models) | [[multi-tenancy]] |
| 고장 | 예상 밖의 실패. DB 끊김 · 프로그램 버그처럼 다시 해도 소용없을 수 있다 | [Wlaschin](https://fsharpforfunandprofit.com/posts/against-railway-oriented-programming/) 의 panic | [[error-handling]] |
| 공개 진입점 | 다른 모듈이 불러도 되는 함수와 그 입출력 타입, 내보내는 이벤트, 그리고 받아 주는 나중에 할 일 | [Spring Modulith](https://docs.spring.io/spring-modulith/reference/fundamentals.html) 의 API | [[modular-monolith]] |
| 규칙 ID | 규칙 하나를 가리키는 바뀌지 않는 이름 (`HEX-001`). 순서나 중요도를 뜻하지 않는다 | 우리 용어 | [규약](./CONVENTIONS.md) |
| 기준선 (Baseline) | 검사를 켜는 날 이미 어기고 있던 곳의 목록 | [dependency-cruiser](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md) 의 baseline | [[architecture-tests]] |
| 끼워 넣기 (Mass Assignment) | 요청을 객체에 바로 묶을 때, 클라이언트가 바꾸면 안 되는 칸을 함께 보내 바꾸는 일 | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) | [[input-validation]] |
| 나중에 할 일 | 응답한 뒤 처리해도 되는 일을 받는 곳 하나에 맡기는 메시지 | 우리 용어 | [[transactional-outbox]] |
| 낙관적 잠금 (Optimistic Lock) | 잠그지 않고 고치되, 저장할 때 그새 남이 바꿨으면 거절하는 방법 | [Fowler 2003](https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html) | [[data-persistence]] |
| 다중 요소 인증 (MFA) | 비밀번호 같은 아는 것에 더해 기기 · 생체처럼 다른 종류의 증명을 함께 요구하는 로그인 | [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) | [[authentication]] |
| 대조 | 설계안을 규칙 표와 시나리오에 하나씩 맞춰 보고 예 / 아니오로 판정하는 일 | 우리 용어 | [규약](./CONVENTIONS.md) |
| 로그인 서비스 (Identity Provider) | OIDC 같은 표준으로 사람의 로그인을 맡아 주는 바깥 서비스 | [OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html) 의 OpenID Provider | [[authentication]] |
| 마무리 작업 | 기한이 지난 대기를 찾아 결과를 확인하고 확정하거나 되돌리는 정해진 작업 | 우리 용어 | [[idempotency]] |
| 마이그레이션 (Migration) | DB 의 테이블 모양을 바꾸는 순서를 파일로 남긴 것 | 우리 용어 | [[data-persistence]] |
| 마이크로서비스 (Microservices) | 업무마다 따로 배포하고 데이터도 따로 갖는 서비스 여러 개로 나눈 구조 | [Fowler 2015](https://martinfowler.com/bliki/MicroservicePremium.html) | [[modular-monolith]] (대안) |
| 멀티테넌시 (Multi-Tenancy) | 서비스 하나를 여러 고객사가 함께 쓰되 데이터는 서로 보이지 않게 하는 방식 | [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models) | [[multi-tenancy]] |
| 멱등 (Idempotent) | 여러 번 해도 한 번 한 것과 결과가 같은 성질 | [Stripe](https://stripe.com/blog/idempotency) | [[idempotency]] |
| 멱등 키 (Idempotency Key) | 클라이언트가 요청마다 만들고, 다시 시도할 때 그대로 보내는 값 | [IETF 초안](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) | [[idempotency]] |
| 모노레포 (Monorepo) | 관계가 정해진 여러 앱과 패키지를 담은 저장소 하나 | [monorepo.tools](https://monorepo.tools/) | [[monorepo]] |
| 모놀리스 (Monolith) | 전체를 하나로 배포하는 서비스. 안이 나뉘어 있는지와는 상관없다 | [Fowler 2015](https://martinfowler.com/bliki/MonolithFirst.html) | [[modular-monolith]] |
| 모듈 (Module) | 업무 하나를 맡은 최상위 폴더 | [Grzybek 2019](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer) | [[modular-monolith]] |
| 모듈러 모놀리스 (Modular Monolith) | 배포는 하나로 두고 안을 업무별 모듈로 나눈 구조 | [Grzybek 2019](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer) | [[modular-monolith]] |
| 바운디드 컨텍스트 (Bounded Context) | 같은 낱말이 같은 뜻으로 통하는 범위. 모듈 경계를 긋는 기준이 된다 | [Fowler 2014](https://martinfowler.com/bliki/BoundedContext.html) (DDD) | [[modular-monolith]] |
| 버티컬 슬라이스 (Vertical Slice) | 층으로 나누지 않고 요청 하나의 앞단부터 뒷단까지를 한 덩어리로 묶는 구조 | [Bogard 2018](https://www.jimmybogard.com/vertical-slice-architecture/) | [[hexagonal-architecture]] (대안) |
| 변경 시나리오 | 요구나 환경이 바뀌는 상황을 던져, 설계가 의도한 만큼만 바뀌는지 보는 검증 | [ATAM](https://en.wikipedia.org/wiki/Architecture_tradeoff_analysis_method) 을 줄인 것 | [규약](./CONVENTIONS.md) |
| 보상 (Compensating Transaction) | 앞에서 한 일을 되돌리는 새 일. 취소 · 환불처럼 앞의 기록을 지우지 않고 더한다 | [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction) | [[idempotency]] |
| 블라인드 검증 | 정답표를 먼저 커밋하고, 그것을 모르는 에이전트에게 설계를 써 보게 하는 검증 | 우리 용어 | [규약](./CONVENTIONS.md) |
| 비관적 잠금 (Pessimistic Lock) | 고치기 전에 먼저 잠가 남이 기다리게 하는 방법 | [Fowler 2003](https://martinfowler.com/eaaCatalog/pessimisticOfflineLock.html) | [[data-persistence]] |
| 선언 목록형 | 프로젝트 `AGENTS.md` 에 규칙을 복사하지 않고 어느 설계를 쓰는지만 적는 방식 | 우리 용어 | [ADR-003](./docs/decisions/ADR-003-agent-facing-format.md) |
| 세션 (Session) | 로그인한 뒤 서버가 들고 있는 상태. 클라이언트는 그것을 가리키는 뜻 없는 ID 만 갖는다 | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) | [[authentication]] |
| 시끄러운 이웃 (Noisy Neighbor) | 자원을 함께 쓰는 고객사 하나가 다른 고객사를 느리게 하는 문제 | [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor) | [[multi-tenancy]] |
| 실패함 (Dead Letter Queue) | 정한 만큼 실패한 메시지를 버리지 않고 모아 두는 곳 | 우리 용어 | [[transactional-outbox]] |
| 아웃박스 (Transactional Outbox) | 보낼 이벤트와 나중에 할 일을 업무 데이터와 같은 트랜잭션에 적어 두는 표. 따로 도는 전달기가 읽어 보낸다 | [microservices.io](https://microservices.io/patterns/data/transactional-outbox.html) | [[transactional-outbox]] |
| 아키텍처 테스트 (Architecture Test) | 구조 규칙을 어긴 코드를 테스트처럼 자동으로 찾아내는 검사 | [ArchUnit](https://www.archunit.org/userguide/html/000_Index.html) | [[architecture-tests]] |
| 애플리케이션 층 | 코어에서 유스케이스를 조율하고 포트를 가진 층. 도메인을 부르지만 바깥 기술은 모른다 | [Palermo 2008](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/) | [[hexagonal-architecture]] |
| 앱 (Application) | 따로 빌드되어 실행되는 것 | [Turborepo](https://turborepo.dev/docs/core-concepts/package-types) 의 Application Package | [[monorepo]] |
| 어니언 아키텍처 (Onion Architecture) | 도메인 모델을 중심에 두고 바깥 층이 안쪽 층에만 의존하는 구조. 헥사고날과 같은 계열 | [Palermo 2008](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/) | [[hexagonal-architecture]] (같은 계열) |
| 어댑터 (Adapter) | 포트를 특정 바깥 기술의 신호로 바꾸는 구현 | [Cockburn 2005](https://alistair.cockburn.us/hexagonal-architecture/) | [[hexagonal-architecture]] |
| 업무 불변식 | 다른 값이나 지금 상태를 봐야 아는, 늘 지켜야 하는 업무 규칙. 시작 < 끝 · 정원 | 우리 용어 | [[input-validation]] |
| 업무 실패 | 업무 규칙이 거절한 실패. 잔액 부족 · 시간 겹침처럼 예상한 일이다 | [Wlaschin](https://fsharpforfunandprofit.com/posts/against-railway-oriented-programming/) 의 domain error | [[error-handling]] |
| 에러 코드 (Error Code) | 에러 응답에 싣는, 기계가 가르는 구체 사유. 사람이 읽는 문장과 따로 둔다 | [Google AIP-193](https://google.aip.dev/193) 의 reason | [[error-handling]] |
| 의존성 역전 (Dependency Inversion) | 상위 정책이 하위 구현에 의존하지 않고, 둘 다 추상(포트)에 의존하게 하는 것 | Robert C. Martin 1996 | [[hexagonal-architecture]] |
| 전달기 (Message Relay) | 아웃박스를 읽어 받는 쪽에 넘기는, 요청 처리와 따로 도는 프로세스 | [microservices.io](https://microservices.io/patterns/data/transactional-outbox.html) | [[transactional-outbox]] |
| 정본 | 같은 사실이 여러 곳에 보일 때 맞는 것으로 치는 한 곳 | 우리 용어 | [규약](./CONVENTIONS.md) |
| 조건부 갱신 (Conditional Update) | 조건을 만족할 때만 바꾸는 저장. "남아 있을 때만 하나 줄인다" | 우리 용어 | [[data-persistence]] |
| 조립 (Composition Root) | 어댑터를 만들어 포트에 꽂는, 코어 바깥의 한 곳 | [Seemann 2011](https://blog.ploeh.dk/2011/07/28/CompositionRoot/) | [[hexagonal-architecture]] |
| 주도 / 피주도 (Driving / Driven) | 대화를 시작하는 쪽이 바깥이면 주도, 코어면 피주도 (원전의 primary / secondary) | [Cockburn 2005](https://alistair.cockburn.us/hexagonal-architecture/) | [[hexagonal-architecture]] |
| 주체 (Principal) | 인증으로 확인된 "누구" — 사용자나 기계의 ID · 고객사 · 역할 · 로그인 수단 | [Spring Security](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html) 의 principal | [[authentication]] |
| 추적 ID (Trace ID) | 요청 하나에 붙여 응답과 로그를 잇는 값 | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) | [[error-handling]] |
| 코어 (Core) | 바깥 기술을 모르는 안쪽 — 도메인 + 애플리케이션 | [Cockburn 2005](https://alistair.cockburn.us/hexagonal-architecture/) 의 "안쪽" | [[hexagonal-architecture]] |
| 클린 아키텍처 (Clean Architecture) | 소스 의존은 안쪽으로만 향한다는 규칙으로 헥사고날 · 어니언을 묶은 구조. 원 4개는 예시일 뿐이다 | [Martin 2012](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) | [[hexagonal-architecture]] (같은 계열) |
| 킥오프 시트 | 새 프로젝트에서 반복되는 결정을 순서대로 정해 `AGENTS.md` 를 만드는 문서 | 우리 용어 | [시트](./kickoff/sheet.md) |
| 트랜잭션 (Transaction) | 여러 저장을 하나로 묶어, 다 되거나 다 안 되게 하는 단위 | [PostgreSQL](https://www.postgresql.org/docs/current/tutorial-transactions.html) | [[data-persistence]] |
| 패키지 (Package) | 앱들이 함께 쓰는 코드. 혼자 실행되지 않는다 | [Turborepo](https://turborepo.dev/docs/core-concepts/package-types) 의 Library Package | [[monorepo]] |
| 패턴 언어 (Pattern Language) | 해법을 상황 → 문제 → 고려할 힘 → 해법 → 결과 순서로 쓰고 서로 잇는 글쓰기 형식 | Christopher Alexander 1977 · [microservices.io](https://microservices.io/patterns/) | [규약](./CONVENTIONS.md) |
| 포트 (Port) | 코어가 정의하는, 목적이 있는 대화 하나의 인터페이스 | [Cockburn 2005](https://alistair.cockburn.us/hexagonal-architecture/) | [[hexagonal-architecture]] |
| 폴리레포 (Polyrepo) | 앱마다 저장소를 따로 두는 방식. 멀티레포라고도 한다 | [monorepo.tools](https://monorepo.tools/) | [[monorepo]] (대안) |
| 한 번 이상 전달 (At-least-once Delivery) | 메시지를 잃지 않는 대신 같은 메시지가 두 번 이상 갈 수 있는 전달 방식 | [microservices.io](https://microservices.io/patterns/communication-style/idempotent-consumer.html) | [[transactional-outbox]] |
| 행 수준 보안 (Row Level Security) | DB 가 정해 둔 조건에 맞는 행만 보이고 고칠 수 있게 하는 기능 | [PostgreSQL](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) | [[multi-tenancy]] |
| 허용 목록 (Allowlist) | 받아도 되는 것만 적고 나머지는 모두 거절하는 방식. 막을 것을 적는 차단 목록의 반대 | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) | [[input-validation]] |
| 헥사고날 아키텍처 (Hexagonal Architecture) | 코어를 포트 뒤에 두고 어댑터에서 코어 쪽으로만 의존하게 하는 구조. 포트와 어댑터(Ports and Adapters)라고도 한다 | [Cockburn 2005](https://alistair.cockburn.us/hexagonal-architecture/) | [[hexagonal-architecture]] |
| 확인 방법 | 규칙을 지켰는지 예 / 아니오로 답하는 질문. 규칙과 같은 행에 둔다 | 우리 용어 | [규약](./CONVENTIONS.md) |
| 회로 차단기 (Circuit Breaker) | 바깥 호출의 실패가 쌓이면 잠시 부르지 않고 바로 실패시키는 장치 | [Fowler 2014](https://martinfowler.com/bliki/CircuitBreaker.html) | [[error-handling]] |
| `AGENTS.md` | 에이전트가 프로젝트에서 항상 읽는 지침 파일의 공개 형식 | [agents.md](https://agents.md/) | [ADR-003](./docs/decisions/ADR-003-agent-facing-format.md) |
| ADR (Architecture Decision Record) | 결정 하나와 그 배경 · 결과를 남기는 짧은 문서 | [Nygard 2011](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) | [ADR 목록](./index.md) |
| Agent Skills | 에이전트가 필요할 때 꺼내 읽는 지식 폴더의 공개 형식. `SKILL.md` 가 입구다 | [agentskills.io](https://agentskills.io/) | [ADR-001](./docs/decisions/ADR-001-design-unit.md) |
| API 계약 | 앱끼리 주고받는 요청과 응답의 모양 | `우리 용어` | [[monorepo]] |
| BFF (Backend for Frontend) | 화면 앱 대신 서버가 로그인 서비스의 토큰을 쥐고, 브라우저에는 세션 쿠키만 주는 방식 | [OAuth 브라우저 앱 BCP](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps) | [[authentication]] |
| Diátaxis | 문서를 쓰임새에 따라 나눠 섞지 않는 문서 작성 방식. 설계 하나를 파일 3개로 나눈 근거다 | [diataxis.fr](https://diataxis.fr/) | [ADR-001](./docs/decisions/ADR-001-design-unit.md) |
| Fitness Function (적합도 함수) | 아키텍처 규칙이 계속 지켜지는지 자동으로 확인하는 검사. 규칙 표의 `자동화:` 가 가리킨다 | Building Evolutionary Architectures · [Thoughtworks](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function) | [[architecture-tests]] · [ADR-002](./docs/decisions/ADR-002-md-verification.md) |
| Problem Details | HTTP API 의 에러 본문 표준 모양 — `type` · `title` · `status` · `detail` · `instance` | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) (2023) | [[error-handling]] |
| Unit of Work | 업무 트랜잭션 하나에서 바뀐 것을 모아 한 번에 저장하거나 되돌리는 패턴 | [Fowler 2003](https://martinfowler.com/eaaCatalog/unitOfWork.html) | [[hexagonal-architecture]] |
| UUIDv7 | 앞부분이 만든 시각, 뒷부분이 무작위 값인 표준 식별자. 시간순으로 늘어선다 | [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html) (2024) | [[data-persistence]] |
