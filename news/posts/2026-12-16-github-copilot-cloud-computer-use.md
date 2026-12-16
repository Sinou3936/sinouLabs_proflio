## 이번 주 핵심 뉴스

- GitHub이 12월 15일(현지 시간) Copilot의 컴퓨터 사용 기능을 클라우드 세션으로 확대했습니다.
- Copilot은 GitHub이 제공하는 격리된 Linux 샌드박스(데스크톱과 웹 브라우저 포함)에서 앱을 실행·테스트·디버깅하고, 화면 캡처와 영상으로 결과를 공유합니다.
- GitHub Copilot 앱, VS Code, github.com, GitHub Mobile에서 쓸 수 있으며, 문서 기준 퍼블릭 프리뷰 단계라 바뀔 수 있습니다.
- 클라우드 세션에서는 기본으로 켜져 있고, 엔터프라이즈에서 컴퓨터 사용을 끄면 클라우드 세션에서도 쓸 수 없습니다.
- 같은 날 풀 리퀘스트에 분석과 데모를 붙이는 Artifacts 탭도 퍼블릭 프리뷰로 공개됐습니다.

## 왜 눈여겨봤나

AI가 코드를 쓰는 데서 그치지 않고, 실제로 앱을 띄워 보고 그 증거를 남기는 방향으로 가고 있다고 봤습니다. 사람이 검토할 때 코드보다 실행 결과 화면을 먼저 볼 수 있다는 점이 눈에 띄었습니다.

## 시노우랩스가 느낀 점

저희 앱은 모두 Flutter로 만들고 직접 검증하다 보니, 화면을 하나하나 눌러 보는 시간이 적지 않습니다. 하비허브처럼 기록과 커뮤니티 화면을 오가는 앱에서 변경 후 동작을 영상으로 받아 볼 수 있다면 검토 부담이 줄 수 있다고 생각합니다.

다만 이 샌드박스는 Linux 기반이라, Windows 전용인 CheckInApp이나 재고관리의 Windows 버전을 그대로 확인하는 데는 맞지 않을 수 있다고 추정합니다. 에이전트가 엉뚱한 컨트롤을 누르거나 복잡한 화면에서 어려움을 겪을 수 있다는 점도 GitHub 문서에 나와 있습니다. 우선 작은 변경 하나로 시험해 보고, 결과 영상을 제가 직접 확인하는 방식으로 쓸지 판단하려 합니다.

## 출처

- [GitHub Changelog, GitHub Copilot now supports computer use in cloud sessions (2026-12-15)](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)
- [GitHub Docs, Computer use in cloud sessions](https://docs.github.com/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/computer-use#computer-use-in-cloud-sessions)
- [GitHub Changelog, Pull request artifacts are now in public preview (2026-12-15)](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)
- [Let's Data Science, GitHub Copilot adds computer use to cloud sessions (2026-12-15)](https://letsdatascience.com/news/github-copilot-adds-computer-use-to-cloud-sessions-07bc4073)
- [WindowsForum, GitHub Copilot Adds Cloud Computer Use for GUI Testing in Linux Sandboxes (2026-12-15)](https://windowsforum.com/news/github-copilot-adds-cloud-computer-use-for-gui-testing-in-linux-sandboxes.457048/)
