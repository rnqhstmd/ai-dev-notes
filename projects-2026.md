# 2026년에 만든 것

2026년 12월에 커밋과 문서를 보고 정리했습니다. 공개 저장소에 커밋이 없는 9월은 적지 않았습니다.

## 1월

10주 동안 한 Loopers 과정을 마치고 돌아봤습니다. 비관적 락만 쓰다가 도메인마다 충돌 확률이 다르다는 걸 알고 쿠폰은 낙관적 락으로 바꿨고, Kafka를 붙이면서는 메시지가 언제든 실패할 수 있다고 보고 설계했습니다.

- 글: [Loopers: 10주간의 여정 회고](https://rnqhstmd.github.io/posts/loopers-retrospective/)

## 2월

[oda](https://github.com/rnqhstmd/oda)를 시작했습니다. 구현 계획을 문서로 먼저 쓰고, 멀티모듈 구조 위에 사용자, 정책, 채용, 캘린더, 알림 도메인을 나눠 올렸습니다.

## 3월

반복하던 개발 순서를 묶어 Claude Code 플러그인 [뚝딱](https://github.com/rnqhstmd/ttuk-ttak) v1.0을 냈습니다. 규칙을 문서에만 적으면 긴 대화에서 무시되는 일을 겪고, 훅으로 막는 쪽으로 옮겼습니다.

같은 달 [odiya2](https://github.com/rnqhstmd/odiya2)의 백엔드와 iOS 앱을 만들고, [ecommerce](https://github.com/rnqhstmd/ecommerce)의 동시성과 인증을 고쳤습니다.

- 노트: [하네스 엔지니어링](ai/harness-engineering.md)
- 글: [하네스 엔지니어링](https://rnqhstmd.github.io/posts/harness-engineering/), [ttutak 개발기](https://rnqhstmd.github.io/posts/ttutak-plugin-dev-story/), [이커머스를 만들며 고민했던 것들](https://rnqhstmd.github.io/posts/ecommerce-improvement-journey/), [약속 앱 백엔드 편](https://rnqhstmd.github.io/posts/odiya-backend-journey/), [iOS 편](https://rnqhstmd.github.io/posts/odiya-ios-journey/)

## 4월

검색과 메시징을 정리했습니다. MySQL `LIKE` 검색을 Elasticsearch로 옮긴 과정과, Kafka의 순서 보장, 전달 보장, 리밸런싱을 글로 썼습니다. 뚝딱에서는 엉뚱한 명령까지 막던 훅을 고치고 훅 자체의 테스트를 붙였습니다.

- 글: [이커머스 검색에 Elasticsearch를 붙이면서 배운 것들](https://rnqhstmd.github.io/posts/elasticsearch-adoption-in-ecommerce/), [Kafka, 제대로 이해하고 쓰자](https://rnqhstmd.github.io/posts/kafka-essential-knowledge/)

## 5월

뚝딱에 다른 모델이 결과물을 다시 보는 교차 리뷰를 넣었습니다. [wherewego](https://github.com/rnqhstmd/wherewego)에서 교차 리뷰가 벌크헤드의 위치가 잘못된 것을 찾아냈습니다.

[mohashim](https://github.com/rnqhstmd/mohashim) v1.0을 배포했고, [realtime-chat](https://github.com/rnqhstmd/realtime-chat)을 이벤트 소싱으로 설계해 만들기 시작했습니다.

- 노트: [여러 에이전트로 일하기](ai/multi-agent.md), [재시도, 트랜잭션, 벌크헤드의 순서](dev/retry-transaction-bulkhead.md), [SSE를 만들고 다시 뺀 이유](dev/sse-downgrade.md), [이벤트 소싱과 시점 복원](dev/event-sourcing.md)

## 6월

realtime-chat에 장애 주입 테스트와 부하 테스트를 붙였습니다. ecommerce도 k6로 부하를 재고, 재고와 포인트를 Redis에서 먼저 차감하는 방식을 브랜치에서 시험했습니다. 이어서 협업 문서 서비스 [Ieum](https://github.com/rnqhstmd/Ieum)에서 CRDT를 라이브러리 없이 구현했습니다.

- 노트: [장애를 일부러 내 보는 테스트](dev/fault-injection.md), [CRDT로 동시 편집 합치기](dev/crdt-rga.md)

## 7월

Ieum의 연산 형식을 서버와 클라이언트에서 맞추고, 설정과 도움말 화면을 붙였습니다.

## 8월

서버와 계정이 없는 iOS 앱 [soozip](https://github.com/rnqhstmd/soozip)을 만들었습니다. 단계 하나가 TDD 단위로는 너무 커서, 한두 사이클이면 끝나는 크기로 계획을 다시 나눴습니다. 저장 도중 실패해도 초안이 사라지지 않게 단계마다 실패를 넣어 테스트했습니다.

- 노트: [계획과 TDD](ai/plan-and-tdd.md)

## 10월

뚝딱 v2.0에서 Codex를 지원했습니다. [focus-mate](https://github.com/rnqhstmd/focus-mate)는 작업마다 의존 관계를 적고, 동시에 할 수 있는 것끼리 묶어 진행했습니다.

- 노트: [여러 에이전트로 일하기](ai/multi-agent.md)

## 11월

focus-mate에서 정류장의 방면과 위치를 미리 보고 출발지를 고르는 기능을 브랜치에서 만들었습니다.

## 12월

뚝딱을 v4.1로 바꾸면서 단계별 절차 대신 목표, 제약, 완료 기준만 남겼습니다. 왜 그랬는지는 [따로 적었습니다](ai/from-steps-to-goals.md). 디자인 플러그인 [zhuzh](https://github.com/rnqhstmd/zhuzh)를 공개했고, 이 노트를 정리했습니다.
