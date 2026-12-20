---
type: index
tags: [architecture, index, meta]
---

# 변경 이력 (CHANGELOG)

**새 항목은 맨 위에 추가**하고, 기존 항목은 고치지 않는다.

접두사: `[DESIGN]` 설계 추가 · 변경 · `[DECISION]` 기본값 결정 · 대체 · `[RESEARCH]` 조사 · 평가 · `[MAINT]` 구조 · 규약 · 정리

---

- **2026-12-20 [DESIGN]** 설계 10개 모두 `시험하는 법` — 겹마다 혼자 시험하는 법(대체 구현 · 진짜 DB · 고정 데이터)과 기대는 것이 바뀔 때 어느 시험만 깨져야 맞는지. 규칙은 더하지 않았다. 규약: SKILL 템플릿에 절 추가, 가이드 점검표 11항목. 검증에서 나온 말 보정: 조회 응답의 모르는 값은 고장(대기는 남는다) · 테스트도 다른 앱의 파일은 불러오지 않는다 (spec-x-testing-method)
- **2026-12-19 [DESIGN]** 앞 설계 보정 — Phase 5 에서 넘어온 것: MODMONO-007 에 나중에 할 일 · 서버 안에서만 돈이 움직이면 한 트랜잭션, 같은 키는 앞 트랜잭션을 기다렸다 같은 결과 · 테스트는 의존 판정에서 뺀다(MODMONO-003 · HEX-002, ARCHTEST 와 같게). architecture-tests 도구 표에 계약 검사 · 계약 시험 · 요청 수 제한은 인증 · 인가 설계가 판단 (phase-04)
- **2026-12-19 [DESIGN]** `input-validation` ✅ — 경계는 모양, 도메인은 업무 불변식, DB 는 마지막. 검사한 값은 코어 타입으로, 계약을 먼저, 우리가 정한 요청의 모르는 칸은 거절하고 웹훅 · 응답 · 메시지는 아는 칸만. 시험하는 법(겹마다 그 겹만 할 수 있는 것)을 설계에 처음 넣었다. 규칙 INPUT-001~011. 킥오프 시트 3번 완성 (spec-04-02)
- **2026-12-19 [DESIGN]** `error-handling` ✅ — 실패는 클라이언트가 할 일로 일곱 종류, 코어는 업무 실패에만 이름, 한 곳에서 RFC 9457 + 에러 코드, 없어도 되는 의존은 끊고 계속, 시간 초과는 결과 모름. 멱등 키로 다시 줄 것은 응답이 아니라 결과로 저장. 규칙 ERR-001~013. 킥오프 시트 3번 (spec-04-01)
- **2026-12-13 [DESIGN]** 앞 설계 보정 — 검증에서 나온 애매한 곳의 범위를 적었다: 공개 진입점에 받아 주는 나중에 할 일 · HEX-006 은 다른 모듈의 어댑터도 · HEX-008 에서 전달기의 트랜잭션은 뺀다 · PERSIST-001 의 "하나"는 서비스와 따로 옮긴 고객사마다 · 모듈을 넘는 규칙도 막는 방법은 있어야 · TENANT-013 과 보관 기간 · MONOREPO-011 의 "패키지" · ARCHTEST-001 의 아직 코드가 없는 앱 · ARCHTEST-010 은 설정 안의 목록이면 된다 (phase-05)
- **2026-12-13 [DESIGN]** `transactional-outbox` ✅ · `idempotency` ✅ — 잃으면 안 되는 알림은 같은 트랜잭션에 아웃박스로, 브로커 없이 시작. 받는 쪽은 모두 멱등, 돈이 움직이는 요청은 멱등 키, 결과를 모르는 대기는 마무리 작업. 이벤트의 형식은 보내는 모듈, 나중에 할 일의 형식은 받는 모듈이 주인. 규칙 OUTBOX-001~013 · IDEM-001~012. 킥오프 시트 10번 (spec-05-03)
- **2026-12-13 [DESIGN]** `multi-tenancy` ✅ — 같은 테이블에 고객사 칸, 코드와 DB 가 두 겹으로 거르고, 고객사를 가로지르는 조회는 따로 떼어 둔 곳에서만. 규칙 TENANT-001~014. 킥오프 시트 9번 (spec-05-02)
- **2026-12-11 [DESIGN]** `data-persistence` ✅ — 관계형 DB 하나, 식별자는 UUIDv7, 유스케이스 하나가 트랜잭션 하나, 진짜로 지우기. 규칙 PERSIST-001~014. 킥오프 시트 8번 (spec-05-01)
- **2026-12-11 [DECISION]** 채택한 설계는 프로젝트의 스킬 폴더에 **복사**하고 가져온 커밋을 적는다 — 다른 컴퓨터와 CI 에서도 되고 원본이 바뀌어도 흔들리지 않는다. 쓰는 순서를 README 에 적음 (spec-x-kickoff-usage)
- **2026-12-11 [DESIGN]** 헥사고날 · 모듈러 모놀리스 보정 — 함께 쓸 때 애매하던 곳을 적었다: 조립은 모듈 경계에서 뺀다 · 떼어 낸 서비스는 포트를 거친다 · 주도 어댑터는 자기 모듈의 유스케이스만 부른다 · 시나리오는 모두 예면 통과 (phase-03)
- **2026-12-11 [DESIGN]** `architecture-tests` ✅ — 구조 규칙을 첫 커밋부터 CI 에서 막는다. 규칙 ARCHTEST-001~011. 킥오프 시트 2번 완성 (spec-03-03)
- **2026-12-11 [DESIGN]** `monorepo` ✅ — 제품마다 저장소 하나, 패키지는 두 번째 앱이 실제로 쓸 때. 규칙 MONOREPO-001~011 (spec-03-02)
- **2026-12-11 [DESIGN]** `modular-monolith` ✅ — 배포는 하나, 안은 업무별 모듈. 떼어 내는 신호를 정했다. 규칙 MODMONO-001~010. 킥오프 시트 6번 (spec-03-01)
- **2026-12-11 [DESIGN]** 킥오프 결정 시트(`kickoff/`) · 용어집(`glossary.md`) 신설 — 결정 12개를 공통 · 백엔드 · 프론트 · AI 묶음으로 나누고, 에이전트가 시작할 때 꼭 정할 것만 묻는다. 설계마다 대상(`target`)을 표시한다 (spec-02-03)
- **2026-12-11 [DECISION]** 프로젝트 `AGENTS.md` 에 쓰지 않기로 한 설계(`미채택`)와 아직 정하지 않은 결정(`미정`)도 적는다 — 에이전트가 설계를 잘못 꺼내거나 추측하지 않게 (spec-02-03)
- **2026-12-11 [DECISION]** 설계안 판정 원칙 — 판정은 규칙 본문 기준, 설계안에 없으면 없는 것. 새 설계는 정답표를 먼저 커밋하고 맥락 없는 에이전트로 시험한다. 근거 → [pilot-verification](./docs/research/pilot-verification.md) (spec-02-02)
- **2026-12-10 [DECISION]** 규약 모호점 5건 결정 — 의존 규칙은 `structure` · 강제 수단은 `repository` · 접두사는 설계 이름에서 · `aliases` 정본은 `explainer.md` · `status` 는 `decision.md` 만 · 제목은 원전 이름. 근거 → [pilot-ambiguities-options](./docs/research/pilot-ambiguities-options.md) (spec-02-01)
- **2026-12-10 [DESIGN]** 첫 설계 `hexagonal-architecture` ✅ — 헥사고날 + 코어 2층, 규칙 HEX-001~011, 변경 시나리오 3개 (spec-02-01)
- **2026-12-10 [DECISION]** 규약 세 결정을 ADR 로 기록 — [ADR-001](./docs/decisions/ADR-001-design-unit.md) 설계 단위 · [ADR-002](./docs/decisions/ADR-002-md-verification.md) md 검증 · [ADR-003](./docs/decisions/ADR-003-agent-facing-format.md) 에이전트용 형식. harness-kit constitution §6.3(오래 유지될 결정 → `docs/decisions/`) 정합. 비교 문서는 근거로 유지.
- **2026-12-10 [MAINT]** harness-kit 설치 파일(`.harness-kit/` · `.claude/commands` · `settings.json` · `CLAUDE.md`) 추적 시작 — 다른 기기에서 clone 만으로 동작. 작업 · 커밋 방식은 harness-kit 규칙을 따르고 CONVENTIONS `운영` 절에 적용 방법만 둔다 (phase-01 phase-FF).
- **2026-12-10 [DECISION]** 에이전트용 형식 — `SKILL.md` 는 우리 선택 · 규칙 · 흔한 실수만, **150줄 · 규칙 15개 이하**(넘으면 설계 분리), `description` = 무엇 + 언제 + 키워드. 프로젝트 `AGENTS.md` 는 **선언 목록형**(채택 설계 + 벗어난 규칙 ID · ADR, 규칙 복사 금지). 설치 방식은 Phase 10 으로 이관. 근거 → [agent-facing-format-options](./docs/research/agent-facing-format-options.md) (spec-01-03)
- **2026-12-10 [DECISION]** md 검증 방식 — 대상을 ① 가이드 자체 ② 프로젝트 설계안으로 구분. 규칙 표 `확인 방법`(`문서:` · `구조:` · `자동화:`) + 선택 `references/scenarios.md`(변경 시나리오, ATAM 경량 4요소) + 가이드 점검표. Gherkin 은 범위 밖, 점검 질문은 킥오프로. 근거 → [md-verification-options](./docs/research/md-verification-options.md) (spec-01-02)
- **2026-12-10 [DECISION]** 설계 단위 — 설계 하나 = 폴더 하나 **3파일**(`SKILL.md` 규칙 정본 · `references/decision.md` · `explainer.md`). `checklist.md` 폐지, 규칙과 확인 방법을 한 행에. 근거 → [design-unit-options](./docs/research/design-unit-options.md) (spec-01-01)
- **2026-12-10 [MAINT]** 규약 재정의(phase-01) — `CONVENTIONS.md` 를 처음부터 다시 씀(대조표로 유지 · 변경 · 폐기 기록), `index.md` 재구성, 백로그를 `backlog/`(phase-01 + 대기 Phase 2~10)로. `docs/experiments/` · "main 에 바로 커밋" 폐기.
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
