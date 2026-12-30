## 이번 주 핵심 뉴스

12월 29일 보도에 따르면 Anthropic이 Claude 데스크톱 앱의 부정 이용 방지용 기기 점검 테스트를 중단했고, 회사 관계자가 X에서 사과했습니다.
테스트는 12월 15일부터 27일까지 데스크톱 앱을 쓰는 Free, Pro, Max, Ultra 계정의 10% 미만을 대상으로 진행됐습니다.
수집 항목은 기기 식별자(대부분 해시 처리), 하드웨어 사양, 보안 설정, VPN·프록시 사용 여부 등이었습니다.
회사는 대화와 문서, 입력 내용은 읽지 않았으며, 법적 보관 의무가 있는 경우를 빼고 수집한 데이터를 삭제하고 있다고 밝혔습니다.

## 왜 눈여겨봤나

목적이 타당해도 방식 때문에 신뢰를 잃을 수 있다는 사례라서 골랐습니다. 회사가 밝힌 목적은 가짜 계정을 대량으로 만들어 되파는 행위를 가려내는 것이었습니다. 하지만 사전 안내가 없었고, 외부 개발자와 사용자들이 먼저 발견해 문제를 제기한 뒤에야 설명이 나왔습니다. Anthropic도 해당 코드가 테스트에 필요한 범위보다 넓었다고 인정했습니다.

## 시노우랩스가 느낀 점

앱을 만들다 보면 부정 이용을 막거나 오류를 찾으려고 기기 정보를 읽고 싶을 때가 있습니다. 그럴수록 무엇을, 왜, 얼마 동안 가져가는지를 배포 전에 밝혀 두어야겠다고 느꼈습니다. 대화 내용을 읽지 않았다는 설명만으로는 사용자가 안심하기 어렵습니다.

시노우랩스 홈페이지에 소개된 CheckInApp은 학원·헬스장 카운터 PC에서 쓰는 출결 관리 앱이고, 재고관리 시연 버전도 Windows에서 실행됩니다. 여러 사람이 쓰는 업무용 PC일수록 기능에 꼭 필요한 값만 읽는지, 외부로 보내는 항목이 안내 문구와 일치하는지를 출시 전에 확인해야 한다고 봅니다. 직접 짠 코드뿐 아니라 함께 넣은 SDK가 가져가는 항목도 살펴봐야 합니다.

## 출처

- [Removing a fraud prevention test from Claude (Anthropic 지원 문서)](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)
- [Following outcry, Anthropic removes encrypted 'fingerprinting' feature for user devices (CyberScoop)](https://cyberscoop.com/anthropic-removes-system-fingerprinting-check-claude-apps-apology/)
- [Anthropic's Osmani apologises for hidden check on Claude users' devices (The Next Web)](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic)
