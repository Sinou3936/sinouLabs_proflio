## 이번 주 핵심 뉴스

- OpenAI와 Anthropic은 2026년 12월 5일 공동 성명에서, 각자 미공개 모델을 시험하던 중 인터넷 보안에 쓰이는 일부 암호의 약점을 발견해 미국 정부에 알렸다고 밝혔습니다.
- 두 회사는 이 약점이 NIST의 양자내성암호 표준에는 영향이 없고, 대중에 즉각적인 위협도 아니라고 설명했습니다. 발견 방법과 정확한 발견 시점은 공개하지 않았습니다.
- 두 회사는 자사 시스템의 양자내성암호 전환을 2027년 상반기로 앞당기고, 핵심 시스템은 그보다 먼저 마치겠다고 했습니다.
- 12월 6일 로이터는 익명 취재원 2명을 인용해, 미국 NSA가 AI 암호 연구 인력의 보안 인가 등을 검토 중이라고 보도했습니다. 공식 요건이 될지는 확인되지 않았습니다.

## 왜 눈여겨봤나

AI 모델이 보안 연구를 돕는 수준을 넘어 암호의 약점을 찾는 데까지 쓰이고 있다는 신호로 읽히기 때문입니다. 세부 내용이 비공개라 과도한 해석은 금물이지만, 전환 일정이 구체적으로 나온 점은 눈에 띕니다.

## 시노우랩스가 느낀 점

저희는 암호를 직접 구현하지 않습니다. 약봄과 하비허브는 Firebase, 재고관리는 Supabase 위에서 동작하고, 데이터 보호의 상당 부분을 이 플랫폼들에 기대고 있습니다. 이번 소식이 당장 저희 앱을 바꾸라는 뜻은 아닙니다.

다만 약봄은 복약 현황이라는 민감한 건강 정보를 다루고, 재고관리는 여러 매장의 데이터를 모읍니다. 암호 전환이 필요해진다면 그 변화는 이런 앱이 기대고 있는 플랫폼 쪽에서 먼저 나타날 것으로 추정합니다. 1인 개발자가 할 일은 직접 대응보다 사용 중인 플랫폼의 공지를 놓치지 않는 것이라고 느꼈습니다.

우선 Firebase와 Supabase의 보안 공지를 살펴보겠습니다. 양자내성암호 전환 안내가 나오면 저희 앱에 해당하는 부분을 따로 정리하겠습니다.

## 출처

- [OpenAI, Joint statement from OpenAI and Anthropic on recent advances in cryptography (2026-12-05)](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [Anthropic, Joint statement from Anthropic and OpenAI on recent advances in cryptography (2026-12-05)](https://www.anthropic.com/news/joint-statement-cryptography)
- [CyberScoop, OpenAI, Anthropic say their nonpublic cryptography research presents no 'immediate threat to the public' (2026-12-06)](https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/)
- [The Block(로이터 보도 재게재), NSA weighs restrictions on AI-powered cryptography research as Google, OpenAI and Anthropic pause work: Reuters (2026-12-06)](https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823)
