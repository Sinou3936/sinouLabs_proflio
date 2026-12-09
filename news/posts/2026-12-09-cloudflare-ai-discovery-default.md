## 이번 주 핵심 뉴스

- Cloudflare는 2026년 12월 8일 공식 블로그에서 "Share site and page insights" 설정을 기본으로 켠다고 밝혔습니다. 신규 사이트는 12월 8일 가입 시점부터, 기존 사이트는 2027년 1월 15일부터 적용됩니다.
- 공유 대상은 페이지 존재 여부, 정상 로딩 여부, 페이지 종류, 변경 여부, 국가별 관심도 같은 정보입니다. 페이지 본문과 방문자의 IP·쿠키·계정 정보는 제외되며, 구독 해지 링크처럼 한 사람만 쓰는 주소도 걸러낸다고 합니다.
- Cloudflare는 네트워크의 약 1%에서 진행한 시범 운영에서 OpenAI가 이전에 보지 못한 웹 페이지 수억 건을 찾아 색인했다고 밝혔습니다.
- 대시보드의 Agent Readiness > Overview에서 도메인별로 끌 수 있습니다. 꺼도 크롤러가 차단되지는 않고, 정보 공유만 멈춥니다.

## 왜 눈여겨봤나

검색·AI 서비스가 웹 페이지를 찾는 경로가 링크를 따라가는 크롤링에서 인프라 업체의 신호 공유로까지 넓어지는 흐름으로 보입니다(추정). 운영자가 따로 고르지 않으면 무엇이 밖으로 나갈지를 기본값이 정하게 된다는 점이 눈에 띄었습니다.

## 시노우랩스가 느낀 점

약봄, 하비허브, 재고관리, CheckInApp은 모두 앱 형태라 이번 설정과 직접 닿는 부분은 적다고 봅니다. 다만 앱 소개 페이지나 블로그를 Cloudflare에 둔다면 1월 15일 전에 이 설정부터 확인하겠습니다.

하비허브처럼 취미 기록을 나누는 커뮤니티가 웹에 공개 주소를 열게 된다면, 어떤 주소를 공개할지 먼저 정해 두는 일이 중요하다고 느꼈습니다. 약봄처럼 가족이 복용 현황을 확인하는 앱도 웹 페이지를 둔다면 그 안에 무엇이 보이는지 한 번 더 살펴보겠습니다.

## 출처

- [Cloudflare Blog, Making sites using Cloudflare easier to find (2026-12-08)](https://blog.cloudflare.com/ai-discovery/)
- [Cloudflare Docs, Agent Readiness: Page insights (2026-12-08 갱신)](https://developers.cloudflare.com/agent-readiness/features/page-insights/)
- [NeoTeo, Cloudflare AI Discovery Default: Dates, Data, Opt-Out (2026-12-08)](https://www.neoteo.com/en/cloudflare-ai-discovery-default-new-sites-join-dec-8-existing-sites-jan-15)
