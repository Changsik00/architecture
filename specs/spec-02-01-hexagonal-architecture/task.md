# Task List: spec-02-01

> 모든 task 는 한 commit 에 대응합니다 (One Task = One Commit).
> 매 commit 직후 본 파일의 체크박스를 갱신해야 합니다.
> 코드 없는 저장소 — "테스트" 는 spec.md 검증 계획의 문서 대조(grep · 줄 수 · 수동 시나리오)로 대신합니다.

---

## Pre-flight

- [x] Plan Accept (사용자 승인)

---

## Task 1: 브랜치 생성 + spec 계획 커밋

### 1-1. 브랜치 생성
- [x] `git checkout -b spec-02-01-hexagonal-architecture` (base: `phase-02-format-pilot` 최신)

### 1-2. 계획 문서 커밋
- [x] 대상: `specs/spec-02-01-hexagonal-architecture/spec.md`, `task.md`, `backlog/phase-02.md`(sdd 표)
- [x] Commit: `docs(spec-02-01): add spec plan`

---

## Task 2: 원전 조사 + decision.md 초안

### 2-1. 조사 · 작성
- [x] 원전 확인: Cockburn *Hexagonal Architecture* · Palermo *Onion* · Martin *Clean Architecture* · 계층형 · Vertical Slice
- [x] 이전 프로젝트 참고: Thingking Clean 4계층 · service-foundry (`docs/research/past-projects.md`)
- [x] `designs/structure/hexagonal-architecture/references/decision.md` 초안 — status `proposed`, 대안 비교, 권장 기본값

### 2-2. 검증
- [x] 대안마다 원전 링크 1개 이상
- [x] Commit: `docs(spec-02-01): draft hexagonal decision from primary sources`

### 2-3. 🛑 게이트 A — 우리 선택
- [x] 실행을 멈추고 권장 기본값 · 대안 제시
- [x] 사용자 선택을 `decision.md` · `backlog/phase-02.md` 결정 기록에 반영 (Task 3 커밋에 포함)

---

## Task 3: 모호점 5건 비교 문서

### 3-1. 작성
- [x] `docs/research/pilot-ambiguities-options.md` — ① 영역 겹침 ② 접두사 ③ `aliases` 위치 ④ `status` 중복 ⑤ 제목 형식, 각각 선택지 · 권장안 · 이유
- [x] 게이트 A 결과 반영 (`decision.md` · 결정 기록)

### 3-2. 검증
- [x] 5건 모두 선택지 2개 이상 + 권장안
- [x] Commit: `docs(spec-02-01): compare pilot ambiguities and record our choice`

### 3-3. 🛑 게이트 B — 모호점 5건
- [ ] 실행을 멈추고 선택지 제시
- [ ] 사용자 선택을 비교 문서 결정 절 · `backlog/phase-02.md` 결정 기록에 반영 (Task 4 커밋에 포함)

---

## Task 4: CONVENTIONS.md 에 모호점 결정 반영

### 4-1. 작성
- [ ] 영역 표 · `SKILL.md` frontmatter 템플릿 · 규칙 ID 절 · 제목 형식 등 결정 반영
- [ ] ADR-001~003 내용을 바꾸는 결정이 있으면 `ADR-004` (supersede) 작성
- [ ] `index.md` 조사 기록 등재

### 4-2. 검증
- [ ] 모호점 5건 → CONVENTIONS 반영 위치 대조, 미정 0건
- [ ] Commit: `docs(spec-02-01): resolve pilot ambiguities in conventions`

---

## Task 5: SKILL.md + references/scenarios.md

### 5-1. 작성
- [ ] `SKILL.md` — frontmatter · 우리 선택 · 언제 적용하나 · 규칙 표 · 하지 말 것 · 참고
- [ ] `references/scenarios.md` — 변경 시나리오 2개 이상

### 5-2. 검증
- [ ] 분량 150줄 이하 · 규칙 15개 이하 · MUST 확인 방법 누락 0 · `name` 일치
- [ ] 우리 선택 문장 = `decision.md` 결정 문장
- [ ] Commit: `docs(spec-02-01): write hexagonal skill rules and change scenarios`

---

## Task 6: explainer.md

### 6-1. 작성
- [ ] 패턴 언어 형식 (문제 · 힘 · 해법 · 결과 · 관련 패턴 — Onion · Clean · 계층형 비교 포함)

### 6-2. 검증
- [ ] CONVENTIONS explainer 템플릿 절 순서와 일치
- [ ] Commit: `docs(spec-02-01): write hexagonal explainer`

---

## Task 7: 등재 · 승인 · 자가 점검

### 7-1. 작성
- [ ] `decision.md` status `accepted` (게이트 A 결정 기준)
- [ ] `index.md` 영역 표 등재 · 접두사 등록 · 성숙도

### 7-2. 검증
- [ ] 가이드 점검표 8항목 자가 점검 → walkthrough 기록용 메모
- [ ] Commit: `docs(spec-02-01): register hexagonal architecture in index`

---

## Task 8: Ship (필수)

### 🚦 Pre-Push Quality Gate

- [ ] spec.md 검증 계획 전체 재실행 → 모두 PASS

### 📝 산출물 작성

- [ ] **walkthrough.md 작성** (가이드 점검표 자가 점검 결과 포함)
- [ ] **pr_description.md 작성**
- [ ] Commit: `docs(spec-02-01): ship walkthrough and pr description`

### 🚀 Push & PR

- [ ] `git push -u origin spec-02-01-hexagonal-architecture`
- [ ] PR 생성 (`/hk-ship` → base: `phase-02-format-pilot`)
