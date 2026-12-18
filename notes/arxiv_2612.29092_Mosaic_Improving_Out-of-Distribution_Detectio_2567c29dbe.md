---
title: 'Mosaic: Improving Out-of-Distribution Detection in Vision Transformers with
  Patch Representations'
type: arxiv
source: https://arxiv.org/abs/2612.29092
canonical_url: https://arxiv.org/abs/2612.29092
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T10:55:02+00:00'
last_requested: '2026-12-18T10:55:02+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Md Tawheedul Islam Bhuian
- Md Farhan Sadiq
- Rahim Hossain
- Kyoung-Don Kang
published: '2026-12-17'
abstract: Out-of-distribution (OOD) detection is critical for reliable deployment
  of vision models in safety-sensitive applications. Existing post-hoc OOD detectors
  primarily rely on global representations from the penultimate layer, potentially
  missing distributional information retained in patch tokens. We first examine this
  gap using class-conditional Mahalanobis distances and find that global and patch
  representations detect partly different OOD samples at matched in-distribution acceptance.
  Motivated by this, we introduce Mosaic, a post-hoc OOD detector that aggregates
  patch-token representations into an image descriptor, models its class-conditional
  geometry separately, and combines Mahalanobis distances computed in global and patch
  feature spaces, without modifying the pretrained backbone. Extensive experiments
  across vision transformer architectures and pretraining objectives show that Mosaic
  consistently improves OOD detection, reducing average FPR95 by 4.84-4.86 percentage
  points over the global-feature baseline under class-balanced and long-tailed calibration,
  respectively.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.29092'
  categories:
  - cs.CV
  - cs.LG
---

# Mosaic: Improving Out-of-Distribution Detection in Vision Transformers with Patch Representations

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.29092
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Md Tawheedul Islam Bhuian, Md Farhan Sadiq, Rahim Hossain, Kyoung-Don Kang
- **Published:** 2026-12-17

## Summary
Out-of-distribution (OOD) detection is critical for reliable deployment of vision models in safety-sensitive applications. Existing post-hoc OOD detectors primarily rely on global representations from the penultimate layer, potentially missing distributional information retained in patch tokens. We first examine this gap using class-conditional Mahalanobis distances and find that global and patch representations detect partly different OOD samples at matched in-distribution acceptance. Motivated by this, we introduce Mosaic, a post-hoc OOD detector that aggregates patch-token representations into an image descriptor, models its class-conditional geometry separately, and combines Mahalanobis distances computed in global and patch feature spaces, without modifying the pretrained backbone. Extensive experiments across vision transformer architectures and pretraining objectives show that Mosaic consistently improves OOD detection, reducing average FPR95 by 4.84-4.86 percentage points over the global-feature baseline under class-balanced and long-tailed calibration, respectively.

## Provider details
- **Arxiv Id:** 2612.29092
- **Categories:** ["cs.CV", "cs.LG"]
