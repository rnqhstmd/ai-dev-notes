# ai-dev-notes

AI로 개발하면서 찾아본 흐름과, 프로젝트에서 부딪힌 개발 문제를 정리한 노트입니다.

2026년 12월에 그동안의 커밋, 설계 문서, 블로그 글을 다시 읽고 한 번에 정리했습니다. 달마다 무엇을 했는지는 [2026년 기록](2026.md)에 있습니다.

## AI로 개발하기

| 노트 | 내용 |
|---|---|
| [2026년 흐름](ai/trends-2026.md) | 올해 나온 보고서와 설문, 표준 변화를 날짜와 출처로 정리 |
| [컨텍스트 엔지니어링](ai/context-engineering.md) | 에이전트에게 무엇을 읽히고 무엇을 빼는가 |
| [하네스 엔지니어링](ai/harness-engineering.md) | 부탁이 아니라 장치로 막는 법. 훅, 테스트, 권한 |
| [계획과 TDD](ai/plan-and-tdd.md) | 스펙을 어디까지 쓰고, 테스트를 왜 먼저 쓰는가 |
| [여러 에이전트로 일하기](ai/multi-agent.md) | 나눌 때 얻는 것과 드는 비용, 교차 리뷰로 찾은 버그 |
| [MCP와 Skills](ai/mcp-and-skills.md) | 둘이 푸는 문제가 어떻게 다른가 |

## 프로젝트에서 배운 것

| 노트 | 나온 곳 |
|---|---|
| [재시도, 트랜잭션, 벌크헤드의 순서](dev/retry-transaction-bulkhead.md) | [wherewego](https://github.com/rnqhstmd/wherewego) |
| [SSE를 만들고 다시 뺀 이유](dev/sse-downgrade.md) | [wherewego](https://github.com/rnqhstmd/wherewego) |
| [이벤트 소싱과 시점 복원](dev/event-sourcing.md) | [realtime-chat](https://github.com/rnqhstmd/realtime-chat) |
| [장애를 일부러 내 보는 테스트](dev/fault-injection.md) | [realtime-chat](https://github.com/rnqhstmd/realtime-chat) |
| [CRDT로 동시 편집 합치기](dev/crdt-rga.md) | [Ieum](https://github.com/rnqhstmd/Ieum) |

Kafka, Elasticsearch, 동시성 제어는 [블로그](https://rnqhstmd.github.io)에 따로 썼습니다.
