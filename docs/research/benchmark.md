---
type: research
date: 2026-12-09
status: 기록
tags: [architecture, research, benchmark]
---

# 벤치마킹 — 비슷한 시도들과 우리의 자리

> 2026-12-09 조사. 검색 결과 요약 기준이며 각 저장소를 깊이 열어 본 것은 아니다. 수치(스타 수 등)는 조사 시점 값.

## 결론 먼저

비슷한 시도는 많지만 대부분 아래 한 칸에만 속한다. **"서버 · 프론트 · DB · 테스트를 가로질러 일관된 기본값 + 그 이유를 가르치는 학습 문서 + 에이전트 중립 형식"** 을 한 저장소에서 하는 곳은 찾지 못했다.

> 우리의 자리: **작업 절차(②) + 원칙 문서(③) + Golden Path 기본값(⑤)** 을 근거(ADR) · 테스트 전략 · 학습 문서와 함께 묶은 것.

---

## A. AX(에이전트 작업 방식) 쪽

| 유형 | 대표 | 잘하는 것 | 한계 |
|---|---|---|---|
| ① 공통 규약(표준) | [AGENTS.md](https://infoq.com/news/2025/08/agents-md/) (2025-12 Linux Foundation 산하 이관), [Agent Skills `SKILL.md`](https://agentskills.io/) (2025-12 공개 스펙) | 여러 에이전트가 읽는 사실상 표준 | 형식만 있고 내용은 없음 |
| ② 작업 절차 스킬 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (약 24개, Google 엔지니어링 관행 기반) | 단계 · 검증 관문 · "핑계 차단" 표 | *어떻게 일하나*만 있고 *무엇을 고르나*(설계 기본값)는 없음 |
| ③ 명세 중심 개발 | [GitHub Spec Kit](https://github.github.com/spec-kit/) (`constitution.md`, 30+ 에이전트), [BMAD](https://www.augmentcode.com/guides/bmad-method-ai-development), Kiro steering(`product.md` · `tech.md` · `structure.md`) | 프로젝트 원칙 문서 + 명세와 원칙의 정합성 검사 | 원칙을 **프로젝트마다 새로 씀**. 미리 준비된 설계 묶음 없음 |
| ④ 규칙 · 스킬 모음 | [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules), [antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) (1400+), 각종 ADR 스킬 | 스택별 규칙이 풍부 | 근거 · 트레이드오프가 거의 없고 품질 편차가 큼. 테스트 빈약 |
| ⑤ Golden Path | [Spotify · Netflix Paved Road](https://redhat.com/en/topics/platform-engineering/golden-paths) | "강한 기본값 + 벗어날 길" 원칙 | 회사 내부용이라 공개본이 없음 |

신호:
- [Thoughtworks Radar](https://www.thoughtworks.com/radar/techniques/curated-shared-instructions-for-software-teams) (2026-04 기준 Adopt) — 팀이 함께 관리하는 공유 지침. 개인이 프롬프트를 각자 쓰는 것은 안티패턴. 지침을 서비스 템플릿에 넣어 새 저장소가 물려받게 하라.
- 같은 Radar — 검토 안 한 외부 스킬 재사용은 공급망 보안 위험.
- 정본 하나에서 도구별 파일을 생성하는 도구: [ruler](https://github.com/DVisionPRO/ruler), [rulesync](https://raw.githubusercontent.com/dyoshikawa/rulesync/HEAD/README.md).

## B. 설계 내용 쪽

| 영역 | 대표 | 형식 | 배울 점 |
|---|---|---|---|
| 품질 관점 | [Google Cloud Well-Architected](https://docs.cloud.google.com/architecture/framework) (6개 기준 + AI/ML 관점), AWS · Azure 동류 | 기준별 원칙 + 점검 질문 | 킥오프 리뷰 체크리스트로 적합 |
| 시스템 설계 | [system-design-primer](https://www.star-history.com/donnemartin/system-design-primer) (약 37만 스타) | 주제별 설명 + 트레이드오프 | 학습용 최고, 기본값은 없음 |
| 서버 · 분산 | [microservices.io](https://microservices.io/patterns/), [Patterns of Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/) | **패턴 언어**: 상황 → 문제 → 고려할 힘 → 해법 → 결과, 패턴 간 연결 | 이 선택이 다음 어떤 결정을 부르는지 연결됨 |
| API | [Google AIP](https://docs.cloud.google.com/apis/design), [Zalando](https://opensource.zalando.com/restful-api-guidelines/), [Microsoft](https://devblogs.microsoft.com/microsoft365dev/rest-api-design-guidelines/) | **번호 붙은 규칙 + MUST/SHOULD/MAY** | 2026 연구: 너무 커서 회사마다 자체판을 만든다 ([arxiv](https://arxiv.org/html/2601.16705v1)) |
| 프론트 | [Bulletproof React](https://github.com/zilurrane/bulletproof-react), [Feature-Sliced Design](https://github.com/feature-sliced) (+ 린터 Steiger), [patterns.dev](https://patterns.dev/) | 참고 구현 / 방법론 + 린터 / 패턴 목록 | patterns.dev는 "목록이지 체크리스트가 아니다". FSD는 규칙을 도구로 강제 |
| 테스트 | 피라미드(Cohn · Fowler), 트로피(Dodds), 허니콤(Spotify), [web.dev](https://web.dev/articles/ta-strategies) | 모양별 모델 | [Fowler](https://martinfowler.com/articles/2021-test-shapes.html): 논쟁의 상당 부분이 "단위 테스트" 정의 차이. 시스템 유형별로 고를 문제 |
| 문서화 | [arc42](https://arc42.org/overview), C4, Nygard · MADR ADR | 문서 틀 + 다이어그램 + 결정 기록 | 새 프로젝트에 넘길 산출물 템플릿 |
| DB | Use The Index, Luke · PostgreSQL wiki "Don't Do This" *(검색으로 미확인)* | 안티패턴 목록 | 에이전트 규칙으로 바꾸기 가장 쉬움 |

공통점:
1. **목록형 vs 의견형으로 갈린다.** 목록형은 선택지만, 의견형은 한 영역만. 영역을 가로지르는 일관된 기본값은 없다.
2. **회사 가이드는 너무 크다.** → 작고 큐레이션된 형태여야 한다.
3. **강제되지 않는 규칙은 무너진다.** → 규칙 ID + 검증 수단.
4. **학습 자료와 적용 자료가 분리돼 있다.** → 한 설계에 둘 다.

---

## 반영 결정

| 가져온 것 | 출처 | 우리 쪽 형태 |
|---|---|---|
| 정본 1개 + 도구별 파일 생성 | ruler · rulesync | `AGENTS.md` · `SKILL.md` 정본, 도구별 파일은 어댑터 |
| 필요할 때 펼쳐 읽기 | Agent Skills, Kiro 주의사항 | `SKILL.md`는 짧게, 상세는 참조 문서로 |
| ADR 생명주기 | MADR, Vercel ADR skill | proposed → accepted → superseded / deprecated, 옛 결정은 지우지 않음 |
| 패턴 언어 형식 | microservices.io | 학습 문서(알기) 구조 |
| 규칙 ID + 강도 | Zalando, Google AIP | `PREFIX-NNN MUST …` |
| 규칙 ↔ 검증 수단 | FSD Steiger | 규칙마다 "무엇으로 확인하나" |
| 점검 질문 | Well-Architected | 킥오프 플레이북 |
| 시스템 유형별 테스트 모양 | 테스트 모양 논쟁 | 테스트 전략 기본값 |
| 원칙 문서를 미리 채워 생성 | Spec Kit constitution, Golden Path | 채택한 설계 목록 → 프로젝트 `AGENTS.md` |
| 스킬 자체도 eval | Tessl 리뷰 | (후순위) 스킬별 시나리오 검증 |
