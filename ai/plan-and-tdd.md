# 계획과 TDD

## 스펙은 어디까지 쓰나

스펙 주도 개발은 코드보다 요구사항과 설계를 먼저 쓰고, 에이전트가 그걸 따라 구현하게 하는 방식입니다. Böckeler는 도구 세 개를 써 보고 두 가지를 지적했습니다 [1].

- 작은 버그 하나에 사용자 스토리 4개와 인수 조건 16개가 나왔습니다. 일의 크기와 절차의 크기가 맞지 않았습니다.
- 스펙을 자세히 써도 에이전트가 전부 따르지는 않았습니다.

그래서 뚝딱은 작업 크기에 따라 다르게 합니다. 한두 파일의 분명한 수정은 짧은 계획만 보여 주고 바로 합니다. 권한이나 저장 데이터를 건드리면 계획을 다른 에이전트가 먼저 따져 보고, 승인을 받은 뒤 코드를 바꿉니다.

## 테스트를 먼저 쓰는 이유

에이전트에게 구현과 테스트를 한꺼번에 시키면, 이미 쓴 코드에 맞춰 통과하는 테스트를 만들기 쉽습니다. 실패를 먼저 확인하면 그 테스트가 정말 무언가를 검사하는지 알 수 있습니다.

Anthropic은 긴 작업을 맡길 때 기능 목록 200여 개를 모두 "실패"로 적어 두고 시작했습니다. 테스트를 지우거나 고치지 못하게 하고, 한 번에 기능 하나만 하게 했습니다. 그러지 않으면 한꺼번에 다 하려 하거나, 덜 됐는데 끝났다고 선언했다고 합니다 [2].

## 나누는 크기

[soozip](https://github.com/rnqhstmd/soozip)에서는 처음에 계획을 단계 단위로 짰습니다. 실제로 해 보니 한 단계에 TDD 사이클이 6~9번 들어갔고, 매번 어디부터 할지 다시 정해야 했습니다. 사이클 한두 번이면 끝나는 크기로 다시 나누고, 각 단위에 테스트로 확인되는지, 실기기가 필요한지를 적었습니다.

다시 나누면서 알게 된 것도 있습니다. 에디터의 확인 항목 9개가 모두 실기기를 기다리고 있었는데, 정말 실기기가 필요한 것은 프레임 속도 하나였습니다 [3].

## 출처

1. [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), Thoughtworks, 2025-10-15
2. [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Anthropic, 2025-11-26
3. [soozip v1 로드맵](https://github.com/rnqhstmd/soozip/blob/main/docs/plans/2026-08-11-00-tdd-roadmap-v1.md)
