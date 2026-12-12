# docs(spec-05-02): 고객사 격리 설계 — 여러 회사의 데이터를 섞이지 않게

## 📋 Summary

### 배경 및 목적

여러 회사가 함께 쓰는 서비스에서 남의 회사 데이터가 보이는 것은 가장 큰 사고인데, 막는 방법이 "조건을 잊지 않기"에 머물러 있었다. 이 PR 은 기본값을 정한다: **같은 테이블에 고객사 칸 · 코드와 DB 가 두 겹으로 거름 · 고객사를 가로지르는 조회는 따로 떼어 둔 곳에서만**.

### 주요 변경 사항
- [x] `designs/data/multi-tenancy/` — 규칙 14개(74줄), 결정, 시나리오 3개, 학습 문서
- [x] 킥오프 시트 9번이 채워졌다 (`❓` 8 → 7개). 고객사가 하나이고 늘릴 계획이 없으면 해당 없음
- [x] `README.md` · `index.md` · 채운 예를 새 기본값에 맞췄다
- [x] 용어집에 4개 추가

### Phase 컨텍스트
- **Phase**: `phase-05` (데이터 · 런타임)
- **본 SPEC 의 역할**: 세 spec 중 둘째. 저장 설계(05-01) 위에 고객사 격리를 얹는다

## 🎯 Key Review Points

1. **TENANT-005**: DB 의 행 수준 보안을 둘째 겹으로 둔다. 앱이 테이블 주인 계정으로 붙으면 조용히 꺼지므로 그것도 규칙에 넣었다.
2. **TENANT-007 · 008**: "관리자면 조건을 뺀다"를 금지하고, 운영 조회는 따로 떼어 둔 진입점에서 기록을 남기며 한다.
3. **TENANT-010**: 이메일 같은 유일 제약도 고객사 안에서 — 전역으로 걸면 다른 회사에 그 사람이 있다는 것이 드러난다.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/multi-tenancy-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 6/6 |
| 지시하기 — 병원 예약 SaaS 의 데이터 설계안 | TENANT 규칙 · 시나리오 모두 통과. 앞 설계 규칙 1개(PERSIST-007)를 쓴 에이전트가 빠뜨림 |
| 지키기 — 심은 위반 7곳을 찾나 | 놓친 것 0, 판정 불가 0. 2행은 확인 방법이 좁아 정답표와 달랐고 보정함 |
| 여섯 설계가 부딪치는 규칙 | 0쌍 |

시험에서 나온 문구를 고친 뒤 다시 시험하지는 않았다 — phase 통합 테스트에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/data/multi-tenancy/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/multi-tenancy-options.md`: 선택지 비교 · 결정
- `docs/research/multi-tenancy-verification.md`: 블라인드 검증
- `specs/spec-05-02-multi-tenancy/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `README.md`, `index.md`, `glossary.md`
- `designs/data/data-persistence/`: 연결
- `backlog/phase-05.md`: 결정 기록

## ✅ Definition of Done

- [x] 문서 대조 · 블라인드 검증 통과
- [x] 사용자가 기본값 선택
- [x] `walkthrough.md` · `pr_description.md` ship commit

## 🔗 관련 자료

- Phase: `backlog/phase-05.md`
- Walkthrough: `specs/spec-05-02-multi-tenancy/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)
