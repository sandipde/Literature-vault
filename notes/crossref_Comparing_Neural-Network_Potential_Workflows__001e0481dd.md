---
title: Comparing Neural-Network Potential Workflows for Proton Diffusion in Y-Doped
  BaZrO3
type: paper
source: https://doi.org/10.1021/acsomega.6c04355
canonical_url: https://doi.org/10.1021/acsomega.6c04355
captured_by: auto-scanner
date: '2026-12-11'
captured_at: '2026-12-11T21:40:07+00:00'
last_requested: '2026-12-11T21:40:07+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Long Yang
- Atsushi Ishikawa
published: '2026-12-11'
abstract: Abstract Y-doped BaZrO3 is a typical proton-conducting oxide used in protonic
  ceramic electrochemical devices. Predicting proton transport in this system requires
  molecular dynamics (MD) over adequate time and system size; however, such simulations
  are often impractical with ab initio molecular dynamics (AIMD). Neural-network potentials
  (NNPs) offer a practical alternative, but it remains uncertain whether different
  NNPs produce consistent long-time transport predictions when trained on comparable
  density functional theory (DFT) data. In this study, we compare the proton diffusion
  behavior of three NNPs in their pretrained and fine-tuned forms. We use Neuroevolution
  Potential (NEP), Message Passing Atomic Cluster Expansion (MACE), and Scalable EquiVariance-Enabled
  Neural Network (SevenNet) as representative NNP frameworks spanning descriptor-based
  and equivariant graph-neural-network approaches. Evaluation on held-out static structures
  shows that all three fine-tuned NNPs closely match DFT energies and forces, with
  MACE showing the lowest force errors. Structural diagnostics against AIMD indicate
  that the protonic O–H motif remains in all fine-tuned NNPs. Within the tested NNPs,
  whether the fine-tuning was done or not is more important than the choice of NNP
  workflow; after fine-tuning on the same 450 AIMD configurations, the ratio of calculated
  to experimental diffusion coefficients, D/Dexp, decreases from 1.5–6.5 to 1.3–1.6,
  showing the importance of fine-tuning. The activation energies for proton diffusion
  were calculated from fine-tuned NNP MD to be 0.408–0.428 eV, which agree with one
  another and with the experimental value of 0.43 eV within their 95% bootstrap confidence
  intervals. The remaining overprediction is common to all three NNPs. Our calculations
  also found that these NNPs commonly overestimate the prefactor of the Arrhenius
  plot. Fine-tuned NNPs were also employed for nudged-elastic band calculations and
  compared with DFT, showing that fine-tuning brings the NNP barriers close to DFT
  values.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1021/acsomega.6c04355
  journal: ACS Omega
  publisher: American Chemical Society (ACS)
  type: journal-article
  subjects: []
---

# Comparing Neural-Network Potential Workflows for Proton Diffusion in Y-Doped BaZrO3

- **Type:** paper
- **Source:** https://doi.org/10.1021/acsomega.6c04355
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Long Yang, Atsushi Ishikawa
- **Published:** 2026-12-11

## Summary
Abstract Y-doped BaZrO3 is a typical proton-conducting oxide used in protonic ceramic electrochemical devices. Predicting proton transport in this system requires molecular dynamics (MD) over adequate time and system size; however, such simulations are often impractical with ab initio molecular dynamics (AIMD). Neural-network potentials (NNPs) offer a practical alternative, but it remains uncertain whether different NNPs produce consistent long-time transport predictions when trained on comparable density functional theory (DFT) data. In this study, we compare the proton diffusion behavior of three NNPs in their pretrained and fine-tuned forms. We use Neuroevolution Potential (NEP), Message Passing Atomic Cluster Expansion (MACE), and Scalable EquiVariance-Enabled Neural Network (SevenNet) as representative NNP frameworks spanning descriptor-based and equivariant graph-neural-network approaches. Evaluation on held-out static structures shows that all three fine-tuned NNPs closely match DFT energies and forces, with MACE showing the lowest force errors. Structural diagnostics against AIMD indicate that the protonic O–H motif remains in all fine-tuned NNPs. Within the tested NNPs, whether the fine-tuning was done or not is more important than the choice of NNP workflow; after fine-tuning on the same 450 AIMD configurations, the ratio of calculated to experimental diffusion coefficients, D/Dexp, decreases from 1.5–6.5 to 1.3–1.6, showing the importance of fine-tuning. The activation energies for proton diffusion were calculated from fine-tuned NNP MD to be 0.408–0.428 eV, which agree with one another and with the experimental value of 0.43 eV within their 95% bootstrap confidence intervals. The remaining overprediction is common to all three NNPs. Our calculations also found that these NNPs commonly overestimate the prefactor of the Arrhenius plot. Fine-tuned NNPs were also employed for nudged-elastic band calculations and compared with DFT, showing that fine-tuning brings the NNP barriers close to DFT values.

## Provider details
- **Doi:** 10.1021/acsomega.6c04355
- **Journal:** ACS Omega
- **Publisher:** American Chemical Society (ACS)
- **Type:** journal-article
