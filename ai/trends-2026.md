# 2026년 흐름

2026년 12월에 원문을 읽고 정리했습니다. 회사가 낸 자료는 자기 제품에 유리하게 쓰였을 수 있어 누가 냈는지 함께 적습니다.

| 날짜 | 무슨 일 | 낸 곳 |
|---|---|---|
| 1월 21일 | 개발자는 일의 약 60%에 AI를 쓰지만, 완전히 맡기는 일은 0~20%라는 보고서 [1] | Anthropic |
| 2월 5일 | 코딩 에이전트의 컨텍스트를 규칙, 도구, 스킬로 나눠 정리한 글 [2] | Thoughtworks |
| 2월 11일 | 직접 쓴 코드 없이 5개월 동안 약 100만 줄을 만든 과정과, 그걸 버티게 한 구조 [3] | OpenAI |
| 3월 16일 | 매일 업무에 AI를 쓰는 개발자 58%. 전년 설문은 47% [4] | Stack Overflow |
| 4월 2일 | 하네스를 "미리 알려 주는 것"과 "하고 나서 잡아내는 것"으로 나눈 글 [5] | Thoughtworks |
| 7월 28일 | MCP가 세션을 없애고 상태 없는 구조로 바뀜 [6] | MCP |

## 읽고 나서

**많이 쓰지만 맡기지는 않는다.** 60%와 0~20%의 차이가 올해를 가장 잘 보여 준다고 생각합니다. 병목은 코드를 쓰는 속도가 아니라 결과를 확인하는 쪽에 있습니다. Stack Overflow 설문에서도 AI만으로 배운다는 답은 1%였고, 58%는 공식 문서를 같이 본다고 했습니다.

**관심이 프롬프트에서 환경으로 옮겨 갔다.** 문장을 잘 쓰는 법보다 무엇을 읽히고, 무엇으로 막고, 무엇으로 확인하느냐를 다루는 글이 많았습니다. [컨텍스트](context-engineering.md)와 [하네스](harness-engineering.md) 노트에 따로 적었습니다.

**빨라진 만큼 안정성을 따로 챙겨야 한다.** 2025년 DORA 보고서는 AI 도입이 처리량에는 도움이 되지만 배포 안정성과는 여전히 반대로 움직인다고 봤습니다 [7]. 테스트와 리뷰가 느린 팀은 AI를 붙이면 그 문제가 더 크게 드러납니다.

## 출처

1. [Eight trends defining how software gets built in 2026](https://claude.com/blog/eight-trends-defining-how-software-gets-built-in-2026)
2. [Context Engineering for Coding Agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html)
3. [Harness engineering](https://openai.com/index/harness-engineering/)
4. [Domain expertise still wanted](https://stackoverflow.blog/2026/03/16/domain-expertise-still-wanted-the-latest-trends-in-ai/). 2026년 2월, 응답자 약 900명
5. [Harness engineering for coding agent users](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)
6. [The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
7. [2025 DORA 보고서 소개](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
