## 이번 주 핵심 뉴스

OpenAI가 12월 28일(현지 시간) Codex Cloud에 아이폰·아이패드 앱 실시간 미리보기를 추가했습니다. ChatGPT Plus·Pro·Business 가운데 Codex Cloud를 쓸 수 있는 사용자가 대상이며, Xcode를 설정하지 않고 브라우저에서 앱을 눌러 보며 수정을 요청할 수 있습니다. 다만 Android와 Apple Watch 앱 미리보기는 지원하지 않고, 네이티브 앱을 빌드·서명·설치하려면 여전히 Xcode를 갖춘 Mac이 필요합니다. 9to5Mac은 OpenAI 지원 문서를 인용해 미리보기가 SwiftUI의 일부 기능만 지원한다고 전했습니다.

## 왜 눈여겨봤나

Mac이 없으면 아이폰 앱은 화면 하나 확인하는 것부터 막히곤 합니다. 이번 기능은 그 첫 문턱인 '일단 눌러 보기'를 휴대폰과 브라우저로 옮겼습니다. 1인 개발자에게는 아이디어를 작게 시험해 볼 길이 하나 늘어난 셈입니다. 다만 미리보기에서 되는 것과 실제 기기에 설치해 쓰는 것 사이의 거리는 그대로 남아 있습니다.

## 시노우랩스가 느낀 점

시노우랩스의 앱은 Flutter로 만들고 Android와 Windows가 중심이라, 이번 기능을 지금 작업에 바로 가져다 쓰기는 어렵다고 보았습니다. 그래도 "만들자마자 눌러 본다"는 흐름은 반가웠습니다. 화면 순서나 버튼 위치처럼 말로는 판단하기 어려운 것은 직접 눌러 봐야 보이기 때문입니다.

한편 눌러 봤다고 확인이 끝난 것은 아니라고 생각합니다. 예를 들어 CheckInApp은 카운터 PC 화면의 QR을 회원이 자기 휴대폰으로 찍어야 출결이 기록됩니다. 이런 흐름은 브라우저 화면이 그럴듯해 보이는 것만으로는 충분하지 않고, 실제 휴대폰과 PC를 마주 놓고 확인해야 합니다. AI로 시안을 빨리 만들수록, 무엇을 미리보기에서 보고 무엇을 실기기에서 볼지 먼저 나눠 두어야겠다고 느꼈습니다.

## 출처

- [Build and preview iPhone apps from your iPhone (OpenAI Developer Community)](https://community.openai.com/t/build-and-preview-iphone-apps-from-your-iphone/1450446)
- [ChatGPT now lets you prototype iPhone apps right on your iPhone (9to5Mac)](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/)
- [OpenAI's Codex Cloud brings live previews of iPhone and iPad apps to your browser (The Decoder)](https://the-decoder.com/openais-codex-cloud-brings-live-previews-of-iphone-and-ipad-apps-to-your-browser/)
- [OpenAI's Codex can now preview iPhone apps in a browser, no Xcode needed (The Next Web)](https://thenextweb.com/news/openai-codex-cloud-iphone-apps-without-xcode)
- [OpenAI adds iPhone and iPad app previews to Codex Cloud (TestingCatalog)](https://www.testingcatalog.com/openai-adds-iphone-and-ipad-app-previews-to-codex-cloud/)
