---
type: research
date: 2026-12-10
status: 결정됨
tags: [architecture, research, conventions, verification]
---

# md 검증 — 코드 없이 설계가 맞는지 어떻게 확인하나

> spec-01-02 조사 문서. README 목표 1 "md로 설계하고, md로 검증한다"를 **형식**으로 정한다. 설계 단위(3파일, 규칙 표에 `확인 방법` 열)는 spec-01-01 에서 정해졌다 — [design-unit-options](./design-unit-options.md).

## 결론 먼저

- **권장: 조합 — ⓐ 규칙 체크(기본) + ⓑ 변경 시나리오(선택 파일) + ⓔ 자동화 표기(칸 안)**.
- **가이드 자체 점검**은 별도 형식 없이 CONVENTIONS 에 **고정 점검표 하나**로 둔다.
- Gherkin(ⓒ)은 구체 시스템용이라 이 저장소에는 맞지 않고, 점검 질문(ⓓ)은 예/아니오가 안 돼서 검증이 아니라 **킥오프 시트** 쪽으로 보낸다.

---

## 1. 무엇을 검증하나 — 대상이 둘이다

| | ① 가이드 자체 | ② 프로젝트 설계안 |
|---|---|---|
| 검증 대상 | 이 저장소의 설계 폴더 (`SKILL.md` · `decision.md` · `explainer.md`) | 가이드를 적용해 에이전트(또는 내)가 낸 **구체 설계안** — 구조도 · 폴더 트리 · ADR |
| 질문 | 세 파일이 서로 어긋나지 않나? 규칙이 판정 가능하게 쓰였나? | 이 설계안이 규칙을 지키나? 의도한 상황을 감당하나? |
| 언제 | 설계를 쓰거나 고칠 때 | 새 프로젝트 · 에이전트 작업 결과를 받을 때 |
| 누가 | 나 (작성자) | 나 또는 리뷰 에이전트 |

design-vault 는 **하나의 구체 DB 설계**를 검증했으므로 ②만 있었다(요구사항 추적 매트릭스 + Gherkin 시나리오). 이 저장소는 **여러 프로젝트에 적용되는 일반 가이드**이므로 ①이 새로 필요하고, ②도 "구체 테이블 · API" 가 아니라 **구조 수준**에서 판정해야 한다.

---

## 2. 선택지

### ⓐ 규칙별 예/아니오 체크 — 지금의 `확인 방법` 열

```markdown
| LAYER-002 | MUST NOT | 도메인은 프레임워크 · ORM 에 의존하지 않는다 | 문서: 도메인 계층의 허용 의존 목록에 프레임워크가 없나 · 구조: `domain/` 이 프레임워크를 참조하지 않나 |
```
- 근거: [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) (번호 규칙 + 강도), [Feature-Sliced Design Steiger](https://github.com/feature-sliced/steiger) (규칙마다 검사기)
- 장점: 판정이 예/아니오로 끝남. 규칙과 한 행이라 드리프트 없음. 에이전트가 스스로 같은 표로 점검 가능.
- 단점: **정적 구조만** 본다. "요구가 바뀌면 이 구조가 버티나" 같은 **동적 질문**은 못 한다.

### ⓑ 변경 시나리오 — 품질 속성 시나리오의 경량판

```markdown
### SCN-LAYER-01: 외부 결제사를 하나 더 붙인다
- 자극: 새 결제 대행사 연동 요구
- 기대 반응: 어댑터 1개 추가 + 조립(설정) 1곳 변경으로 끝난다
- 판정: 설계안에서 도메인 · 유스케이스 계층 파일이 바뀌나? → 아니오여야 통과
- 관련 규칙: LAYER-001, LAYER-003
```
- 근거: [ATAM](https://en.wikipedia.org/wiki/Architecture_tradeoff_analysis_method) 의 quality attribute scenario (자극 → 환경 → 반응 → 반응 측정, Bass · Clements · Kazman *Software Architecture in Practice*)
- 장점: 아키텍처가 **왜** 그렇게 생겼는지를 상황으로 검증 — "알고 지시하기"에 가장 가깝다. 코드 없이 설계안(구조도)만으로 판정 가능. 학습 문서의 "문제" 절과 자연스럽게 이어짐.
- 단점: 작성 비용. 원판 ATAM 은 6요소 · 이해관계자 워크숍이라 무거움 → **4요소(자극 · 기대 반응 · 판정 · 관련 규칙)로 줄인다**.

### ⓒ Gherkin 행위 시나리오 (design-vault 식)

```gherkin
Scenario: 신규 학원장 가입 시 원자적 생성
  Given ... When ... Then 다음 row 들이 동일 트랜잭션 내 INSERT 된다
```
- 근거: [Gherkin reference (Cucumber)](https://cucumber.io/docs/gherkin/reference/)
- 장점: design-vault 에서 검증된 형식. 나중에 테스트 코드로 그대로 옮길 수 있다.
- 단점: **구체 시스템(테이블 · API · 페르소나)이 있어야** 쓸 수 있다. 일반 가이드 수준에서는 Given 을 채울 대상이 없다. 행위 · 데이터 수준이라 "아키텍처까지" 원칙보다 낮다.

### ⓓ 점검 질문 목록 (Well-Architected 식)

```markdown
- 장애 시 어떤 기능까지 계속 동작해야 하는가?
- 테넌트 간 데이터 격리를 무엇으로 보장하는가?
```
- 근거: [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework), [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- 장점: 빠뜨린 관점을 찾게 해 준다. 킥오프 리뷰에 좋다.
- 단점: **열린 질문이라 예/아니오 판정이 안 된다** — 검증이라기보다 결정을 끌어내는 도구.

### ⓔ 아키텍처 적합도 함수 (자동화)

```markdown
| ... | 구조: `domain/` 이 프레임워크를 참조하지 않나 · 자동화: import-linter (Python) · dependency-cruiser (TS) |
```
- 근거: [Building Evolutionary Architectures — fitness function](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function), [ArchUnit](https://www.archunit.org/)
- 장점: 프로젝트에 적용한 뒤 규칙이 **계속** 지켜지게 한다 (rag-ingestion 에서 의존 규칙을 문서로만 두었다가 반복 재작업).
- 단점: 이 저장소는 코드를 쓰지 않는다 → **도구 이름 + 참고 구현 링크만** 칸에 적을 수 있다. 독립 방식이 아니라 ⓐ의 보조.

---

## 3. 비교

| 축 | ⓐ 규칙 체크 | ⓑ 변경 시나리오 | ⓒ Gherkin | ⓓ 점검 질문 | ⓔ 자동화 |
|---|:---:|:---:|:---:|:---:|:---:|
| 예/아니오 판정 | ✅ | ✅ | ✅ | ❌ | ✅ |
| 코드 없이 수행 | ✅ | ✅ | ✅ | ✅ | 🟡 프로젝트에서 실행 |
| 작성 비용 | ✅ 낮음 | 🟡 중간 | ❌ 높음 | ✅ 낮음 | ✅ 칸 하나 |
| 에이전트가 같은 형식으로 자가 점검 | ✅ | ✅ | 🟡 | 🟡 | ✅ |
| 일반 가이드 수준에서 작성 가능 | ✅ | ✅ | ❌ | ✅ | ✅ |
| 정적 구조 / 동적 상황 | 정적 | **동적** | 동적 | 관점 | 정적 |

ⓐ와 ⓑ는 서로 못 보는 것을 본다 (정적 ↔ 동적). ⓔ는 ⓐ 칸 안의 표기. ⓒ · ⓓ는 이 저장소의 검증 형식으로는 맞지 않는다.

---

## 4. 권장안 — ⓐ + ⓑ + ⓔ, 그리고 가이드 자체 점검표

| 대상 | 형식 | 어디에 |
|---|---|---|
| ② 설계안 — 정적 구조 | ⓐ 규칙 표 `확인 방법` 칸 (문서 · 구조 · 자동화 표기) | `SKILL.md` 규칙 표 (기본, 필수) |
| ② 설계안 — 동적 상황 | ⓑ 변경 시나리오 4요소 | `references/scenarios.md` (선택 — 구조가 *왜* 그런지 상황으로 보여 줄 가치가 있을 때) |
| ① 가이드 자체 | 고정 점검표 (예/아니오) | `CONVENTIONS.md` 한 곳 — 모든 설계에 공통 |

- ⓓ 점검 질문은 버리지 않고 **킥오프 시트**(Phase 2)에서 "결정을 끌어내는 질문"으로 쓴다.
- ⓒ Gherkin 은 이 저장소 범위 밖 — 프로젝트에서 구체 시스템이 생기면 그쪽에서 쓴다.

### 이전 프로젝트 (참고 — 정답 아님)

| 프로젝트 | 검증 방식 | 이 결정에서 본 점 |
|---|---|---|
| design-vault | 요구사항 추적 매트릭스 + Gherkin(화이트박스 · 블랙박스) | 구체 설계에는 강했다. 일반 가이드에는 Given 대상이 없음 → ⓒ 제외 근거 |
| rag-ingestion | 의존 규칙을 문서로만 두고 강제 수단 없음 → 재작업 ~12 spec | ⓔ 자동화 표기를 칸 안에 두는 근거 |
| service-foundry | dependency-cruiser 로 의존 방향 강제 | ⓔ 참고 구현 링크 후보 |

---

## 결정

- **선택**: **ⓐ 규칙 체크 + ⓑ 변경 시나리오 + ⓔ 자동화 표기**, 그리고 가이드 자체 점검표
- **결정일**: 2026-12-10 (사용자 선택, spec-01-02)
- **이유**: ⓐ(정적 구조)와 ⓑ(동적 상황)가 서로 못 보는 것을 보완한다. 둘 다 코드 없이 예/아니오로 판정되고 일반 가이드 수준에서 쓸 수 있다. ⓔ는 ⓐ 칸 안의 표기로 충분하다.
- **반영**: [CONVENTIONS.md](../../CONVENTIONS.md) `✅ 검증` 절 — `확인 방법` 접두사 · `references/scenarios.md` 템플릿 · 대조 절차 · 예시 · 가이드 점검표
- **넘긴 것**: ⓓ 점검 질문 → 킥오프 시트(Phase 2)
