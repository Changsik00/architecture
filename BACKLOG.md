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

- [ ] `api-error-model` 검토 — **형식 시범**: 초안 작성 완료(🟡). 직접 읽고 `explainer.md`의 `내 질문`을 채운 뒤 `accepted`로
  - 걸린 점: SKILL.md 골격 코드가 ~60줄 — 얇게 유지 vs 똑같이 적용, 어디까지 넣을지
  - SKILL.md를 얇게(모델이 모르는 것만) 유지할 수 있나
  - explainer가 학습 · 강의 자료로 충분한가
  - checks가 실제 검증 방법이 되나

## Next

- [ ] 형식 시범 결과로 CONVENTIONS 조정
- [ ] 첫 설계 묶음 나머지 7개 작성 ([index](./index.md) 순서대로)

## Later

- [ ] 실제 프로젝트에서 동작 검증 — "이 설계로 해줘"가 지켜지는지, 위반을 checks가 잡는지. 에이전트 간 비교(Claude · Codex · Gemini)도 이때
- [ ] 킥오프 플레이북 v1 — 새 프로젝트 시작 시 설계 고르기 절차
- [ ] `AGENTS.md` 생성 템플릿 — 고른 설계를 프로젝트 규칙으로 묶기
- [ ] Agent Skills 패키징 (에이전트 공통 설치 방법 정리)
- [ ] Pages 연동 — `explainer.md`를 강의 자료로
- [ ] 프론트엔드 · 관측성 · 배포 영역 설계 후보 고르기 (첫 묶음은 백엔드 · 테스트 · AI 위주)

## 미결 질문

- ❓ DB 기본값 — 설계 진행 중 정한다
- ❓ 프론트엔드 메타 프레임워크 · 상태 관리 — 각 설계의 decision에서 정한다
- ❓ 라이선스 · 배포 조건
