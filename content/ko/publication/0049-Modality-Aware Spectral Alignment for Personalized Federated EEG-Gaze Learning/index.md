---
research_fields: ["ai", "medical-ai", "healthcare", "physical-ai"]
title: 'Modality-Aware Spectral Alignment for Personalized Federated EEG–Gaze Learning'

authors:
  - Seo-Yeon Choi
  - Kyungsu Lee

author_notes:
  - ''
  - Corresponding author

date: '2026-10-13T00:00:00+09:00'
publishDate: '2026-10-13T00:00:00+09:00'
doi: https://doi.org/10.1109/LSP.2026.3743024

publication_types:
  - article-journal

publication: IEEE Signal Processing Letters
publication_short: IEEE SPL
publication_status: Published
publisher: Institute of Electrical and Electronics Engineers (IEEE)
volume: '33'
pages: 4246–4250
issn: 1070-9908
eissn: 1558-2361
journal_type: SCI(E)
jcr_year: 2025
impact_factor: '3.6'
impact_factor_without_self_citations: '3.0'
jif_percentile: '60.9'
jcr_rank: '39.1%'
jcr_percentile: Q2
jcr_category: Engineering, Electrical & Electronic
highlight: true

research_question: "뇌파와 시선 정보를 함께 보면 무엇을 알 수 있을까?"
research_overview: "뇌파와 시선 데이터를 결합해 로봇 보조 수술 수행 능력을 예측합니다. 개인별 신호 차이에 적응하면서 원시 데이터를 각 클라이언트에 유지하는 연합학습을 연구합니다."

abstract: >-
  FedAlign-RAS는 뇌파(EEG)와 시선 신호를 결합해 로봇 보조 수술의 수행 점수를 예측하는 개인화 연합학습 모델입니다. 공유 인코더로 두 신호의 특징을 추출한 뒤, 각 클라이언트에서 뇌파 특징을 보정하고 뇌파를 기준으로 시선 특징의 시간 차이를 조정한 후 결합합니다. 원시 신호와 정렬 모듈의 매개변수는 각 클라이언트에 보관합니다. 참가자 25명의 PhysioNet 데이터로 다섯 차례 평가한 결과, 평균절대오차(MAE)는 FedAvg의 5.60에서 4.60으로, 평균제곱근오차(RMSE)는 7.30에서 6.10으로 줄었습니다.

summary: ___SCI(E); IF=3.6, 39.1% (Q2), JCR 2025___ <br> _IEEE Signal Processing Letters, Vol. 33, pp. 4246–4250_

tags: ['AI', 'federated learning', 'multimodal learning', 'personalization', 'EEG', 'eye tracking', 'surgical skill assessment']
featured: true

url_source: 'https://ieeexplore.ieee.org/document/11735077'
url_code: ''
url_project: ''
published_online: '2026-10-13'
metadata_checked: '2026-12-27'
metadata_source: https://api.crossref.org/works/10.1109/LSP.2026.3743024
---

### 모델 구성

[FedAlign-RAS 개념도. 각 클라이언트에서 뇌파와 시선 특징을 정렬한 뒤 결합합니다. 서버는 공유 인코더와 예측 모듈의 매개변수를 집계합니다.](featured.png)

### 게재 정보

2026년 10월 13일 온라인으로 공개되었으며, 10월 28일자 최종판이 *IEEE Signal Processing Letters* 제33권 4246–4250쪽에 실렸습니다.

[IEEE Xplore에서 논문 보기](https://ieeexplore.ieee.org/document/11735077)

### 학술지 지표 (2025 JCR)

| 항목 | 값 |
| --- | --- |
| 분야 | Engineering, Electrical & Electronic (SCIE) |
| Journal Impact Factor | 3.6 |
| 자기인용 제외 Journal Impact Factor | 3.0 |
| JIF 백분위 | 60.9 |
| 상위 비율 | 39.1% |
| 사분위 | Q2 |

*2025 JCR 기준이며, 상위 비율은 100 − 60.9 = 39.1%로 계산했습니다.*

### 저자 및 소속

- <strong>Seo-Yeon Choi</strong>: Division of Electronics and Information Engineering, Jeonbuk National University, Jeonju, South Korea.
- <strong>Kyungsu Lee</strong>: Division of Electronics and Information Engineering 및 Department of Computer Science & Artificial Intelligence, Jeonbuk National University, Jeonju, South Korea.

### 저자 키워드

Electroencephalography, federated learning, multimodal learning, personalization.
