---
title: Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised
  LiDAR Point Cloud Registration
type: arxiv
source: https://arxiv.org/abs/2612.26093
canonical_url: https://arxiv.org/abs/2612.26093
captured_by: auto-scanner
date: '2026-12-17'
captured_at: '2026-12-17T11:25:14+00:00'
last_requested: '2026-12-17T11:25:14+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Kezheng Xiong
- Shiyun Xu
- Sheng Ao
- Mingming Wang
- Siqi Shen
- Chenglu Wen
- Cheng Wang
published: '2026-12-16'
abstract: 'Visual Foundation Models (VFMs) have demonstrated strong capabilities in
  visual-geometric tasks such as image matching and 3D reconstruction. Recent work
  has revealed the potential of VFMs in label-free indoor RGB-D registration, where
  the visual modality is intrinsic to the task. A natural question follows: can this
  success extend to more challenging outdoor scenarios characterized by sparse, irregular
  LiDAR data with only partial visual coverage? We answer this with PROMOTER, a novel
  teacher-student framework for unsupervised LiDAR registration that bridges visual
  priors and sparse LiDAR geometry. To leverage pre-trained geometric priors for 3D
  registration, we must disentangle them from confounding signals introduced by modality
  and task gaps under partial visual coverage. To this end, we introduce a lightweight
  Adaptive Prior Integrator that extracts and integrates these priors into an enhanced
  teacher, together with a Perceptual-Geometric Labeler that produces high-quality
  pseudo-labels. For student training, we propose Matchability-Anchored Training to
  improve robustness under noisy supervision. Experiments on KITTI and nuScenes demonstrate
  state-of-the-art performance and improved scalability across registration models
  and VFMs,while incurring no additional parameters at inference.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.26093'
  categories:
  - cs.CV
---

# Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised LiDAR Point Cloud Registration

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.26093
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Kezheng Xiong, Shiyun Xu, Sheng Ao, Mingming Wang, Siqi Shen, Chenglu Wen, Cheng Wang
- **Published:** 2026-12-16

## Summary
Visual Foundation Models (VFMs) have demonstrated strong capabilities in visual-geometric tasks such as image matching and 3D reconstruction. Recent work has revealed the potential of VFMs in label-free indoor RGB-D registration, where the visual modality is intrinsic to the task. A natural question follows: can this success extend to more challenging outdoor scenarios characterized by sparse, irregular LiDAR data with only partial visual coverage? We answer this with PROMOTER, a novel teacher-student framework for unsupervised LiDAR registration that bridges visual priors and sparse LiDAR geometry. To leverage pre-trained geometric priors for 3D registration, we must disentangle them from confounding signals introduced by modality and task gaps under partial visual coverage. To this end, we introduce a lightweight Adaptive Prior Integrator that extracts and integrates these priors into an enhanced teacher, together with a Perceptual-Geometric Labeler that produces high-quality pseudo-labels. For student training, we propose Matchability-Anchored Training to improve robustness under noisy supervision. Experiments on KITTI and nuScenes demonstrate state-of-the-art performance and improved scalability across registration models and VFMs,while incurring no additional parameters at inference.

## Provider details
- **Arxiv Id:** 2612.26093
- **Categories:** ["cs.CV"]
