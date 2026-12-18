---
title: Generative Diffusion Surrogate for Atomistic Cyclic Fracture at SiC-SiC Bonded
  Interfaces
type: arxiv
source: https://arxiv.org/abs/2612.27316
canonical_url: https://arxiv.org/abs/2612.27316
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T20:55:19+00:00'
last_requested: '2026-12-18T20:55:19+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Bryant Yuhao Liu
- Shengfeng Yang
published: '2026-12-16'
abstract: Silicon carbide (SiC) bonding is critical to the fabrication of advanced
  power and high-temperature electronics, yet predicting fracture at bonded SiC-SiC
  interfaces under repeated loading remains prohibitively expensive with molecular
  dynamics (MD). We develop a diffusion-based generative machine learning framework
  that predicts atomic-scale crack evolution in polycrystalline SiC-SiC bonded structures
  under cyclic tensile loading, conditioned solely on an image of the initial microstructure.
  A dataset of 100 MD models, comprising 10 grain structures each with 10 void placements,
  was simulated over four loading cycles between 0 and 0.12 strain. An image-processing
  tool was developed to convert atomic configurations into images that distinguish
  grains, grain boundaries and cracks. Trained on these images, the diffusion model
  generates all 17 frames of the loading history in a single pass. On held-out test
  models, it reproduces the opening of interfacial cracks at peak strain, their closure
  upon unloading and the progressive broadening of grain boundary regions over successive
  cycles, with an overall mean structural similarity index (SSIM) of approximately
  0.77 and a mean squared error (MSE) of approximately 0.023 relative to MD. Prediction
  error is largest at peak-strain frames, where crack opening is greatest. These results
  demonstrate that generative diffusion models can serve as a rapid surrogate for
  atomistic simulation when screening microstructures of bonded wide-bandgap semiconductor
  interfaces.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.27316'
  categories:
  - cond-mat.mtrl-sci
  - cs.LG
---

# Generative Diffusion Surrogate for Atomistic Cyclic Fracture at SiC-SiC Bonded Interfaces

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.27316
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Bryant Yuhao Liu, Shengfeng Yang
- **Published:** 2026-12-16

## Summary
Silicon carbide (SiC) bonding is critical to the fabrication of advanced power and high-temperature electronics, yet predicting fracture at bonded SiC-SiC interfaces under repeated loading remains prohibitively expensive with molecular dynamics (MD). We develop a diffusion-based generative machine learning framework that predicts atomic-scale crack evolution in polycrystalline SiC-SiC bonded structures under cyclic tensile loading, conditioned solely on an image of the initial microstructure. A dataset of 100 MD models, comprising 10 grain structures each with 10 void placements, was simulated over four loading cycles between 0 and 0.12 strain. An image-processing tool was developed to convert atomic configurations into images that distinguish grains, grain boundaries and cracks. Trained on these images, the diffusion model generates all 17 frames of the loading history in a single pass. On held-out test models, it reproduces the opening of interfacial cracks at peak strain, their closure upon unloading and the progressive broadening of grain boundary regions over successive cycles, with an overall mean structural similarity index (SSIM) of approximately 0.77 and a mean squared error (MSE) of approximately 0.023 relative to MD. Prediction error is largest at peak-strain frames, where crack opening is greatest. These results demonstrate that generative diffusion models can serve as a rapid surrogate for atomistic simulation when screening microstructures of bonded wide-bandgap semiconductor interfaces.

## Provider details
- **Arxiv Id:** 2612.27316
- **Categories:** ["cond-mat.mtrl-sci", "cs.LG"]
