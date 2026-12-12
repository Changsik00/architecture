# docs(spec-05-01): 데이터 저장 설계 — 관계형 DB 하나에 저장하기

## 📋 Summary

### 배경 및 목적

저장소와 식별자는 데이터가 쌓인 뒤에 바꾸기 어려운데 프로젝트마다 다시 정했다. 이 PR 은 기본값을 정한다: **관계형 DB 하나 · 식별자는 UUIDv7 · 유스케이스 하나가 트랜잭션 하나 · 지울 것은 진짜로 지우기**.

### 주요 변경 사항
- [x] `designs/data/data-persistence/` — 규칙 14개(79줄), 결정, 시나리오 3개, 학습 문서
- [x] 킥오프 시트 8번이 채워졌다 (`❓` 9 → 8개)
- [x] `README.md` · `index.md` · 채운 예를 새 기본값에 맞췄다
- [x] 용어집에 6개 추가

### Phase 컨텍스트
- **Phase**: `phase-05` (데이터 · 런타임)
- **본 SPEC 의 역할**: 세 spec 중 첫째. 고객사별 격리(05-02)와 이벤트(05-03)가 이 위에 선다

## 🎯 Key Review Points

1. **PERSIST-006**: 트랜잭션을 연 채로 결제사 같은 바깥 시스템을 부르지 않는다. 대신 "결제 대기" 같은 상태가 하나 는다.
2. **PERSIST-011 · 012**: 실수로 지운 것은 백업에서 꺼내야 한다. 돈 · 동의 기록만 쌓기만 한다.
3. **PERSIST-007**: "저장하기 전에 확인한다"는 동시 요청을 막는 방법으로 치지 않는다.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/data-persistence-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 6/6 |
| 지시하기 — 저장 설계안을 써줘 | 필수 규칙 · 시나리오 모두 통과. 권장 규칙 1개(PERSIST-008) 어김 |
| 지키기 — 심은 위반 6곳을 찾나 | 놓친 것 0, 잘못 짚은 것 0, 판정 불가 0 |
| 다섯 설계가 부딪치는 규칙 | 0쌍 |

시험에서 나온 애매한 문구를 고친 뒤 다시 시험하지는 않았다 — phase 통합 테스트에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/data/data-persistence/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/data-persistence-options.md`: 선택지 비교 · 결정
- `docs/research/data-persistence-verification.md`: 블라인드 검증
- `specs/spec-05-01-data-persistence/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `README.md`, `index.md`, `glossary.md`
- `designs/structure/*/explainer.md`: 연결된 설계
- `backlog/phase-05.md`: 결정 기록

## ✅ Definition of Done

- [x] 문서 대조 · 블라인드 검증 통과
- [x] 사용자가 기본값 선택
- [x] `walkthrough.md` · `pr_description.md` ship commit

## 🔗 관련 자료

- Phase: `backlog/phase-05.md`
- Walkthrough: `specs/spec-05-01-data-persistence/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)
