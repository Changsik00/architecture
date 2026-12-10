---
type: index
tags: [architecture, backlog, meta]
---

# 백로그 (BACKLOG)

앞으로 할 일만 둔다. **끝난 항목은 지우고** [CHANGELOG](./CHANGELOG.md)에 한 줄 남긴다.

- **Now** — 지금 하는 것. 1~2개만.
- **Next** — 다음 차례. 위에서부터 순서대로.
- **Later** — 언젠가. 순서 없음, 아이디어 포함.
- **미결 질문** — 아직 정하지 않은 결정(❓). 정해지면 CHANGELOG에 `[DECISION]`으로 남기고 여기서 지운다.

---

## Now

- [ ] **수확** — 내 프로젝트(service-foundry · rag-ingestion · Thingking · harness-kit · design-vault) 문서에서 → `docs/research/harvest.md`
  - (a) 내가 쓴 **기법 · 용어 · 스킬** 목록 — 각각 원전 · 업계 레퍼런스와 비교 (내 방식이 정답이라는 전제 없이)
  - (b) 킥오프 때마다 **반복된 결정** 목록 — 프로젝트별로 무엇을 골랐고 어디서 갈렸나

## Next

- [ ] **킥오프 결정 시트 v1** (`kickoff/`) — (b)의 반복 결정마다 기본값 · 벗어나는 신호 · 근거(레퍼런스) · 내 프로젝트에선
- [ ] **용어집 v1** (`glossary.md`) — (a)를 정리
- [ ] **첫 설계 목록 확정** — index 재작성. 첫 설계 후보는 세 프로젝트가 모두 쓴 레이어 아키텍처
- [ ] **첫 설계 작성** — 네 파일 (explainer · decision · SKILL · checklist)
- [ ] **문서 검증 시범** (`docs/experiments/001-…`) — 결정 시트 · 설계를 에이전트에 주고 설계안(ARCHITECTURE · ADR)을 받아 체크리스트로 대조. 실행 전 확인

## Later

- [ ] Pages 공개 — 공개 전 내부 정보 익명화 검토 · 라이선스 결정
- [ ] `AGENTS.md` 템플릿 — 킥오프 결정 시트 결과를 프로젝트 규약으로
- [ ] Agent Skills 패키징 (에이전트 공통 설치 방법 정리)
- [ ] 실제 프로젝트에 적용 · 에이전트 간 비교 (Claude · Codex · Gemini — 사용 가능해지면)

## 미결 질문

- ❓ rag-ingestion(`doit`)을 공개 문서에서 이름 그대로 인용해도 되나, 익명화해야 하나
- ❓ 라이선스 · 공개 조건
