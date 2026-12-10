---
type: index
tags: [architecture, index]
---

# 카탈로그 (index)

이 저장소의 **단일 카탈로그**. 어떤 설계가 있고, 어디까지 굳었는지 여기서 본다.

> 소개 → [README](./README.md) · 작성 규약 → [CONVENTIONS](./CONVENTIONS.md) · 할 일 → [BACKLOG](./BACKLOG.md) · 변경 이력 → [CHANGELOG](./CHANGELOG.md) · 조사 기록 → [docs/research/](./docs/research/)
> 성숙도: ✅ 확정 · 🟡 부분 · 🔴 미설계 · ⛔ 보류 · ❓ 미결정 · 난이도: 🟢 초 · 🟡 중 · 🔴 고

---

## 🚀 킥오프 결정 시트

_(수확 후 작성 — `kickoff/`)_

## 📖 용어집

_(수확 후 작성 — `glossary.md`)_

---

## 🗂️ 설계 — 영역별

표 형식: `설계 · 접두사 · 난이도 · 성숙도 · 한 줄`. 첫 설계 목록은 **수확(내 프로젝트 기법 · 반복 결정 + 업계 레퍼런스 비교) 후 다시 정한다.**

### structure
_(아직 없음)_

### repository
_(아직 없음)_

### runtime
_(아직 없음)_

### frontend
_(아직 없음)_

### data
_(아직 없음)_

### security
_(아직 없음)_

### crosscutting
_(아직 없음)_

### testing
_(아직 없음)_

### ai
_(아직 없음)_

### documentation
_(아직 없음)_

---

## 📝 이전 후보 (재선정 대기)

목표 재정의(2026-12-10) 전에 코드 재작업 기준으로 뽑았던 후보. 수확 결과와 함께 다시 검토한다.

`clean-architecture` · `api-error-model` · `idempotency-key` · `unit-of-work` · `transactional-outbox` · `test-shape-by-system` · `integration-test-real-db` · `llm-eval-golden-dataset`

---

## 🔖 접두사 등록부

규칙 ID 접두사 중복을 막기 위한 목록. 한 번 등록한 접두사는 설계가 폐기돼도 재사용하지 않는다.

`APIERR` (규칙 APIERR-001~015는 2026-12-10 초안에서 사용 후 폐기 — 재사용 금지)
