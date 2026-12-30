---
title: Accurate and efficient finite-temperature molecular dynamics across materials
  with a universal interatomic potential
type: arxiv
source: https://arxiv.org/abs/2612.46237
canonical_url: https://arxiv.org/abs/2612.46237
captured_by: auto-scanner
date: '2026-12-30'
captured_at: '2026-12-30T12:30:18+00:00'
last_requested: '2026-12-30T12:30:18+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Jing Wu
- Yinan Wang
- Xiaoyang Wang
- Jiawei Huang
- Shi Liu
- Tiancheng Li
- Han Wang
published: '2026-12-29'
abstract: Finite-temperature molecular dynamics requires accurate interatomic potentials
  and extensive sampling. Here we introduce DPA4-OpenMD, a universal machine-learning
  interatomic potential for such simulations. Its open training dataset, OpenMD, spans
  83 elements and combines chemically diverse crystals from databases and structure
  searches with configurations selected from molecular dynamics trajectories of these
  crystals at 50--4000~K and 0--10~GPa. Although OpenMD contains only 3.1 million
  configurations labeled using density functional theory, 97\% fewer than in the OMat24
  training set, DPA4-OpenMD generally matches or outperforms its OMat24-trained counterpart
  and other universal potentials in tests of defect energetics, solid--solid phase
  transitions, melting points and lattice thermal conductivity. In a single-GPU benchmark,
  it achieves 4.3--19.5 times the estimated saturated throughput of MACE-OMat, PET-MAD
  and MatterSim and accommodates at least twice as many atoms. We use DPA4-OpenMD
  to screen scandium nitride alloys for low lattice thermal conductivity, identifying
  tantalum as the most effective of five proposed dopants. The fine-tuned model predicts
  lithium self-diffusion coefficients directly from room-temperature simulations of
  solid electrolytes, revealing microscopic migration pathways. The accuracy and computational
  efficiency of DPA4-OpenMD make it practical to predict how material properties vary
  with composition, temperature and pressure across diverse materials, and to identify
  the atomic processes that drive those changes.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.46237'
  categories:
  - cond-mat.mtrl-sci
---

# Accurate and efficient finite-temperature molecular dynamics across materials with a universal interatomic potential

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.46237
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jing Wu, Yinan Wang, Xiaoyang Wang, Jiawei Huang, Shi Liu, Tiancheng Li, Han Wang
- **Published:** 2026-12-29

## Summary
Finite-temperature molecular dynamics requires accurate interatomic potentials and extensive sampling. Here we introduce DPA4-OpenMD, a universal machine-learning interatomic potential for such simulations. Its open training dataset, OpenMD, spans 83 elements and combines chemically diverse crystals from databases and structure searches with configurations selected from molecular dynamics trajectories of these crystals at 50--4000~K and 0--10~GPa. Although OpenMD contains only 3.1 million configurations labeled using density functional theory, 97\% fewer than in the OMat24 training set, DPA4-OpenMD generally matches or outperforms its OMat24-trained counterpart and other universal potentials in tests of defect energetics, solid--solid phase transitions, melting points and lattice thermal conductivity. In a single-GPU benchmark, it achieves 4.3--19.5 times the estimated saturated throughput of MACE-OMat, PET-MAD and MatterSim and accommodates at least twice as many atoms. We use DPA4-OpenMD to screen scandium nitride alloys for low lattice thermal conductivity, identifying tantalum as the most effective of five proposed dopants. The fine-tuned model predicts lithium self-diffusion coefficients directly from room-temperature simulations of solid electrolytes, revealing microscopic migration pathways. The accuracy and computational efficiency of DPA4-OpenMD make it practical to predict how material properties vary with composition, temperature and pressure across diverse materials, and to identify the atomic processes that drive those changes.

## Provider details
- **Arxiv Id:** 2612.46237
- **Categories:** ["cond-mat.mtrl-sci"]
