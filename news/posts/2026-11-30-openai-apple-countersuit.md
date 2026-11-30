## 이번 주 핵심 뉴스

- OpenAI가 2026년 11월 27일(현지 시간) Apple을 상대로 반소를 냈습니다. Apple이 7월 10일 캘리포니아 북부 연방지방법원에 먼저 낸 영업비밀 소송에 맞선 것입니다.
- OpenAI는 Apple이 양사 공통 협력업체에 OpenAI 기기 작업을 하지 말라고 압박했다고 주장합니다. Bloomberg를 인용한 TNW에 따르면 Apple은 협력업체에 OpenAI 프로젝트와 참여한 전직 Apple 직원을 알리게 했고, 한 업체는 OpenAI 작업을 야간으로 옮겼다고 합니다.
- OpenAI에서 일하다 Apple로 돌아간 직원이 OpenAI의 제품 계획과 협력업체 정보를 넘겼다는 주장도 담겼습니다. 모두 OpenAI 측 주장이며 법원 판단은 아닙니다.
- Apple은 보도 시점까지 반소에 대한 입장을 내지 않았습니다.

## 왜 눈여겨봤나

두 회사는 ChatGPT를 iPhone에 넣기로 손잡았지만, OpenAI가 Jony Ive의 디자인 스튜디오 io를 인수하고 자체 기기를 준비하면서 경쟁 관계가 됐습니다. 협력자가 경쟁자로 바뀌는 흐름이 법정 다툼으로 드러난 사례라서 골랐습니다.

## 시노우랩스가 느낀 점

소송의 시비를 가릴 입장은 아니지만 큰 회사들의 관계가 바뀔 때 그 위에 올라탄 작은 서비스가 영향을 받기 쉽다는 점은 남의 일이 아니라고 느꼈습니다. 하비허브는 Firebase와 Gemini 위에, 약봄은 Firebase 위에 있어 한 사업자의 정책 변화가 곧 서비스에 닿습니다.

그래서 의존 지점을 점검해 볼 만하다고 생각합니다. 재고관리는 Drift 로컬 DB에 Supabase를 더했고, CheckInApp은 SQLite로 PC에 기록하는 구조라 데이터가 한 클라우드에만 있지는 않습니다. 하비허브는 AI 호출부가 특정 모델에 묶여 있지 않은지 살펴볼 만합니다.

## 출처

- [Engadget, OpenAI countersues Apple and accuses it of stealing trade secrets (2026-11-27)](https://www.engadget.com/2329747/openai-countersues-apple-and-accuses-it-of-stealing-trade-secrets/)
- [The Decoder, OpenAI countersues Apple over trade secret theft and alleged coercion of shared suppliers (2026-11-27)](https://the-decoder.com/openai-countersues-apple-over-trade-secret-theft-and-alleged-coercion-of-shared-suppliers/)
- [The Next Web, OpenAI countersues Apple over supplier pressure and devices (2026-11-27)](https://thenextweb.com/news/openai-countersues-apple-suppliers-pressure-devices)
- [MacRumors, Apple sues OpenAI (2026-07-10)](https://www.macrumors.com/2026/07/10/apple-sues-openai/)
- [JURIST, Apple challenges OpenAI's hardware push in trade-secret lawsuit (2026-07)](https://www.jurist.org/news/2026/07/apple-challenges-openais-hardware-push-in-trade-secret-lawsuit/)
