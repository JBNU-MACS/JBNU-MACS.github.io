---
title: 'CompMotion: Exercise Quality Assessment via Motion Taxonomy'
authors:
  - JaeHun Bae
  - Dongjun Kang
  - Kyungsu Lee
use_paper_author_names: true
date: '2027-02-16T00:00:00+09:00'
publishDate: '2026-12-02T00:00:00+09:00'
publication_types: ['paper-csai']
publication: 'Forty-First AAAI Conference on Artificial Intelligence'
publication_short: 'AAAI 2027'
reference_with_abbreviation: true
badges: ['Top', 'BK/CS']
detail_badge_kind: 'conference'
publication_status: 'Accepted'
research_fields: ["ai", "healthcare", "physical-ai"]
research_question: '재활 운동 영상에서 동작의 질을 어떻게 평가할 수 있을까?'
research_overview: '같은 동작도 영상 전체의 움직임, 신체 지점이 그리는 궤적, 관절 각도에 따라 다른 특징이 드러납니다. CompMotion은 이 단서들을 함께 읽어 동작의 질을 평가합니다.'
abstract: >-
  CompMotion은 운동 영상에서 네 가지 정보를 추출합니다. 화면 전체에서 픽셀이 이동한 방향과 거리, 신체 주요 지점의 궤적, 운동에 관여하는 관절의 각도, 관절 각도 사이의 관계입니다. 다섯 번째 경로에서는 Neural ODE로 관절 각도 시퀀스의 잠재 표현을 변환합니다. 모델은 다섯 경로의 출력을 같은 차원으로 맞춰 동일한 가중치로 더합니다. 네 가지 재활 운동 벤치마크에서 동작의 질을 분류하거나 점수를 예측하는 과제로 평가했으며, 논문에서 비교한 기준 모델보다 좋은 성능을 보였습니다.
summary: '같은 동작도 영상 전체의 움직임, 신체 지점이 그리는 궤적, 관절 각도에 따라 다른 특징이 드러납니다. CompMotion은 이 단서들을 함께 읽어 동작의 질을 평가합니다.'
tags: ['exercise quality assessment', 'motion analysis', 'rehabilitation', 'computer vision']
featured: true
---

[그림 2. CompMotion이 영상의 움직임과 관절 각도에서 얻은 다섯 가지 표현을 결합하는 과정.](featured.png)

[채택 소식]({{< relref "/post/26-12-02-AAAI2027-Accepted/index.md" >}})
