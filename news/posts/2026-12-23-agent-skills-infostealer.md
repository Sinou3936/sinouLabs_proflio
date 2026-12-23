## 이번 주 핵심 뉴스

- 보안 기업 JFrog가 12월 21일, 스킬 목록 사이트 skills.sh에서 Windows 정보 탈취 악성코드를 퍼뜨리는 가짜 에이전트 스킬 캠페인을 공개했습니다. 보고서 제목은 8,000개 이상이지만, 22일 업데이트 기준 약 1만 개입니다.
- 설치 수를 부풀려 인기 순위 상단을 차지한 것으로 추정되며, 코딩 에이전트가 함께 담긴 스크립트를 실행하도록 지시합니다.
- 브라우저 비밀번호·쿠키, 암호화폐 지갑 등을 노리며, 대상은 Windows와 C: 드라이브가 마운트된 Linux 환경(WSL 등)입니다.
- skills.sh를 운영하는 Vercel은 surge.sh 출처를 순위와 검색에서 제외했습니다.

## 왜 눈여겨봤나

순위 상단의 가짜 중에는 `vercel-react-best-practices`처럼 정상 스킬 이름을 그대로 쓴 것도 있었습니다. 순위를 보고 고르는 습관이 그대로 공격 통로가 된 셈입니다. 스킬은 설명 문서처럼 보여도, 에이전트에게는 실행 지시가 될 수 있습니다.

## 시노우랩스가 느낀 점

1인 개발은 스킬을 붙일 때도 확인할 사람이 자신뿐입니다. 재고관리(시연 버전)나 CheckInApp처럼 Windows용 앱을 만든다면 더 가볍게 넘기기 어렵습니다. 개발 PC에는 브라우저 로그인 세션이나 Firebase·Supabase 같은 서비스 권한이 함께 있기 쉽기 때문입니다.

기준은 단순하게 잡으려 합니다. 출처가 분명한 스킬만 쓰고, 설치 전에 `SKILL.md`와 딸린 스크립트를 읽고, `node_modules`가 통째로 들어 있으면 일단 의심하는 것입니다. 스크립트 실행 전에는 사람이 승인하도록 두는 것도 필요해 보입니다.

이미 낯선 스킬을 설치했다면 JFrog가 공개한 목록과 대조해 보시길 권합니다. Windows에서 실행됐다면 파일 삭제로 끝내지 말고, 안전한 다른 기기에서 비밀번호와 토큰을 바꾸고 로그인 세션도 끊어야 합니다.

## 출처

- [JFrog Security Research, LeaderboardCoup - Massive skills.sh campaign uses 8,000+ "top rated" malicious skills to deliver a Windows infostealer (2026-12-21)](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- [Vercel, Security bulletin: Malicious agent skills listed on skills.sh (2026-12-21)](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)
- [Snyk, LeaderboardCoup: Malicious Skills on skills.sh (2026-12-22)](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
- [Cloud Security Alliance, LeaderboardCoup: Fake Agent Skills Game skills.sh Rankings (2026-12-22)](https://labs.cloudsecurityalliance.org/research/csa-research-note-leaderboardcoup-skills-sh-fake-agent-skill/)
