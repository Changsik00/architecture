---
type: index
tags: [architecture, index, meta]
---

# 변경 이력 (CHANGELOG)

**새 항목은 맨 위에 추가**하고, 기존 항목은 고치지 않는다.

접두사: `[DESIGN]` 설계 추가 · 변경 · `[DECISION]` 기본값 결정 · 대체 · `[RESEARCH]` 조사 · 평가 · `[MAINT]` 구조 · 규약 · 정리

---

- **2026-12-10 [MAINT]** `docs/research/harvest.md` 삭제 — 목표를 잘못 이해한 상태에서 만든 문서.
- **2026-12-10 [MAINT]** README 재정리 · 보강 — 목표를 다시 정리(① md로 설계하고 md로 검증 ② 알고 지시하기 · 일괄 적용 ③ 이 저장소에 쓴 기법 · 용어 · 스킬을 공부하고 Pages 공개 ④ 프로젝트 시작 결정 간소화). 이전 프로젝트 GitHub 주소를 참고에 추가(design-vault · service-foundry · rag-ingestion · thinking-skills · harness-kit). `BACKLOG.md` 삭제.
- **2026-12-10 [RESEARCH]** 수확 — 내 프로젝트 5개(service-foundry · rag-ingestion · Thingking · design-vault · harness-kit) 문서에서 기법 · 용어 약 60개를 업계 레퍼런스와 비교하고, 킥오프 반복 결정 18개의 수렴 · 갈림을 정리 → `docs/research/harvest.md`.
- **2026-12-10 [DECISION]** 목표 재정의 — ① 문서(md)로 지시하고 문서로 검증(코드 · 테스트 검증 아님) ② 내 프로젝트에서 쓴 기법 · 용어 · 스킬을 업계 레퍼런스와 비교하며 공부, 괜찮으면 Pages 공개 ③ 킥오프 결정 시트로 반복 결정 간소화. 다루는 높이는 아키텍처(구조 · 경계 · 의존 · 토폴로지 · 횡단 정책)까지, 코드는 참고 구현 링크. 과거 프로젝트는 정답이 아니라 비교 대상.
- **2026-12-10 [DECISION]** 기본 스택 "React · FastAPI" 결정을 대체 — 아키텍처는 스택 중립, 참고 구현은 TS(service-foundry) · Python(rag-ingestion 등) 양쪽.
- **2026-12-10 [MAINT]** CONVENTIONS 재작성 — 영역을 아키텍처 수준으로 재편(structure · repository · runtime · frontend · data · security · crosscutting · testing · ai · documentation), `checks.md` → `checklist.md`(문서 · 구조 대조), `kickoff/` · `glossary.md` 추가, explainer `우리가 겪은 일` → `내 프로젝트에선`(레퍼런스와 비교). `api-error-model` 초안은 코드 수준이라 삭제(git 이력에 보존), 첫 설계 묶음 8개는 재선정 대기.
- **2026-12-10 [DESIGN]** `api-error-model` 초안(🟡, decision `proposed`) — RFC 9457 Problem Details + `code`(AIP-193 규칙) + `errors[]` · `trace_id`. 규칙 APIERR-001~015. 골격 코드와 checks 테스트 7개를 FastAPI 0.166에서 실행해 통과 확인. `내 질문` 절이 채워지면 `accepted`로.
- **2026-12-10 [DECISION]** 시범 운영을 "에이전트 비교"에서 "형식 시범"으로 변경 — 설계가 하나뿐이고 요구가 단순하면 에이전트가 모두 프레임워크 기본값을 써서 차이가 드러나지 않는다. 동작 검증 · 에이전트 비교는 첫 묶음 이후 실제 프로젝트에서.
- **2026-12-10 [MAINT]** `BACKLOG.md` 신설(Now · Next · Later · 미결 질문). README 로드맵은 큰 단계만 남김. 가정 검증은 `docs/experiments/`에 실험 문서로 — harness-kit의 spec · walkthrough 개념만 가볍게 차용.
- **2026-12-10 [DECISION]** 기본 스택 — 프론트엔드 React, 서버 FastAPI. DB는 미결정.
- **2026-12-09 [DECISION]** 객관 평가 반영 — 에이전트용 층은 "모델이 모르는 것(우리 선택 · 규칙 · 흔한 실수)"만 짧게, 학습 문서는 내 공부용으로 충분히. 설계 폴더 = 설치 가능한 Agent Skill(`SKILL.md` + `references/decision.md` · `checks.md` + `explainer.md`). 작업 절차 스킬 · 배포 도구 · 에이전트용 패턴 교과서는 만들지 않음. 다음 단계는 `api-error-model` 시범 운영.
- **2026-12-09 [MAINT]** 변경 이력 파일명을 `log.md` → `CHANGELOG.md`로 변경 (관례 이름).
- **2026-12-09 [MAINT]** 카탈로그(index) · 변경 이력(log) 신설. 첫 설계 묶음 8개를 🔴로 등재하고 접두사 등록.
- **2026-12-09 [MAINT]** 작성 규약(CONVENTIONS) 신설 — 설계 단위 4파일(explainer · decision · SKILL · checks), 원전 이름 우선, 규칙 ID(`PREFIX-NNN` + RFC 2119 강도), 스택 변형 콜아웃.
- **2026-12-09 [DECISION]** harness-kit과는 연동 · 강제 관계를 두지 않고 개념만 참고한다.
- **2026-12-09 [RESEARCH]** 벤치마킹(AX 도구 · 설계 레퍼런스)과 과거 프로젝트 평가(rag-ingestion · Thingking · harness-kit · design-vault) 기록.
- **2026-12-09 [MAINT]** README 재정의 — "알고 지시하기" 컨셉, 설계 단위(알기 · 정하기 · 지시하기 · 지키기), 에이전트 중립.
- **2026-12-09 [MAINT]** 저장소 생성.
