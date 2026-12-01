---
title: 'RoboFailAtlas: Structured Reward Learning from Diverse Robot Failures'
type: arxiv
source: https://arxiv.org/abs/2611.41560
canonical_url: https://arxiv.org/abs/2611.41560
captured_by: auto-scanner
date: '2026-12-01'
captured_at: '2026-12-01T07:29:01+00:00'
last_requested: '2026-12-01T07:29:01+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Jiye Zhao
- Kesen Zhao
- Zehui Kong
- Mu Wang
- Fengda Zhang
- Yin Li
- Hanwang Zhang
- Dongze Lian
published: '2026-11-30'
abstract: Recent work has suggested that failed trajectories capture a broader range
  of policy behaviors than successful demonstrations. However, large-scale failure
  data spanning diverse manipulation tasks with fine-grained, event-level annotations
  remain underexplored. To bridge this gap, we introduce RoboFailAtlas, a dataset
  containing 124,354 robot execution trajectories that capture diverse failures across
  85 manipulation tasks. We define a failure taxonomy comprising 36 failure types,
  15 failure outcomes, and three recovery states to characterize what goes wrong,
  which task conditions remain unmet, and whether the policy recovers. We also provide
  a subset of 29,500 trajectories with event-level structured annotations, which link
  each temporally localized failure event to its atomic-action segments and visual
  evidence while separately recording task progress and terminal success. We further
  propose a structured reward learning method that jointly predicts task completion
  and structured failure information. The resulting reward model outperforms existing
  baselines in progress estimation and terminal prediction while enabling fine-grained
  failure diagnosis. Across five tasks, PPO with structured rewards achieves an average
  success rate of 50.6%, representing relative improvements of 26.5% over task-only
  rewards and 24.0% over environment rewards. Furthermore, failure-guided demonstration
  selection yields a 16.7% relative improvement over random selection in simulation,
  while corrective demonstrations achieve an 8.9% relative improvement over standard
  successful demonstrations on real robots, suggesting the potential of failure information
  to guide robot trajectory collection.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2611.41560'
  categories:
  - cs.RO
---

# RoboFailAtlas: Structured Reward Learning from Diverse Robot Failures

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2611.41560
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jiye Zhao, Kesen Zhao, Zehui Kong, Mu Wang, Fengda Zhang, Yin Li, Hanwang Zhang, Dongze Lian
- **Published:** 2026-11-30

## Summary
Recent work has suggested that failed trajectories capture a broader range of policy behaviors than successful demonstrations. However, large-scale failure data spanning diverse manipulation tasks with fine-grained, event-level annotations remain underexplored. To bridge this gap, we introduce RoboFailAtlas, a dataset containing 124,354 robot execution trajectories that capture diverse failures across 85 manipulation tasks. We define a failure taxonomy comprising 36 failure types, 15 failure outcomes, and three recovery states to characterize what goes wrong, which task conditions remain unmet, and whether the policy recovers. We also provide a subset of 29,500 trajectories with event-level structured annotations, which link each temporally localized failure event to its atomic-action segments and visual evidence while separately recording task progress and terminal success. We further propose a structured reward learning method that jointly predicts task completion and structured failure information. The resulting reward model outperforms existing baselines in progress estimation and terminal prediction while enabling fine-grained failure diagnosis. Across five tasks, PPO with structured rewards achieves an average success rate of 50.6%, representing relative improvements of 26.5% over task-only rewards and 24.0% over environment rewards. Furthermore, failure-guided demonstration selection yields a 16.7% relative improvement over random selection in simulation, while corrective demonstrations achieve an 8.9% relative improvement over standard successful demonstrations on real robots, suggesting the potential of failure information to guide robot trajectory collection.

## Provider details
- **Arxiv Id:** 2611.41560
- **Categories:** ["cs.RO"]
