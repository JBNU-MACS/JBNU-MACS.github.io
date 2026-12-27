---
research_fields: ["ai", "medical-mathematics"]
title: 'PRIME: Ultra-Low-Rank Principal-Residual Model Merging'

# Authors
authors:
  - Seung-Ho Lee
  - Kyungsu Lee
  - Bazarvaani Zuchi
  - Jeongmin Ahn
  - Insuk Seo
  - Donghyeon Jeon
  - Inho Kang
  - Seung-Hoon Na

# Author notes (optional)
author_notes:
  - ''
  - ''
  - ''
  - ''
  - ''
  - ''
  - ''
  - 'Corresponding author'

# date format: '2013-07-01T00:00:00Z'
date: '2026-04-25'
doi: https://doi.org/10.18653/v1/2026.findings-acl.168

# Schedule page publish date (NOT publication's date).
publishDate: '2026-04-25'

# Publication type.
publication_types:
  - paper-csai

badges:
  - Top
  - BK/CS
highlight: true

# Publication name and optional abbreviated publication name.
publication: 'Findings of the Association for Computational Linguistics: ACL 2026'
publication_short: ACL 2026 Findings
pages: 3415–3436
metadata_checked: '2026-12-27'
metadata_source: https://aclanthology.org/2026.findings-acl.168/

abstract: Model merging has emerged as an effective approach for integrating multiple task-specific fine-tuned models into a single unified model without requiring additional data-intensive training. A central challenge in model merging is to reduce task interference while preserving the task-specific capabilities of the original models. In this work, we propose PRIME, an ultra-low-rank principal-residual model merging framework that decomposes task vector merging into two complementary stages. First, ultra-low-rank principal task vector merging retains only a small fraction of singular vectors, effectively reducing task interference while preserving most of the task-specific performance. Second, orthogonal residual task vector merging incorporates the remaining components by projecting them onto the null space of the principal subspace, thereby avoiding interference while recovering additional task-relevant information. Extensive experiments on eight natural language processing tasks demonstrate that PRIME consistently outperforms existing model merging methods, achieving improvements of up to 1.18% on T5 and 1.9% on LLaMA-3.2-3B.

# Summary. An optional shortened abstract.
summary: '___ACL 2026 Findings___ <br> _Findings of the Association for Computational Linguistics, pp. 3415–3436_'

tags: ['AI', 'model merging', 'data-free merging', 'task vectors', 'NLP']

# Display this page in the Featured widget?
featured: true

url_code: ''
url_source: https://aclanthology.org/2026.findings-acl.168/
---
