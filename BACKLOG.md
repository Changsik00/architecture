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

- [ ] 시범 운영 — `api-error-model` 하나로 가정 검증 → `docs/experiments/001-api-error-model-pilot.md`
  - 가설: 스킬 + 규칙을 주면 서로 다른 에이전트가 같은 설계를 낸다
  - 순서: 실험 설계 문서 확인 → 스킬 없이 실행 → 스킬 작성 → 스킬 넣고 실행 → 비교 리포트

## Next

- [ ] 시범 결과에 따라 CONVENTIONS 형식 조정
- [ ] 첫 설계 묶음 나머지 7개 작성 ([index](./index.md) 순서대로)

## Later

- [ ] 킥오프 플레이북 v1 — 새 프로젝트 시작 시 설계 고르기 절차
- [ ] `AGENTS.md` 생성 템플릿 — 고른 설계를 프로젝트 규칙으로 묶기
- [ ] Agent Skills 패키징 (에이전트 공통 설치 방법 정리)
- [ ] Pages 연동 — `explainer.md`를 강의 자료로
- [ ] 프론트엔드 · 관측성 · 배포 영역 설계 후보 고르기 (첫 묶음은 백엔드 · 테스트 · AI 위주)

## 미결 질문

- ❓ DB 기본값 — 설계 진행 중 정한다
- ❓ 프론트엔드 메타 프레임워크 · 상태 관리 — 각 설계의 decision에서 정한다
- ❓ 라이선스 · 배포 조건
