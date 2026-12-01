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
research_question: 'What can a video tell us about the quality of a rehabilitation exercise?'
research_overview: 'The path of a tracked landmark and the angle of a joint describe different aspects of the same exercise. CompMotion combines these observations to assess how a movement was performed.'
abstract: >-
  CompMotion extracts four complementary views of an exercise video: dense image-plane motion, tracked landmark trajectories, task-relevant joint angles, and relations between pairs of angles. A fifth branch uses a neural ordinary differential equation to refine a latent summary of the joint-angle sequence. Each branch produces a 128-dimensional representation, and the model adds the five representations with equal weights. Across four rehabilitation benchmarks, the authors report improvements over the evaluated baselines on exercise-quality classification and score regression.
summary: 'The path of a tracked landmark and the angle of a joint describe different aspects of the same exercise. CompMotion combines these observations to assess how a movement was performed.'
tags: ['exercise quality assessment', 'motion analysis', 'rehabilitation', 'computer vision']
featured: true
---

[Figure 2. CompMotion combines five representations derived from video motion and joint angles.](featured.png)

[Read the acceptance announcement]({{< relref "/post/26-12-02-AAAI2027-Accepted/index.md" >}})
