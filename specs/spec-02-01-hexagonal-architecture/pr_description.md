# docs(spec-02-01): 헥사고날 아키텍처 시범 작성 — 첫 설계 + 규약 모호점 5건 결정

## 📋 Summary

### 배경 및 목적

phase-01 에서 새 규약(설계 단위 · md 검증 · 에이전트용 형식)을 정했지만, 그 규약으로 끝까지 써 본 설계는 0개였다. 이전 규약이 무너진 원인과 같다. 이 PR 은 첫 설계 `hexagonal-architecture` 를 원전부터 조사해 완성하고, 쓰는 동안 막힌 모호점 5건을 결정해 규약에 반영한다. 두 번째 설계부터 따라 쓸 본보기가 된다.

### 주요 변경 사항
- [x] `designs/structure/hexagonal-architecture/` — `SKILL.md`(규칙 11개, 60줄) · `references/decision.md`(accepted) · `references/scenarios.md`(시나리오 3개) · `explainer.md`
- [x] 우리 기본값: **헥사고날 + 코어 2층** — 바깥 경계 `MUST`, 코어 안 도메인 ← 애플리케이션 `SHOULD`
- [x] 규약 보정 5건 — 규칙/강제 수단 영역 분리 · 접두사 = 설계 이름 · `aliases` 정본 = `explainer.md` · `SKILL.md` status 제거 · 제목 = 원전 표시 이름
- [x] 클린 · 어니언 아키텍처 요청에도 활성화되도록 `description` 키워드 · `언제 적용하나` 보강 (리뷰 반영 — 이름은 유지)
- [x] 규약 예시 접두사를 예시 전용 `EX` 로 분리, 가이드 점검표 1항목 추가(`aliases` ⊂ `description`)

### Phase 컨텍스트
- **Phase**: `phase-02` (형식 시범 + 킥오프 골격)
- **본 SPEC 의 역할**: phase 의 첫 spec. 시범 설계를 만들고, spec-02-02 가 이 설계로 지시하기 · 위반 판정을 검증한다.

## 🎯 Key Review Points

1. **규칙 표** (`SKILL.md`): `MUST` 6 · `SHOULD` 5 배분, 그리고 확인 방법이 예/아니오로 판정 가능한지. 특히 `구조:` 가 import 관계까지 묻는 행(HEX-002 · 003 · 006 · 007).
2. **하지 말 것** 6개: 실제로 겪은 지름길과 맞는지.
3. **`explainer.md`**: 공부용으로 읽히는지. `내 질문` 절은 비워 두었다 — 직접 읽으며 채울 자리.

## 🧪 Verification

### 자동 테스트
```bash
D=designs/structure/hexagonal-architecture
wc -l < $D/SKILL.md                                              # 60
grep -cE '^\| HEX-[0-9]{3} \|' $D/SKILL.md                        # 11
grep -E '^\| HEX-[0-9]{3} \| MUST' $D/SKILL.md | grep -vcE '문서:|구조:'   # 0
grep -m1 '^status:' $D/references/decision.md                    # accepted
```

**결과 요약**:
- ✅ 분량 60/150줄, 규칙 11/15개
- ✅ MUST 확인 방법 누락 0
- ✅ 가이드 점검표 9/9 예
- ✅ 우리 선택 = 결정 문장 일치

### 수동 검증 시나리오
1. **모호점 반영**: 5건 → `CONVENTIONS.md` 반영 위치 5/5
2. **원전 근거**: `decision.md` 대안 A~E 원전 링크 5/5

## 📦 Files Changed

### 🆕 New Files
- `designs/structure/hexagonal-architecture/SKILL.md`: 규칙 정본
- `designs/structure/hexagonal-architecture/references/decision.md`: 우리 기본값 · 대안 비교
- `designs/structure/hexagonal-architecture/references/scenarios.md`: 변경 시나리오 3개
- `designs/structure/hexagonal-architecture/explainer.md`: 학습 문서
- `docs/research/pilot-ambiguities-options.md`: 모호점 5건 비교 · 결정
- `specs/spec-02-01-hexagonal-architecture/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `CONVENTIONS.md`: 게이트 B 5건 반영, 예시 접두사 `EX`, 점검표 항목 추가
- `index.md`: `structure` 영역 표 · 접두사 등록부(`HEX` · `EX`) · 조사 기록
- `backlog/phase-02.md` · `backlog/queue.md`: 결정 기록 · sdd 갱신

## ✅ Definition of Done

- [x] 문서 대조 검증 통과
- [x] `walkthrough.md` ship commit 완료
- [x] `pr_description.md` ship commit 완료
- [x] 사용자 게이트 A · B 선택 반영

## 🔗 관련 자료

- Phase: `backlog/phase-02.md`
- Walkthrough: `specs/spec-02-01-hexagonal-architecture/walkthrough.md`
- 원전: [Cockburn, Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)

🤖 Generated with [Claude Code](https://claude.com/claude-code)
