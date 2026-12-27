---
research_fields: ["ai", "medical-ai"]
title: 'Dynamic Sub-domain Modeling for Robust Medical Image Segmentation'

authors:
  - Kyungsu Lee
  - seoyeonchoi
  - Jae Youn Hwang
  - Jonghye Woo

author_notes:
  - ''
  - ''
  - ''
  - ''

date: '2026-09-26T00:00:00+09:00'
doi: https://doi.org/10.1007/978-3-032-38072-2_17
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
volume: '16881'
issue: Part IV
pages: 162–172
published_online: '2026-09-26'
metadata_checked: '2026-12-27'
metadata_source: https://api.crossref.org/works/10.1007/978-3-032-38072-2_17

abstract: >-
  Intra-domain distribution shifts are common in medical image segmentation due to variations in acquisition protocols, reconstruction settings, and anatomical morphology, even when data originate from the same nominal domain. We propose a fully automatic segmentation framework that explicitly models latent sub-domains without gradient-based adaptation at inference. Our method dynamically discovers sub-domains via a nonparametric prototype mechanism, expanding only when novel distributional modes are detected. Each prototype conditions a specialized expert via a hypernetwork, forming a prototype-conditioned expert field over the latent manifold. Soft routing with uncertainty-based temperature scaling enables parameter-free test-time adaptation by calibrating sub-domain posteriors without updating model weights. Experiments on 2D medical benchmarks demonstrate improved robustness and granular segmentation accuracy under intra-domain shifts.

summary: ___MICCAI 2026; Top 9%___ <br> _MICCAI 2026 Proceedings, Part IV, LNCS 16881, pp. 162–172_

tags: ['AI', 'medical imaging', 'segmentation', 'domain shift', 'test-time adaptation', 'uncertainty']
featured: true

url_code: ''
url_project: ''
url_source: https://link.springer.com/chapter/10.1007/978-3-032-38072-2_17
---
