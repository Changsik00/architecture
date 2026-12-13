---
type: explainer
design: multi-tenancy
difficulty: 중
aliases: [멀티테넌시, 멀티테넌트, 고객사별 격리]
tags: [architecture, explainer, data, multi-tenancy, isolation]
---

# Multi-Tenancy (멀티테넌시)

> **대상**: 여러 회사가 쓰는 서비스(B2B · SaaS)를 만드는 개발자 · **원전**: [Microsoft, Tenancy models](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models) · [AWS, Silo, pool, bridge](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html) · [OWASP, Multi-Tenant Security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## 상황

학원 관리 서비스를 만든다. 학원 여러 곳이 가입해 각자 학생과 수업을 관리한다. 가입한 학원 하나하나를 **고객사**(테넌트)라고 부른다. A 학원 선생님은 B 학원의 학생을 볼 수 없어야 한다.

## 문제

처음에는 조회마다 "우리 학원 것만"이라는 조건을 붙이면 될 것 같다. 1년 뒤 이런 일이 생긴다.

1. **급히 만든 목록 화면 하나에서 조건을 빠뜨렸다.** A 학원 선생님이 모든 학원의 학생 명단을 봤다. 사과 메일을 보내고, 몇 곳은 해지했다.
2. **주소의 학원 번호를 바꿨더니 남의 학원이 보였다.** 서버가 요청에 담긴 학원 번호를 그대로 믿었다.
3. **"이미 가입된 이메일입니다".** 이메일을 서비스 전체에서 유일하게 했더니, B 학원에 그 사람이 다닌다는 것이 A 학원에 드러났다.
4. **큰 학원 하나가 시험 기간마다 모두를 느리게 한다.** 그 학원만 따로 떼고 싶은데 누가 얼마나 쓰는지 모르고, 떼는 방법도 없다.
5. **해지한 학원이 데이터를 지워 달라고 한다.** 어느 테이블에 그 학원 데이터가 있는지 아무도 모른다.

## 고려할 힘

- **함께 쓰기 vs 따로 두기** — 함께 쓰면 싸고 운영이 한 벌이지만, 실수 하나가 모든 고객사를 드러낸다. 따로 두면 안전하지만 고객사 수만큼 비용이 는다.
- **사람의 기억 vs 구조** — 조건을 붙이는 것을 사람이 기억하면 언젠가 빠진다.
- **지금 하나 vs 나중에 여럿** — 고객사가 하나일 때 미리 나누면 번거롭고, 안 나누면 둘째가 올 때 모든 것을 고친다.
- **운영자의 눈 vs 고객사의 벽** — 운영 화면은 모든 고객사를 봐야 하는데, 그 길이 곧 가장 큰 구멍이 된다.

## 해법

```mermaid
flowchart LR
    R["요청"] --> A["받는 곳<br/>로그인 정보로 고객사를 정한다<br/>모르면 실패"]
    A --> C["코어<br/>받은 고객사를 쓴다"]
    C --> S["저장소 구현<br/>① 고객사 조건을 붙인다"]
    S --> DB[("DB 하나<br/>모든 테이블에 고객사 칸<br/>② DB 가 한 번 더 거른다")]
    OP["운영 화면<br/>따로 떼어 둔 진입점<br/>본 것을 기록"] -.->|"고객사를 가로지르는 조회"| DB
```

### 1. 같은 테이블에, 고객사 칸을 둔다

나누는 방법은 셋이다. 고객사마다 DB 를 따로 두거나(silo), 함께 쓰는 테이블에 고객사 칸을 두거나(pool), 둘을 섞는다(bridge). 고객사마다 DB 를 두면 100곳이면 비용도 100배이고 테이블을 바꿀 때도 100번 돌린다. 그래서 **함께 쓰고, 모든 테이블에 고객사 칸**을 둔다. (TENANT-001)

칸은 **모든** 테이블에 둔다. "수업에 학원이 있으니 출석에는 없어도 된다"고 하면, 출석을 조회할 때마다 수업과 이어야 하고 한 번은 빠뜨린다. 지울 때도 빠뜨린다.

### 2. 고객사는 서버가 정한다

어느 고객사의 요청인지는 **서버가 확인한 로그인 정보**에서 정한다. 주소나 요청 본문의 학원 번호는 "어느 학원을 보려는지" 고르는 데만 쓰고, 그 사람이 정말 그 학원에 속하는지 확인한다. 한 선생님이 두 학원에서 가르칠 수도 있기 때문이다. 고객사를 정하지 못하면 **실패**한다 — "그럼 다 보여 주자"로 넘어가는 순간이 가장 큰 사고다. (TENANT-002 · 003)

### 3. 두 겹으로 거른다

| 겹 | 하는 일 | 빠뜨리면 |
|---|---|---|
| ① 저장소 구현 | 모든 조회에 고객사 조건을 붙인다. 고객사가 없으면 저장소를 쓸 수 없다 | ② 가 막는다 |
| ② DB | 정해 둔 고객사의 행만 보여 준다 (행 수준 보안) | ① 이 막는다 |

DB 가 거르는 기능이 없으면, 두 고객사로 번갈아 요청해 남의 것이 보이지 않는지 **자동 시험**으로 대신한다. DB 가 거르더라도 이 시험은 있으면 좋다 — 앱이 DB 의 주인 계정으로 붙어 있으면 거르는 기능이 조용히 꺼지기 때문이다. (TENANT-004 · 005 · 006)

### 4. 고객사의 벽을 넘는 길은 하나만

운영자는 모든 고객사를 봐야 할 때가 있다. 이것을 "관리자면 조건을 뺀다"로 풀면, 그 분기가 업무 코드 곳곳에 퍼지고 관리자 계정 하나만 빼앗겨도 모든 고객사가 드러난다. 그래서 고객사를 가로지르는 조회는 **따로 떼어 둔 진입점**에서만 하고, 누가 언제 무엇을 봤는지 남긴다. (TENANT-007 · 008)

### 5. 작은 구멍들

- **유일 제약은 고객사 안에서** — 이메일은 (학원, 이메일)로 유일하다. (TENANT-010)
- **캐시 키 · 파일 경로 · 메시지에도 고객사** — DB 만 막고 캐시에서 새면 소용없다. (TENANT-011)
- **남의 것은 "없다"** — "권한이 없습니다"는 그것이 있다는 것을 알려 준다. (TENANT-012)

### 6. 나갈 때와 커질 때

- **나갈 때** — 고객사 하나를 꺼내고 지우는 절차를 둘째 고객사를 받기 전에 정한다. 모든 테이블에 칸이 있으니 골라낼 수 있다. (TENANT-013)
- **커질 때** — 로그와 지표에 고객사를 남겨 누가 많이 쓰는지 안다. 떼어 낼 신호를 미리 적어 두고, 나타나면 그 고객사만 다른 DB 로 옮긴다. 식별자가 전역에서 유일하니 바꿀 것이 없다. (TENANT-014)

## 결과

**얻는 것**
- 조건 하나를 빠뜨려도 남의 데이터가 보이지 않는다 ([SCN-TENANT-01](references/scenarios.md)).
- 고객사를 더해도 할 일이 없고, 나갈 때는 골라 지울 수 있다 ([SCN-TENANT-02](references/scenarios.md)).
- 큰 고객사만 따로 옮길 길이 열려 있다 ([SCN-TENANT-03](references/scenarios.md)).

**잃는 것**
- 모든 테이블에 칸이 하나 는다.
- DB 계정과 고객사 값을 설정하는 수고가 생긴다.
- 고객사 하나만 백업에서 되살리려면 따로 복원해 골라내야 한다.

**새로 생기는 결정**
- 같은 학원 안에서 누가 무엇을 할 수 있는지 (→ 권한, Phase 6)
- 이벤트에 고객사를 어떻게 싣는지 (→ [[transactional-outbox]] OUTBOX-007)

## 대안과 비교

| 방식 | 핵심 | 언제 |
|---|---|---|
| **같은 테이블에 고객사 칸** (pool) | 함께 쓰고 칸으로 나눈다 | 기본값 |
| 고객사마다 DB (silo) | 고객사마다 따로 | 규제 · 계약으로 따로 둬야 하는 고객사, 아주 큰 고객사 |
| 섞기 (bridge) | 대부분 함께, 일부만 따로 | 위 둘을 함께 쓸 때 — 우리 기본값이 커지면 여기로 간다 |
| 고객사마다 이름 공간 | 그 사이 | 고르지 않음 — 이름 공간은 모듈을 나누는 데 쓴다 |

Microsoft 는 행 수준 보안이 번거로워 "많은 서비스가 쓰지 않는다"고 한다. 그럼에도 둘째 겹을 두는 것은, 이 사고가 AWS 의 말대로 "되돌릴 수 없을 수도 있는" 일이기 때문이다.

## 내 프로젝트에선

> 🗂️ **내 프로젝트에선** (학원 플랫폼 DB 설계, design-vault): 같은 테이블에 학원 칸을 두고, DB 의 행 수준 보안을 1차 경계로, 코드의 조건과 CI 검사를 2차로 썼다. 고객사를 가로지르는 조회는 관리자 분기를 버리고 따로 떼어 둔 모듈에 두었다. 여기서는 둘을 순서 없이 "두 겹"으로 본다.

> 🗂️ **내 프로젝트에선** (같은 설계): 한 학원이 전체 행의 20% 를 넘으면 전용 DB 로 옮긴다는 식으로 떼어 낼 신호를 숫자로 적어 두었다. 여기서는 숫자를 프로젝트가 정하게 남긴다.

## 용어 정리

> 정본은 [용어집](../../../glossary.md)이다.

| 용어 | 정의 |
|---|---|
| 고객사 (Tenant) | 서비스를 함께 쓰는 회사 하나. 테넌트라고도 한다 |
| 멀티테넌시 (Multi-Tenancy) | 서비스 하나를 여러 고객사가 함께 쓰되 데이터는 서로 보이지 않게 하는 방식 |
| 행 수준 보안 (Row Level Security) | DB 가 정해 둔 조건에 맞는 행만 보이고 고칠 수 있게 하는 기능 |
| 시끄러운 이웃 (Noisy Neighbor) | 자원을 함께 쓰는 고객사 하나가 다른 고객사를 느리게 하는 문제 |

## 더 읽기

- [Microsoft, Tenancy models for a multitenant solution](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models) — 무엇을 함께 쓰고 무엇을 따로 둘까
- [Microsoft, Architectural approaches for storage and data](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/approaches/storage-data) — 데이터를 나누는 방법들
- [AWS, Silo, pool, and bridge models](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html) — 세 가지 모델의 이름
- [OWASP, Multi-Tenant Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html) — 고객사를 정하는 곳, 시험하는 법
- [PostgreSQL, Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — 누가 정책을 건너뛰나
- [Microsoft, Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor) — 한 고객사가 모두를 느리게 할 때

## 내 질문

_아직 없음 — 직접 읽으며 채운다. 이 절이 채워지기 전까지 이 문서는 에이전트 초안이다._

## 연결된 설계

- [[data-persistence]] — 저장소와 식별자
- [[hexagonal-architecture]] — 고객사를 정하는 주도 어댑터, 조건을 붙이는 저장소 구현
- [[transactional-outbox]] — 이벤트에 고객사를 실을 때
