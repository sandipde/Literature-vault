---
title: 'Task Vector Reuse Along Pre-Training Trajectories: Predicting and Accelerating
  Post-Training Evaluation'
type: arxiv
source: https://arxiv.org/abs/2612.11879
canonical_url: https://arxiv.org/abs/2612.11879
captured_by: auto-scanner
date: '2026-12-09'
captured_at: '2026-12-09T02:15:09+00:00'
last_requested: '2026-12-09T02:15:09+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Haoran Que
- Kai-Xuan Ding
- Cheng Li
- Xiaoqiang Xia
- Yantao Du
- Ge Zhang
- Ke Shen
- Shen Yan
- Wei Ye
- Shikun Zhang
- Y. Chai
published: '2026-12-07'
abstract: Evaluating the post-training potential of checkpoints along a pre-training
  trajectory can require a separate supervised fine-tuning (SFT) run for every checkpoint,
  followed by downstream evaluation. We call this procedure SFT-then-Eval, and it
  can be costly when many checkpoints are considered. We study task vector reuse as
  a lower cost alternative, transferring the task vector from an anchor checkpoint
  to other checkpoints along the same pre-training trajectory. Across four trajectories
  of different pre-training settings, we find that task vector transfer can equip
  pre-training checkpoints with post-training capabilities. However, the score gap
  from SFT-then-Eval tends to grow as the target moves farther from the anchor, while
  checkpoint ranking consistency generally improves with later anchors. Our analysis
  of model weight patterns finds that the task vector is nearly orthogonal to the
  pre-training weight change, its norm varies little across checkpoints, and task
  vectors from later checkpoints cluster more closely in parameter space. Under the
  assumption that parameter space proximity reflects benchmark performance similarity,
  these patterns are consistent with the observed results. We further explore two
  strategies with distinct objectives. PCA-guided task vector correction improves
  prediction accuracy when reusing task vectors and yields results closest to SFT-then-Eval
  among five correction baselines. Continued SFT from a target checkpoint initialized
  with a transferred task vector reduces training compute, approaching SFT-then-Eval
  results with only 22\% of the full SFT compute on average. It also improves checkpoint
  ranking consistency from 0.39 to 0.43 compared with direct task vector transfer.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.11879'
  categories:
  - cs.LG
  - cs.CL
---

# Task Vector Reuse Along Pre-Training Trajectories: Predicting and Accelerating Post-Training Evaluation

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.11879
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Haoran Que, Kai-Xuan Ding, Cheng Li, Xiaoqiang Xia, Yantao Du, Ge Zhang, Ke Shen, Shen Yan, Wei Ye, Shikun Zhang, Y. Chai
- **Published:** 2026-12-07

## Summary
Evaluating the post-training potential of checkpoints along a pre-training trajectory can require a separate supervised fine-tuning (SFT) run for every checkpoint, followed by downstream evaluation. We call this procedure SFT-then-Eval, and it can be costly when many checkpoints are considered. We study task vector reuse as a lower cost alternative, transferring the task vector from an anchor checkpoint to other checkpoints along the same pre-training trajectory. Across four trajectories of different pre-training settings, we find that task vector transfer can equip pre-training checkpoints with post-training capabilities. However, the score gap from SFT-then-Eval tends to grow as the target moves farther from the anchor, while checkpoint ranking consistency generally improves with later anchors. Our analysis of model weight patterns finds that the task vector is nearly orthogonal to the pre-training weight change, its norm varies little across checkpoints, and task vectors from later checkpoints cluster more closely in parameter space. Under the assumption that parameter space proximity reflects benchmark performance similarity, these patterns are consistent with the observed results. We further explore two strategies with distinct objectives. PCA-guided task vector correction improves prediction accuracy when reusing task vectors and yields results closest to SFT-then-Eval among five correction baselines. Continued SFT from a target checkpoint initialized with a transferred task vector reduces training compute, approaching SFT-then-Eval results with only 22\% of the full SFT compute on average. It also improves checkpoint ranking consistency from 0.39 to 0.43 compared with direct task vector transfer.

## Provider details
- **Arxiv Id:** 2612.11879
- **Categories:** ["cs.LG", "cs.CL"]
