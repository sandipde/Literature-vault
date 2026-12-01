---
title: 'DLO-Anything: Towards a Foundation Model for Deformable Linear Objects'
type: arxiv
source: https://arxiv.org/abs/2611.40763
canonical_url: https://arxiv.org/abs/2611.40763
captured_by: auto-scanner
date: '2026-12-01'
captured_at: '2026-12-01T07:29:01+00:00'
last_requested: '2026-12-01T07:29:01+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Ludwig Streloke
- Matthias Lang
- Christopher Straub
- Lukas Zeh
- Alexander Weilacher
- Annalena Hartmann
- Jörg Franke
published: '2026-11-30'
abstract: 'Predicting the dynamics of deformable linear objects (DLOs) remains challenging
  due to varying physical properties and complex contact interactions. Existing physics-based
  and learned models often require object-specific calibration or adaptation, limiting
  their transferability. This paper introduces DLO-Anything, an approach toward a
  deep learning-based foundation model for DLO dynamics. A physics-conditioned transformer
  integrates DLO states, material properties, robot actions, and potential rigid and
  soft contacts through a unified token-based representation, supporting dynamics
  prediction and inverse parameter identification. A scalable simulation-based training
  pipeline generates diverse manipulation scenarios for model pretraining. An empirical
  scaling study examines generalization to unseen robot motions as a function of training
  data volume and motion diversity. The results reveal a diversity-dependent error
  floor: increasing the number of motion categories from one to eight reduces the
  prediction error over six-second autoregressive rollouts by 30%, while additional
  scenes of the same categories yield diminishing improvements. A joint empirical
  scaling law captures both effects, providing initial evidence for scalable, physics-conditioned
  DLO dynamics modeling.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2611.40763'
  categories:
  - cs.RO
---

# DLO-Anything: Towards a Foundation Model for Deformable Linear Objects

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2611.40763
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Ludwig Streloke, Matthias Lang, Christopher Straub, Lukas Zeh, Alexander Weilacher, Annalena Hartmann, Jörg Franke
- **Published:** 2026-11-30

## Summary
Predicting the dynamics of deformable linear objects (DLOs) remains challenging due to varying physical properties and complex contact interactions. Existing physics-based and learned models often require object-specific calibration or adaptation, limiting their transferability. This paper introduces DLO-Anything, an approach toward a deep learning-based foundation model for DLO dynamics. A physics-conditioned transformer integrates DLO states, material properties, robot actions, and potential rigid and soft contacts through a unified token-based representation, supporting dynamics prediction and inverse parameter identification. A scalable simulation-based training pipeline generates diverse manipulation scenarios for model pretraining. An empirical scaling study examines generalization to unseen robot motions as a function of training data volume and motion diversity. The results reveal a diversity-dependent error floor: increasing the number of motion categories from one to eight reduces the prediction error over six-second autoregressive rollouts by 30%, while additional scenes of the same categories yield diminishing improvements. A joint empirical scaling law captures both effects, providing initial evidence for scalable, physics-conditioned DLO dynamics modeling.

## Provider details
- **Arxiv Id:** 2611.40763
- **Categories:** ["cs.RO"]
