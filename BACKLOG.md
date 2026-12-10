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

- [ ] **수확 검토** — [docs/research/harvest.md](./docs/research/harvest.md) 읽고 확인
  - 킥오프 결정 순서 초안(16단계) · 첫 설계 후보 5개가 맞는지
  - 빠진 기법 · 결정이 있는지

## Next

- [ ] **킥오프 결정 시트 v1** (`kickoff/`) — harvest (b)의 반복 결정 18개마다 기본값 · 벗어나는 신호 · 근거(레퍼런스) · 내 프로젝트에선
- [ ] **용어집 v1** (`glossary.md`) — harvest (a)를 정리, 자체 용어(🏷️)는 업계 용어와 연결
- [ ] **첫 설계 목록 확정** — index 재작성. 후보: layered-architecture · error-handling-layering · multi-tenancy-pool-rls · test-strategy · llm-eval
- [ ] **첫 설계 작성** — 네 파일 (explainer · decision · SKILL · checklist)
- [ ] **문서 검증 시범** (`docs/experiments/001-…`) — 결정 시트 · 설계를 에이전트에 주고 설계안(ARCHITECTURE · ADR)을 받아 체크리스트로 대조. 실행 전 확인

## Later

- [ ] Pages 공개 — 공개 전 내부 정보 익명화 검토 · 라이선스 결정
- [ ] `AGENTS.md` 템플릿 — 킥오프 결정 시트 결과를 프로젝트 규약으로
- [ ] Agent Skills 패키징 (에이전트 공통 설치 방법 정리)
- [ ] 실제 프로젝트에 적용 · 에이전트 간 비교 (Claude · Codex · Gemini — 사용 가능해지면)

## 미결 질문

- ❓ 식별자 타입 — uuid v7 + prefix public_id(SF) vs BIGINT + ULID public_id(DV). 같은 사람이 두 번 다르게 정함

- ❓ rag-ingestion(`doit`)을 공개 문서에서 이름 그대로 인용해도 되나, 익명화해야 하나
- ❓ 라이선스 · 공개 조건
