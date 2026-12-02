## 이번 주 핵심 뉴스

- AWS가 2026년 11월 30일 re:Invent에서 "1분 안에 웹 앱을 배포"를 내세운 새 Amplify를 공개했습니다. 호스팅, PostgreSQL 데이터베이스, 인증, 자동 생성 Data API를 한 서비스로 묶었고, 프론트엔드와 백엔드 변경을 함께 배포합니다.
- Basic 플랜은 월 $0에 기간 제한이 없고(앱 25개, 백엔드 2개까지), 정액 플랜은 월 $20(Pro)부터입니다. 초과 사용은 기본으로 꺼져 있고, 켜면 개발자가 정한 상한까지만 과금됩니다.
- Amplify는 코드를 직접 쓰지 않고, Kiro·Claude Code·Codex 같은 코딩 에이전트가 만든 앱의 배포와 운영을 맡습니다. 한도에 닿으면 컴퓨팅이 멈추고 서버 렌더링 페이지와 DB 요청이 오류를 냅니다.
- Flutter 등 모바일 앱 지원 여부는 공식 자료에서 확인하지 못했습니다.

## 왜 눈여겨봤나

기능보다 "정액제 + 사용자가 정하는 지출 상한"이라는 요금 방식이 눈에 띄었습니다. 클라우드를 쓰는 1인 개발자에겐 기능 부족보다 예상 밖 청구서가 더 큰 부담이기 때문입니다.

## 시노우랩스가 느낀 점

시연 버전인 재고관리 앱은 Drift와 Supabase로 여러 매장의 재고를 모으는 구조라, 호스팅·Postgres·인증을 한 번에 묶은 이번 발표는 같은 과제를 다르게 푼 사례로 읽혔습니다. 다만 Amplify로 옮기겠다는 이야기는 아닙니다. 모바일 지원이 확인되지 않았기 때문입니다. 배울 점은 "백엔드를 고를 때 기능표와 함께 비용 상한을 어떻게 거는지도 본다"는 기준입니다.

약봄과 하비허브처럼 Firebase를 쓰는 앱도 사용량이 늘면 비용 문제가 따라옵니다. 예산 알림과 상한 설정을 다시 살펴볼 생각입니다. 당장 적용할 부분은 없고 지켜보는 단계입니다.

## 출처

- [AWS, Reintroducing AWS Amplify for web apps that go live in under a minute (2026-11-30)](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/)
- [AWS News Blog, AWS builds new paths from idea to app for developers (2026-11-30)](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)
- [AWS Amplify 가격 페이지](https://aws.amazon.com/amplify/pricing/)
- [The Register, AWS gives itself kick in the PaaS by adding agents for easier deployments (2026-12-01)](https://www.theregister.com/ai-and-ml/2026/12/01/aws-gives-itself-kick-in-the-paas-by-adding-agents-for-easier-deployments/5313574)
