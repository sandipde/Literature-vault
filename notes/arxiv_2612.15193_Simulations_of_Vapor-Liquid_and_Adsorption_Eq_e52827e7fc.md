---
title: Simulations of Vapor-Liquid and Adsorption Equilibria using Machine Learned
  Interatomic Potentials
type: arxiv
source: https://arxiv.org/abs/2612.15193
canonical_url: https://arxiv.org/abs/2612.15193
captured_by: auto-scanner
date: '2026-12-10'
captured_at: '2026-12-10T20:31:46+00:00'
last_requested: '2026-12-10T20:31:46+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Aditya Karande
- Ping Yang
- Peng Bai
published: '2026-12-09'
abstract: Foundation machine-learned interatomic potentials (MLIPs), trained on large
  first-principles (FP) datasets, are often described as enabling near-FP accuracy
  at a fraction of their computational cost. While modern MLIPs have clustered on
  standard benchmarks of FP energies and forces, their performance has not been systematically
  demonstrated on thermophysical properties such as phase and adsorption equilibria,
  which are known to be sensitive to small errors in the potential. Here, we report
  the vapor-liquid coexistence curves of methane and water and the isotherms of water
  adsorption in a flexible, all-silica MFI zeolite calculated with Gibbs ensemble
  and grand canonical Monte Carlo simulations for various variants of the MACE and
  DeepMD MLIPs. None of the models match the accuracy of classical force fields in
  predicting the experimental coexistence properties. MACE-OFF-24, which was trained
  to the wB97M-D3(BJ) level of theory using a subset of the SPICE2 dataset, predicts
  the critical temperatures of methane and water within 20 K but overestimates their
  critical densities by more than 20%. DPA-2.4-7M predicts a critical temperature
  nearly 100 K too low for methane (using the SPICE2 head) and 70 K too high for water
  (using the H2O_PD head). Similarly, the adsorption isotherms of water in MFI are
  shifted to higher fugacities by about two orders of magnitude for MACE-MH-1 and
  DPA-2.4-7M (both trained on the OMat24 dataset) and to lower fugacities by a factor
  of 3 -- 4 for MACE-MH-1 (trained on the MatPES r2SCAN crystal dataset). Dispersion
  corrections shift the pore-filling step to pressures lower than experiments by 1
  -- 2 orders of magnitude and saturation loadings about 50% too high. These results
  highlight the importance of accurate dispersive and other long-range interactions
  in reproducing phase equilibria properties and point to directions of improvement
  for future MLIP development.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.15193'
  categories:
  - physics.chem-ph
  - cond-mat.mtrl-sci
---

# Simulations of Vapor-Liquid and Adsorption Equilibria using Machine Learned Interatomic Potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.15193
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Aditya Karande, Ping Yang, Peng Bai
- **Published:** 2026-12-09

## Summary
Foundation machine-learned interatomic potentials (MLIPs), trained on large first-principles (FP) datasets, are often described as enabling near-FP accuracy at a fraction of their computational cost. While modern MLIPs have clustered on standard benchmarks of FP energies and forces, their performance has not been systematically demonstrated on thermophysical properties such as phase and adsorption equilibria, which are known to be sensitive to small errors in the potential. Here, we report the vapor-liquid coexistence curves of methane and water and the isotherms of water adsorption in a flexible, all-silica MFI zeolite calculated with Gibbs ensemble and grand canonical Monte Carlo simulations for various variants of the MACE and DeepMD MLIPs. None of the models match the accuracy of classical force fields in predicting the experimental coexistence properties. MACE-OFF-24, which was trained to the wB97M-D3(BJ) level of theory using a subset of the SPICE2 dataset, predicts the critical temperatures of methane and water within 20 K but overestimates their critical densities by more than 20%. DPA-2.4-7M predicts a critical temperature nearly 100 K too low for methane (using the SPICE2 head) and 70 K too high for water (using the H2O_PD head). Similarly, the adsorption isotherms of water in MFI are shifted to higher fugacities by about two orders of magnitude for MACE-MH-1 and DPA-2.4-7M (both trained on the OMat24 dataset) and to lower fugacities by a factor of 3 -- 4 for MACE-MH-1 (trained on the MatPES r2SCAN crystal dataset). Dispersion corrections shift the pore-filling step to pressures lower than experiments by 1 -- 2 orders of magnitude and saturation loadings about 50% too high. These results highlight the importance of accurate dispersive and other long-range interactions in reproducing phase equilibria properties and point to directions of improvement for future MLIP development.

## Provider details
- **Arxiv Id:** 2612.15193
- **Categories:** ["physics.chem-ph", "cond-mat.mtrl-sci"]
