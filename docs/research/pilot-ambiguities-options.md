---
type: research
date: 2026-12-10
status: 결정됨
tags: [architecture, research, conventions]
---

# 형식 시범 모호점 5건 — 규약 보정

> spec-02-01 조사 문서. phase-01 phase-ship 시나리오 1(맥락 없는 에이전트가 규약만 보고 `hexagonal-architecture` 골격 생성)에서 나온 모호점 5건을, 실제 시범(`decision.md` 초안 · 게이트 A 결정 "헥사고날 + 코어 2층")을 근거로 정한다.

## 결론 먼저

| # | 모호점 | 권장 |
|:---:|---|---|
| ① | 영역 겹침 `structure` / `repository` | **규칙은 `structure`, 강제 수단은 `repository`** — 영역 표 설명만 고친다 |
| ② | 규칙 접두사 | **설계 이름에서 딴 접두사** — `HEX`. 설계마다 고유 |
| ③ | `aliases` 위치 | **`explainer.md` frontmatter 가 정본**, `SKILL.md` `description` 키워드에 같은 이름을 포함 |
| ④ | `status` 중복 | **`SKILL.md` 에서 `status` 제거** — `decision.md` 가 정본 |
| ⑤ | 제목 형식 | **제목은 원전 표시 이름**(`Hexagonal Architecture`), `explainer.md` 만 한글 병기 |

---

## ① 영역 겹침 — 의존 방향은 `structure` 인가 `repository` 인가

**지금 규약**: `structure` = "레이어 · 모듈 경계 · 서비스 분리", `repository` = "저장소 · 패키지 구조 · **의존 방향 강제**". 헥사고날의 핵심 규칙(어댑터 → 코어 의존)이 두 영역 모두에 걸린다.

**시범에서 본 것**: `decision.md` 의 결정은 "의존이 어느 쪽을 향하나"(무엇)이고, "그걸 무엇으로 막나"(아키텍처 테스트 · import 린트 · 패키지 분리)는 결과 절의 *새로 생기는 결정*으로 빠졌다. 두 질문은 다른 시점에 다른 사람이 정한다 — 방향은 설계 시점, 강제 도구는 저장소 구성 시점.

| 선택지 | 장점 | 단점 |
|---|---|---|
| **a. 규칙 = `structure`, 강제 수단 = `repository`** (영역 표 문구만 수정) | 설계 하나가 "무엇"을 끝까지 갖고, 강제 도구는 스택별로 갈아 끼운다. `확인 방법` 의 `자동화:` 칸이 `repository` 설계를 가리키면 된다 | 두 설계를 오가며 읽어야 강제까지 완성 |
| b. `repository` 에서 "의존 방향 강제" 삭제, 전부 `structure` | 한 영역에서 끝 | 스택별 강제 도구(ArchUnit · import-linter · dependency-cruiser)가 구조 설계에 섞여 스택 중립 원칙과 충돌 |
| c. 두 영역을 합침 | 겹침 자체가 사라짐 | `repository` 의 고유 주제(monorepo · 패키지 배치)까지 섞여 영역이 커짐 |

**권장 a.** 스택 중립(README 원칙)을 지키려면 규칙과 스택별 강제 수단이 갈라져야 한다.

## ② 규칙 접두사 — 개념(`LAYER`)인가 설계(`HEX`)인가

**지금 규약**: "접두사: 설계마다 하나, 대문자 2~10자". 그런데 규약 예시가 `LAYER-001` 을 쓰고, `index.md` 표 예시가 `hexagonal-architecture | LAYER` 로 적혀 있어 개념 접두사로 읽힌다.

**시범에서 본 것**: 게이트 A 에서 Clean · Onion 을 *대안*으로 남겼다. Phase 3 에 다른 레이어 설계(예: Clean 을 고른 프로젝트용)가 오면 `LAYER` 를 누가 갖는지 정할 수 없다. 프로젝트 `AGENTS.md` 의 일탈 선언("`HEX-003` 을 벗어남, ADR-…")도 접두사만 보고 어느 설계인지 알아야 한다.

| 선택지 | 장점 | 단점 |
|---|---|---|
| **a. 설계 이름에서 딴 접두사** (`HEX`) | 접두사 → 설계가 1:1. 규칙 ID 만 보고 설계를 찾는다. 기존 규칙("설계마다 하나")과 그대로 맞음 | 개념이 같은 설계끼리 접두사가 다르다 (의도된 것) |
| b. 개념 접두사, 같은 개념 설계는 공유 (`LAYER`) | 개념별로 묶여 보임 | 번호 공간을 여러 설계가 나눠 써 충돌 관리가 필요. ID → 설계가 1:N |
| c. 개념 접두사, 설계마다 다른 개념어 | 1:1 유지 | 두 번째 레이어 설계부터 억지 개념어가 필요 |

**권장 a.** 규약 예시의 `LAYER` 를 `HEX` 로 바꾸고, 가상 예시임을 분명히 한다.

## ③ `aliases` 위치

**지금 규약**: 🏷️ 설계 이름 절은 "한글 이름 · 동의어는 frontmatter `aliases` 에" — 어느 파일인지 없다. `explainer.md` 템플릿에만 `aliases` 가 있다. 한편 ADR-003 은 `SKILL.md` `description` 에 "키워드(원전 이름 · 한글 이름 · 동의어)"를 넣으라고 한다.

**확인한 규격**: [Agent Skills 규격](https://agentskills.io/specification) — `metadata` 는 "문자열 키 → **문자열 값**" 맵. `aliases` 같은 목록은 `SKILL.md` `metadata` 에 넣을 수 없다. 최상위 필드는 `name` · `description` · `license` · `compatibility` · `metadata` · `allowed-tools` 6개.

| 선택지 | 장점 | 단점 |
|---|---|---|
| **a. `explainer.md` 가 정본, `description` 키워드에 포함** | 학습 · 검색(위키 링크 별칭)과 에이전트 트리거가 각자 필요한 자리에 있다. 규격 위반 없음 | 같은 이름이 두 곳 — 가이드 점검표에서 "`description` 에 `aliases` 가 모두 있나"로 확인 |
| b. `SKILL.md` `metadata.aliases` 에 쉼표 문자열 | 정본이 진입 파일 하나 | 목록을 문자열로 우겨넣음. `description` 과 여전히 중복 |
| c. `index.md` 카탈로그 열 | 한눈에 보임 | 설계 폴더만 복사해 가면 별칭이 사라짐 |

**권장 a.** `description` 은 "언제 꺼내나"를 위한 문장이고 `aliases` 는 이름 목록이라 역할이 다르다. 중복은 점검표 한 줄로 막는다.

## ④ `status` 중복

**지금 규약**: `SKILL.md` `metadata.status: <decision.md 의 status>` — 템플릿 스스로 "decision.md 를 따라 적으라"고 한다. "한 사실은 한 곳에" 와 정면으로 겹친다.

| 선택지 | 장점 | 단점 |
|---|---|---|
| **a. `SKILL.md` 에서 제거, `decision.md` 정본** | 중복 0. 결정 상태는 결정 문서에. `index.md` 성숙도는 `decision.md` 에서 읽는다 | 에이전트가 `SKILL.md` 만으로는 `proposed` 인지 모른다 — 하지만 미승인 설계는 프로젝트에 선언(ADR-003)되지 않으므로 지시 경로에 오르지 않는다 |
| b. 둘 다 두고 점검표에 일치 확인 | 에이전트가 바로 앎 | 드리프트를 사람이 계속 막아야 함 |
| c. `SKILL.md` 정본, `decision.md` 에서 제거 | 진입 파일에 있음 | MADR 형식에서 status 는 결정 기록의 핵심 필드 — 대체(superseded) 이력이 결정 문서에서 끊긴다 |

**권장 a.**

## ⑤ 제목 형식

**지금 규약**: 템플릿 제목이 `# <설계 이름>` · `# <설계 이름> — 우리 기본값` · `# <설계 이름 (한글 이름)>`. "설계 이름"이 kebab-case(`hexagonal-architecture`)인지 표시 이름인지 없다. 시범 `decision.md` 초안은 한글(`헥사고날 아키텍처`)로 썼다 — 이미 갈렸다.

| 선택지 | 장점 | 단점 |
|---|---|---|
| **a. 원전 표시 이름** (`Hexagonal Architecture`), `explainer.md` 는 `Hexagonal Architecture (헥사고날 아키텍처)` | 원전 그대로 검색 · 인용. 🏷️ "원전 이름 우선" 과 같은 원칙 | 한국어 문서에 영문 제목 |
| b. kebab-case 그대로 | 기계적으로 일치 | 사람이 읽는 제목으로 어색 |
| c. 한글 이름 | 한국어 문서에 자연스러움 | 번역어가 여러 개인 설계(포트와 어댑터 · 헥사고날)에서 제목이 흔들림 |

**권장 a.** 원전 이름이 없는 우리 조합(예: `test-shape-by-system`)은 kebab-case 를 띄어 쓴 표시 이름을 쓴다.

---

## 결정

2026-12-10 사용자 결정 (spec-02-01 게이트 B): **권장안 5건 모두 채택.**

| # | 결정 | 반영 위치 (`CONVENTIONS.md`) |
|:---:|---|---|
| ① | 규칙 = `structure`, 강제 수단 = `repository` | 🗂️ 영역 표 설명 + "규칙과 강제 수단을 가른다" |
| ② | 설계 이름에서 딴 접두사 (`HEX`) | 🔖 규칙 ID — 접두사 |
| ③ | `explainer.md` `aliases` 정본 + `description` 키워드 포함 | 🏷️ 설계 이름 4 + ✅ 가이드 점검표 항목 추가 |
| ④ | `SKILL.md` `metadata.status` 제거 | 📑 `SKILL.md` 템플릿 |
| ⑤ | 제목 = 원전 표시 이름, `explainer.md` 만 한글 병기 | 🏷️ 설계 이름 5 + 템플릿 제목 4곳 |

**적용 중 조정 (②)**: 규약의 가상 예시를 `HEX` 로 바꾸면 실제 `hexagonal-architecture` 의 `HEX-NNN` 과 번호 · 뜻이 겹친다(규칙 ID = 고정 핸들 위반). 예시는 **예시 전용 접두사 `EX`** 로 바꾸고 등록부에 예약했다.

ADR-001~003 의 내용을 바꾸는 결정은 없어 새 ADR 은 만들지 않는다 (규약 세부 보정).
