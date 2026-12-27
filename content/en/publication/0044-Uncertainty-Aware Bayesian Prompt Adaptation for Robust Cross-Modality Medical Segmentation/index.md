---
research_fields: ["ai", "medical-ai", "medical-mathematics"]
title: 'Uncertainty-Aware Bayesian Prompt Adaptation for Robust Cross-Modality Medical Segmentation'

authors:
  - sakanghong
  - Jun-Young Kim
  - Kyungsu Lee

author_notes:
  - Equal contribution
  - Equal contribution
  - 'Corresponding author'

date: '2026-09-26T00:00:00+09:00'
doi: https://doi.org/10.1007/978-3-032-38079-1_52
publishDate: '2026-06-01T00:00:00+09:00'

publication_types:
  - paper-csai

badges:
  - Top
  - BK/CS
highlight: true

publication: Medical Image Computing and Computer Assisted Intervention 2026
publication_short: MICCAI 2026
publication_status: Published
publisher: Springer Nature Switzerland
volume: '16882'
issue: Part V
pages: 555–565
published_online: '2026-09-26'
metadata_checked: '2026-12-27'
metadata_source: https://api.crossref.org/works/10.1007/978-3-032-38079-1_52

abstract: >-
  Segmentation foundation models such as SAM2 generalize well to natural images, yet adapting them to heterogeneous medical modalities remains challenging due to severe domain shifts and scarce annotations. We propose BayesPrompt, a Bayesian prompt adaptation framework for few-shot cross-modality medical segmentation. BayesPrompt combines Bayesian Meta-Prior Adaptation (BMPA), which regularizes lightweight decoder updates via source-target posterior alignment, with a Probabilistic Prompt Module (PPM) that encodes class-wise feature statistics and predictive uncertainty into attention-conditioned prompt tokens. This design supports both gradient-free fast prompting and efficient Bayesian fine-tuning while mitigating overfitting and improving calibration. We evaluate BayesPrompt on ultrasound and MRI rotator cuff tear segmentation under single- and cross-modality transfer with k in {1,3,5,10} labeled target samples. BayesPrompt consistently improves Dice performance and robustness, demonstrating data-efficient adaptation of segmentation foundation models for medical imaging.

summary: ___MICCAI 2026; Top 9%___ <br> _MICCAI 2026 Proceedings, Part V, LNCS 16882, pp. 555–565_

tags: ['AI', 'medical imaging', 'segmentation', 'SAM2', 'bayesian adaptation', 'uncertainty']
featured: true

url_code: ''
url_project: ''
url_source: https://link.springer.com/chapter/10.1007/978-3-032-38079-1_52
---
