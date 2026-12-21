## 이번 주 핵심 뉴스

- Mistral AI가 12월 17일 오픈 웨이트 모델 Mistral 5 Nano와 Mistral 5 Flash를 프리뷰로 공개했습니다. 사전 학습은 NVIDIA와 함께 진행했습니다.
- Nano는 전체 950억·활성 70억, Flash는 전체 4,220억·활성 240억 파라미터의 MoE 모델이며, 둘 다 텍스트와 이미지를 받습니다.
- API 가격은 100만 토큰당 Flash가 입력 0.21달러·출력 0.60달러, Nano는 그 절반입니다.
- 라이선스는 수정된 MIT 라이선스 기반이며, 호스팅 업체·대기업에는 예외 조건이 있습니다. Nano는 NVIDIA Hopper GPU 한 장에서 돌아간다고 합니다.
- 외부 레드팀 결과는 1월 초에 나온다고 보도됐습니다.

## 왜 눈여겨봤나

"가중치를 내려받아 직접 운영할 수 있다"는 점이 눈에 들어왔습니다. 1인 개발 환경에서는 가격 자체보다, 한 회사 API에 기능 전체를 맡겨도 되는지가 더 현실적인 고민이기 때문입니다.

## 시노우랩스가 느낀 점

하비허브의 주간 피드백은 Gemini를 붙여 사용자 기록을 분석합니다. 모델이나 가격이 바뀔 때의 대안은 늘 신경 쓰이는 부분이라, 이런 오픈 웨이트 모델은 좋은 후보가 될 수 있습니다. 다만 GPU 서버를 직접 운영하는 것은 1인 회사에 부담이 클 것으로 보입니다(추정). 결국 API로 쓰되, 필요하면 모델을 바꿔 끼울 수 있게 구조를 단순하게 유지하는 편이 현실적이라고 봤습니다.

약봄의 복약 기록이나 재고관리의 매장 재고처럼 민감할 수 있는 데이터를 다룰 때는, 데이터를 밖으로 보내지 않는 선택지가 있다는 점 자체가 의미 있습니다. 다만 아직 프리뷰이고 외부 안전성 검증도 끝나지 않아, 당분간은 지켜보려 합니다. 성능과 가격도 Mistral이 밝힌 값이라 직접 써 보기 전까지는 참고만 하겠습니다.

## 출처

- [Mistral AI, Mistral 5 (2026-12-17)](https://mistral.ai/news/mistral-5/)
- [The Next Web, Mistral previews Mistral 5, two open-weight models built with Nvidia (2026-12-17)](https://thenextweb.com/news/mistral-5-nano-flash-open-weight-nvidia)
- [ITdaily, Mistral AI launches Mistral 5 family with Nvidia as godfather (2026-12-18)](https://itdaily.com/news/software/mistral-5-nano-flash-open-models/)
