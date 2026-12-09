---
type: index
tags: [architecture, index]
---

# 카탈로그 (index)

이 저장소의 **단일 카탈로그**. 어떤 설계가 있고, 어디까지 굳었는지 여기서 본다.

> 소개 → [README](./README.md) · 작성 규약 → [CONVENTIONS](./CONVENTIONS.md) · 변경 이력 → [CHANGELOG](./CHANGELOG.md) · 조사 기록 → [docs/research/](./docs/research/)
> 성숙도: ✅ 확정 · 🟡 부분 · 🔴 미설계 · ⛔ 보류 · ❓ 미결정 · 난이도: 🟢 초 · 🟡 중 · 🔴 고

---

## 🥇 첫 설계 묶음

[과거 프로젝트 평가](./docs/research/past-projects.md)에서 **재작업이 반복된 순서**로 정했다. 위에서부터 작성한다.

| 순서 | 설계 | 영역 | 접두사 | 원전 | 근거가 된 재작업 | 성숙도 |
|:---:|---|---|---|---|---|:---:|
| 1 | `clean-architecture` | backend | `CLEAN` | Robert C. Martin, *Clean Architecture* | rag-ingestion 006 · 011 · 038 · 050 · 051 · 052 · 074 · 075 | 🔴 |
| 2 | `api-error-model` | backend | `APIERR` | RFC 9457 Problem Details, Google AIP-193 | rag-ingestion 053 · 058 | 🟡 |
| 3 | `idempotency-key` | backend | `IDEM` | IETF Idempotency-Key 헤더 초안, Stripe API | rag-ingestion 065 · 072 | 🔴 |
| 4 | `unit-of-work` | data | `UOW` | Fowler, *PoEAA* | rag-ingestion 076 | 🔴 |
| 5 | `transactional-outbox` | backend | `OUTBOX` | microservices.io | (결제 · 알림 부수효과 일반) | 🔴 |
| 6 | `test-shape-by-system` | testing | `TSHAPE` | 테스트 피라미드 · 트로피 · 허니콤 | rag-ingestion 009 · 054 · 058, Thingking 004.5 | 🔴 |
| 7 | `integration-test-real-db` | testing | `REALDB` | Testcontainers | Thingking 004.5 → rag-ingestion 072 | 🔴 |
| 8 | `llm-eval-golden-dataset` | ai | `LLMEVAL` | (원전 정리 필요) | Thingking · rag-ingestion constitution 프롬프트 표준, rag-ingestion 070 | 🔴 |

---

## 🗂️ 영역별

설계가 추가되면 영역별 표에 등재한다. 표 형식: `설계 · 접두사 · 난이도 · 성숙도 · 한 줄`.

### frontend
_(아직 없음)_

### backend
| 설계 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|:---:|:---:|---|
| `clean-architecture` | `CLEAN` | — | 🔴 | 의존성은 안쪽(도메인)으로만 향한다 |
| [`api-error-model`](designs/backend/api-error-model/SKILL.md) | `APIERR` | 🟢 | 🟡 | 모든 에러를 RFC 9457 Problem Details + 안정 코드로 |
| `idempotency-key` | `IDEM` | — | 🔴 | 같은 요청을 여러 번 받아도 결과는 한 번 |
| `transactional-outbox` | `OUTBOX` | — | 🔴 | DB 변경과 이벤트 발행을 원자적으로 |

### data
| 설계 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|:---:|:---:|---|
| `unit-of-work` | `UOW` | — | 🔴 | 한 업무 단위의 변경을 하나의 트랜잭션 경계로 |

### security
_(아직 없음)_

### delivery
_(아직 없음)_

### observability
_(아직 없음)_

### testing
| 설계 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|:---:|:---:|---|
| `test-shape-by-system` | `TSHAPE` | — | 🔴 | 시스템 유형에 따라 테스트 비중을 고른다 |
| `integration-test-real-db` | `REALDB` | — | 🔴 | DB가 얽힌 동작은 Mock이 아닌 실제 DB로 |

### ai
| 설계 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|:---:|:---:|---|
| `llm-eval-golden-dataset` | `LLMEVAL` | — | 🔴 | 프롬프트 · 모델 변경을 고정 데이터셋으로 회귀 검증 |

---

## 🔖 접두사 등록부

규칙 ID 접두사 중복을 막기 위한 목록. 한 번 등록한 접두사는 설계가 폐기돼도 재사용하지 않는다.

`APIERR` · `CLEAN` · `IDEM` · `LLMEVAL` · `OUTBOX` · `REALDB` · `TSHAPE` · `UOW`
