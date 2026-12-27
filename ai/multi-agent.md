# 여러 에이전트로 일하기

## 비용부터

Anthropic의 조사 시스템은 에이전트 하나를 쓸 때보다 내부 평가에서 90.2% 나았습니다. 대신 토큰을 일반 대화의 약 15배 썼습니다 [1]. 초기에는 간단한 질문에 하위 에이전트를 50개나 띄우는 문제도 있었습니다.

이 결과는 서로 기다릴 필요가 없는 조사에서 나온 것입니다. 같은 파일을 여럿이 고치는 개발에 그대로 가져오면 안 됩니다.

## 만드는 쪽과 따지는 쪽

개발에서 효과를 본 것은 구현을 나누는 것보다 검토를 떼어 내는 쪽이었습니다. 코드를 쓴 에이전트는 자기 가정을 다시 의심하지 않습니다.

[wherewego](https://github.com/rnqhstmd/wherewego)를 만들 때 Claude로 쓴 코드를 Codex에게 다시 보게 해서 두 가지를 찾았습니다.

- 커넥션 풀을 지키려고 넣은 벌크헤드가 풀을 쓴 다음에야 동작하고 있었습니다 [2]. 테스트는 통과하고 있었습니다. 자세한 내용은 [재시도, 트랜잭션, 벌크헤드의 순서](../dev/retry-transaction-bulkhead.md)에 있습니다.
- SSE 첫 메시지 전송이 실패하면 연결 객체가 정리되지 않고 5분 동안 남았습니다 [3].

## 동시에 돌릴 때

[focus-mate](https://github.com/rnqhstmd/focus-mate)는 작업마다 먼저 끝나야 하는 작업을 적고, 거기서 동시에 할 수 있는 묶음을 뽑았습니다 [4]. 해 보니 의존 관계만으로는 부족했습니다.

- 데이터 의존이 없어도 같은 파일을 만지면 순서대로 합칩니다.
- 작업마다 워크트리, 시뮬레이터, 빌드 폴더를 따로 씁니다.

## 출처

1. [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), Anthropic, 2025-06-13
2. [wherewego c301cd5](https://github.com/rnqhstmd/wherewego/commit/c301cd5)
3. [wherewego f607108](https://github.com/rnqhstmd/wherewego/commit/f607108)
4. [focus-mate 작업 계획](https://github.com/rnqhstmd/focus-mate/blob/main/.dev/plan.md)
