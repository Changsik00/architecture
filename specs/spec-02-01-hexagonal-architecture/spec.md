# spec-02-01: 헥사고날 아키텍처 시범 작성

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-02-01` |
| **Phase** | `phase-02` |
| **Branch** | `spec-02-01-hexagonal-architecture` |
| **Base 브랜치** | `phase-02-format-pilot` |
| **상태** | Planning |
| **타입** | Research + Feature (문서) |
| **작성일** | 2026-12-10 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

phase-01 에서 설계 단위(ADR-001) · md 검증(ADR-002) · 에이전트용 형식(ADR-003)을 정했다. `designs/` 는 비어 있고, 이 규약으로 끝까지 써 본 설계는 0개다. phase-ship 시나리오 1 에서 맥락 없는 에이전트가 `hexagonal-architecture` 골격을 만들었지만 내용은 비어 있었고, 규약만으로 정할 수 없는 모호점 5건이 나왔다.

### 문제점

1. **규약이 실제 설계로 검증되지 않았다** — 이전 규약이 무너진 원인과 같다. 템플릿 절이 실제 내용을 담기에 맞는지, 150줄 · 규칙 15개 예산이 현실적인지 모른다.
2. **모호점 5건이 열려 있다** (phase-01 📊 검증 결과):
   - ① 영역 겹침 — 의존 방향 강제가 `structure`(레이어)인가 `repository`(패키지 · 의존 강제)인가
   - ② 규칙 접두사 — 개념 이름(`LAYER`)인가 설계 이름(`HEX`)인가, 다른 레이어 설계(Clean · Onion)가 오면 공유하나
   - ③ `aliases` 위치 — 동의어(Ports and Adapters 등)를 `SKILL.md` frontmatter · `decision.md` · `index.md` 중 어디에 두나
   - ④ `status` 중복 — `SKILL.md` `metadata.status` 와 `decision.md` status 가 같은 사실을 두 곳에 둠 ("한 사실은 한 곳에" 위반 소지)
   - ⑤ 제목 형식 — 폴더 · `name` 은 kebab-case, 문서 제목(`# `)은 표시 이름인가
3. **본보기가 없다** — 두 번째 설계부터 따라 쓸 완성본이 필요하다.

### 해결 방안

원전부터 조사해 `designs/structure/hexagonal-architecture/` 를 3파일 + `references/scenarios.md` 로 완성한다. 쓰다가 막히는 지점에서 모호점을 비교 문서로 정리하고 사용자가 고르게 한 뒤, 결정을 `CONVENTIONS.md` 에 반영한다.

## 요구사항

1. **원전 조사** — 업계 원전을 직접 확인하고 `references/decision.md` 의 근거 · 대안 절에 반영한다.
   - Alistair Cockburn, *Hexagonal Architecture* (원문) — 포트 · 어댑터 · 주도(driving) / 피주도(driven)
   - 관련 패턴과의 관계: Onion(Palermo) · Clean(Martin) · 전통 계층형 · Vertical Slice
   - 이전 프로젝트(Thingking Clean 4계층 · service-foundry)는 비교의 한 행으로만, 답으로 쓰지 않는다.
2. **🛑 사용자 결정 게이트 A — 우리 선택**: `decision.md` 초안(대안 비교 + 권장 기본값)을 보이고 사용자가 기본값을 고른다.
3. **모호점 비교 문서** `docs/research/pilot-ambiguities-options.md` — 5건 각각 선택지 · 권장안 · 이유. 실제 시범 내용을 근거로 쓴다.
4. **🛑 사용자 결정 게이트 B — 모호점 5건**: 사용자 선택을 `CONVENTIONS.md`(템플릿 · 영역 표 · 규칙 ID 절 등)와 phase-02 결정 기록에 반영한다.
5. **설계 3파일 + 시나리오 작성** — 반영된 규약 그대로:
   - `SKILL.md` — frontmatter(`name` · `description` 기준 충족), 우리 선택, 언제 적용하나 · 규칙 표 · 하지 말 것 · 참고. **150줄 · 규칙 15개 이하**, `MUST` 마다 `문서:` 또는 `구조:` 확인 방법
   - `references/decision.md` — MADR 형식, status `accepted`(게이트 A 후)
   - `explainer.md` — 패턴 언어 형식의 학습 문서 (문제 · 힘 · 해법 · 결과 · 관련 패턴)
   - `references/scenarios.md` — 변경 시나리오 2개 이상 (`SCN-<접두사>-NN`, 4요소)
6. **가이드 점검표 8항목 자가 점검** 결과를 walkthrough 에 기록 (정식 검증은 spec-02-02).
7. `index.md` — 영역 표에 설계 등재, 접두사 등록부에 접두사 등록.

## Out of Scope

- 맥락 없는 에이전트로 지시하기 · 위반 판정 검증 → spec-02-02
- Onion · Clean · modular-monolith 등 다른 레이어 설계 작성 → Phase 3 (관계는 `explainer.md` 비교 절로만)
- 킥오프 시트 · `glossary.md` → spec-02-03
- 설치 · 배포 방식 → Phase 10
- CHANGELOG → phase 마지막 phase-FF

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **게이트 A — 우리 선택**: Task 2 후 멈춤. `decision.md` 초안의 권장 기본값을 사용자가 고른다.
> - [ ] **게이트 B — 모호점 5건**: Task 3 후 멈춤. 비교 문서의 선택지를 사용자가 고른다.

> [!WARNING]
> - [ ] 게이트 B 결정 중 ADR-001~003 의 내용을 바꾸는 것이 있으면 기존 ADR 을 고치지 않고 **새 ADR 로 대체(supersede)** 한다.

## 핵심 전략

```mermaid
flowchart LR
    A[원전 조사] --> B[decision.md 초안]
    B --> GA{게이트 A<br/>우리 선택}
    GA --> C[모호점 비교 문서]
    C --> GB{게이트 B<br/>모호점 5건}
    GB --> D[CONVENTIONS 반영]
    D --> E[SKILL.md · scenarios.md]
    E --> F[explainer.md]
    F --> G[index 등재 · 자가 점검]
```

| 컴포넌트 | 전략 | 이유 |
|:---:|:---|:---|
| **순서** | 조사 → 결정 → 모호점 → 규칙 → 학습 문서 | 규칙은 결정에서, 모호점은 실제 내용에서 나온다 |
| **설계 결정 위치** | 설계 폴더의 `references/decision.md` | ADR-001 — 설계의 결정은 설계 안에, 저장소 ADR 은 규약 결정만 |
| **모호점 결정 위치** | `docs/research/pilot-ambiguities-options.md` → `CONVENTIONS.md` | phase-01 과 같은 비교 → 선택 → 반영 흐름 |
| **"테스트"** | 문서 대조 검증 (grep · 줄 수 · 가이드 점검표) | 코드 없는 저장소 |

## Proposed Changes

#### [NEW] `designs/structure/hexagonal-architecture/SKILL.md`
#### [NEW] `designs/structure/hexagonal-architecture/references/decision.md`
#### [NEW] `designs/structure/hexagonal-architecture/references/scenarios.md`
#### [NEW] `designs/structure/hexagonal-architecture/explainer.md`
(경로의 영역 · 폴더 이름은 게이트 B ① 결과에 따라 바뀔 수 있다)

#### [NEW] `docs/research/pilot-ambiguities-options.md`
모호점 5건 비교 · 권장안 · 사용자 결정.

#### [MODIFY] `CONVENTIONS.md`
게이트 B 결정 반영 (영역 표 · 템플릿 frontmatter · 규칙 ID · 제목 형식).

#### [MODIFY] `index.md`
영역 표 설계 등재 · 접두사 등록 · 조사 기록 등재.

#### [MODIFY] `backlog/phase-02.md`
결정 기록 (게이트 A · B).

## 검증 계획

```bash
D=designs/structure/hexagonal-architecture

# 3파일 + 시나리오 존재 (기대: 4)
ls $D/SKILL.md $D/explainer.md $D/references/decision.md $D/references/scenarios.md | wc -l

# SKILL.md 분량 (기대: 150 이하)
wc -l < $D/SKILL.md

# 규칙 수 (기대: 15 이하)
grep -cE '^\| [A-Z]+-[0-9]{3} \|' $D/SKILL.md

# MUST 규칙 중 문서:/구조: 확인 방법 없는 행 (기대: 0)
grep -E '^\| [A-Z]+-[0-9]{3} \| MUST' $D/SKILL.md | grep -vcE '문서:|구조:'

# name 이 폴더 이름과 같은가 (기대: 1)
grep -c '^name: hexagonal-architecture$' $D/SKILL.md

# decision status (기대: accepted)
grep -m1 '^status:' $D/references/decision.md

# index 등재 (기대: 1건 이상)
grep -n 'hexagonal-architecture' index.md
```

수동 검증 시나리오:
1. 가이드 점검표 8항목 자가 점검 — 기대 결과: 모두 예 (아니오가 있으면 이유와 처리 기록).
2. `SKILL.md` 우리 선택 문장 = `decision.md` 결정 문장 — 기대 결과: 일치.
3. 모호점 5건이 모두 `CONVENTIONS.md` 에 반영 — 기대 결과: 미정 0건.
4. `decision.md` 대안마다 업계 원전 링크 1개 이상 — 기대 결과: 모두 있음.

## 롤백 계획

- 문서만 변경. `git revert` 로 되돌린다. state 영향 없음, 외부 부수효과 없음.

## ADR 후보

- [x] ADR 가치 있는 결정 있음 → 후보: 게이트 B 결정 중 ADR-001~003 을 바꾸는 것이 있으면 `ADR-004` (supersede). 규약 세부(접두사 · 제목 형식)는 CONVENTIONS 반영으로 충분.
- [ ] 없음

## ✅ Definition of Done

- [ ] 검증 계획의 명령 · 수동 시나리오 모두 PASS
- [ ] 사용자가 게이트 A · B 를 명시적으로 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-02-01-hexagonal-architecture` 브랜치 push 완료
