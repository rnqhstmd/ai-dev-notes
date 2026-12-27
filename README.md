# ai-dev-notes

AI로 개발하면서 찾아본 흐름과, 프로젝트에서 부딪힌 개발 문제를 정리한 노트입니다.

2026년 12월에 한 번에 정리했습니다. 트렌드 글에는 원문 출처를 달았고, 프로젝트 노트는 그동안의 커밋과 설계 문서를 바탕으로 썼습니다.

## 2026년 월별 트렌드

| 월 | 주제 | 다루는 것 |
|---|---|---|
| 1월 | [코딩 에이전트를 어디서 돌릴까](2026/01-agent-sandbox.md) | 격리 환경, 네트워크 허용 목록 |
| 2월 | [사람이 코드를 안 쓰면 무엇을 하나](2026/02-harness-engineering.md) | 하네스 엔지니어링, 숨겨 둔 테스트 |
| 3월 | [보안 스캐너가 뚫리자 벌어진 일](2026/03-supply-chain.md) | Trivy, LiteLLM, Axios 공급망 공격 |
| 4월 | [27년 된 버그를 AI가 찾았다](2026/04-ai-finds-vulnerabilities.md) | Claude Mythos, 패치 속도 |
| 5월 | [AI 코딩 도구도 쓴 만큼 낸다](2026/05-ai-cost.md) | Copilot 종량제, 토큰 비용 |
| 6월 | [쓰던 모델이 하루아침에 사라졌다](2026/06-model-dependency.md) | 수출 통제, 공개 모델, 대체 모델 |
| 7월 | [MCP가 세션을 버렸다](2026/07-stateless-mcp.md) | 상태 없는 규약, 로드 밸런싱 |
| 8월 | [에이전트에게 어디까지 맡길까](2026/08-agent-autonomy.md) | 자동 승인, Hugging Face 침해 사건 |
| 9월 | [Java 27, 코드를 안 고쳐도 달라지는 것](2026/09-java-27.md) | G1 기본값, 객체 헤더, 양자내성 TLS |
| 10월 | [PostgreSQL 19는 왜 늦어졌나](2026/10-postgres-19-delay.md) | 취약점 신고 폭증, 19의 새 기능 |
| 11월 | [PR 승인까지 에이전트가 한다면](2026/11-agent-approvals.md) | Claude Ship, 승인 정책 |
| 12월 | [암호 기술에서 약점이 나왔다는 발표](2026/12-cryptography.md) | 알려진 것과 아닌 것, 전환 준비 |

## AI로 개발하기

| 노트 | 내용 |
|---|---|
| [단계를 정해 주던 플러그인이 목표만 주게 되기까지](ai/from-steps-to-goals.md) | 플러그인을 만들며 모델에게 어디까지 맡길지 고민한 기록 |
| [컨텍스트 엔지니어링](ai/context-engineering.md) | 에이전트에게 무엇을 읽히고 무엇을 빼는가 |
| [하네스 엔지니어링](ai/harness-engineering.md) | 에이전트가 규칙을 어길 때 훅, 테스트, 권한으로 막기 |
| [루프 엔지니어링](ai/loop-engineering.md) | 에이전트를 반복해서 돌릴 때 언제 멈출지 정하기 |
| [그래프 엔지니어링](ai/graph-engineering.md) | 루프 다음으로 나온 말. 여러 에이전트가 일을 나누는 구조 |
| [계획과 TDD](ai/plan-and-tdd.md) | 스펙을 어디까지 쓰고, 테스트를 왜 먼저 쓰는가 |
| [여러 에이전트로 일하기](ai/multi-agent.md) | 토큰 비용과 교차 리뷰로 찾은 버그 |
| [MCP와 Skills](ai/mcp-and-skills.md) | 둘의 차이와 7월 MCP 규격 변경 |

## 프로젝트에서 배운 것

| 노트 | 나온 곳 |
|---|---|
| [재시도, 트랜잭션, 벌크헤드의 순서](dev/retry-transaction-bulkhead.md) | [wherewego](https://github.com/rnqhstmd/wherewego) |
| [SSE를 만들고 다시 뺀 이유](dev/sse-downgrade.md) | [wherewego](https://github.com/rnqhstmd/wherewego) |
| [이벤트 소싱과 시점 복원](dev/event-sourcing.md) | [realtime-chat](https://github.com/rnqhstmd/realtime-chat) |
| [장애를 일부러 내 보는 테스트](dev/fault-injection.md) | [realtime-chat](https://github.com/rnqhstmd/realtime-chat) |
| [CRDT로 동시 편집 합치기](dev/crdt-rga.md) | [Ieum](https://github.com/rnqhstmd/Ieum) |

Kafka, Elasticsearch, 동시성 제어는 [블로그](https://rnqhstmd.github.io)에 따로 썼습니다.

올해 만든 프로젝트는 [2026년에 만든 것](projects-2026.md)에 달마다 적었습니다.
