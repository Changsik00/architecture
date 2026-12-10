# Walkthrough: spec-01-01

> 결정 과정, 사용자 협의, 검증 결과를 미래의 자신과 리뷰어에게 남깁니다.

## 📌 결정 기록

| 이슈 | 선택지 | 결정 | 이유 |
|---|---|---|---|
| 설계 단위 | A 4파일(기존) / B 층 분리 / C 단일 문서 / D 3파일 | **D 3파일** | Agent Skill 폴더 배포성과 규칙 정본 한 곳을 동시에 만족하는 유일한 안. 학습 문서 분리 · 결정 대체 이력도 유지 (사용자 선택) |
| 체크리스트 위치 | 별도 `checklist.md` / 규칙 표의 열 | 규칙 표 `확인 방법` 열 | 규칙과 검증이 한 행이라 어긋날 수 없음 (Zalando · FSD Steiger 방식) |
| 결정 문서 위치 | ADR 디렉토리 신설 / `docs/research/` | `docs/research/design-unit-options.md` | 이 저장소의 ADR 위치 자체가 이 spec 범위에서 정해지는 중이라 기존 조사 자리를 씀. 결정은 CONVENTIONS 머리말 · phase-01 결정 기록에서 링크 |
| `docs/experiments/` | 유지 / 폐기 | 폐기 | 작업 기록은 harness-kit `backlog/` · `specs/` 가 대신함 |
| "main 에 바로 커밋" 규칙 | 유지 / 폐기 | 폐기 | harness-kit main 보호와 충돌. 세부 정리는 phase-FF |
| 킥오프 시트 · 용어집 열 | 기존 7열 · 5열 / 축소 | 5열 · 4열 | 근거 · 내 프로젝트 비교는 정본(`decision.md` · `explainer.md`)으로 링크 — 중복 제거 |

<!-- ADR 승격 후보: design-unit — 이 저장소 ADR 형식이 정해지면(spec-01-03 이후) 재검토 -->

## 💬 사용자 협의

- **주제**: 기존 CONVENTIONS · 에이전트용 규칙을 어떻게 다룰지
  - **합의**: 처음부터 재정의해도 됨 ("기존 룰이 엉망이라 다시 시도"). "AGENT" 는 harness-kit `agent.md` 가 아니라 이 저장소가 배포할 `AGENTS.md` · `SKILL.md` 형식
- **주제**: 백로그 기록 방식
  - **합의**: SDD-P — phase-01(규약 재정의)을 정식으로 열고 Phase 2~10 은 `backlog/queue.md` 대기 Phase 표에
- **주제**: 설계 단위 (Task 2 결정 게이트)
  - **합의**: D 3파일

## 🧪 검증 결과

### 자동화 테스트
- **명령**: 문서 대조 grep (코드 없는 저장소)
- **결과**: ✅ Passed
```text
grep -nE "수확|harvest|재선정 대기" index.md         → 0건
grep -n "spec-01-02" CONVENTIONS.md                  → 자리 표시 있음 (245행 외)
grep -n "spec-01-03" CONVENTIONS.md                  → 자리 표시 있음 (124 · 251행 외)
index.md · README.md · CONVENTIONS.md 로컬 링크 9개    → 모두 존재
design-unit-options.md 선택지별 레퍼런스 링크          → 4/4
```

### 수동 검증
1. **Action**: CONVENTIONS 템플릿(SKILL · decision · explainer · kickoff · glossary) 절마다 설명 확인
   - **Result**: 빈 절 0개 (검증 · 에이전트용 절은 spec-01-02/03 자리 표시)
2. **Action**: `index.md` · `README.md` 의 디렉토리 · 파일 이름을 CONVENTIONS 디렉토리 절과 대조
   - **Result**: 불일치 0건 (`backlog/` 를 README 구성 표에 추가)

## 🔍 발견 사항

- service-foundry 는 ADR 이 번호순이라 같은 주제(에러 처리 5편: 0008 · 0009 · 0012 · 0020 · 0027)가 흩어져 있었다 — 층 분리(B)를 고르지 않은 실제 근거.
- design-vault 와 service-foundry 모두 "index 단일 정본 · 디렉토리별 README 금지" 를 썼다 — 선택지와 무관하게 유지할 공통 층으로 분리.
- sdd 가 phase 파일 spec 표의 우선순위를 `P?` 로 채운다 — 사람이 정하는 칸.

## 🚧 이월 항목

- 규칙 표 `확인 방법` 칸의 세부 형식 · 긴 검증(시나리오) 선택 파일 → spec-01-02
- `SKILL.md` 분량 · 담을 것 · `AGENTS.md` 관계 → spec-01-03
- CONVENTIONS `운영` 절의 작업 · 커밋 방식 세부, 설치 부산물 정리, CHANGELOG 기록 → phase-01 phase-FF
