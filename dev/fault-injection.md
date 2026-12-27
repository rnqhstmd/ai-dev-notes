# 장애를 일부러 내 보는 테스트

[realtime-chat](https://github.com/rnqhstmd/realtime-chat) 설계서에는 "Redis가 끊겨도 복구된다"고 적혀 있었습니다. 코드도 그렇게 짰지만 정말 그런지는 확인한 적이 없었습니다. 그래서 앱과 DB, Redis 사이에 [Toxiproxy](https://github.com/Shopify/toxiproxy)를 두고 연결을 끊어 봤습니다.

| 낸 장애 | 확인한 것 |
|---|---|
| 처리 중인 워커를 멈춤 | 다시 켜면 확인 응답을 못 받은 메시지를 가져와 처리한다 |
| DB 연결을 끊음 | 저장이 정해진 시간 안에 실패하고, 복구되면 다시 저장된다 |
| Redis 연결을 끊음 | 이벤트는 계속 저장되고 outbox에 쌓였다가, 복구되면 빠짐없이 발행된다 |

## 복구가 되는 이유

장애 대응 코드를 따로 넣은 것이 아니라 순서를 지킨 결과입니다.

- **발행에 성공한 뒤에** outbox에 발행했다고 표시한다. 중간에 죽으면 다시 보낸다.
- **DB 커밋이 끝난 뒤에** 메시지를 처리했다고 알린다. 그 전에 죽으면 다시 받는다.

둘 다 "잃느니 두 번 하는 쪽"을 고른 것입니다. 그래서 받는 쪽이 중복을 걸러야 합니다. [이벤트 소싱 노트](event-sourcing.md)의 `seq` 비교가 그 역할을 합니다.

## 한계

JVM 하나에서 워커만 껐다 켠 것이라, 서버 여러 대 중 하나가 죽는 상황과 같지는 않습니다. 락이 몰리는 상황도 재현하지 않았습니다.

자료: [장애 주입 테스트 설계서](https://github.com/rnqhstmd/realtime-chat/blob/main/docs/design/2026-06-01-fault-injection-tests-design.md)
