---
title: Human-AI design of a force-supervised 16-parameter reaction density functional
type: arxiv
source: https://arxiv.org/abs/2612.33414
canonical_url: https://arxiv.org/abs/2612.33414
captured_by: auto-scanner
date: '2026-12-22'
captured_at: '2026-12-22T21:48:00+00:00'
last_requested: '2026-12-22T21:48:00+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Longhan Shen
- Tong Zhu
- Jinzhe Zeng
published: '2026-12-20'
abstract: 'In quantum chemistry, machine-learning potentials and neural exchange-correlation
  functionals rely on massive parameterizations at the expense of transparency, yet
  remain vulnerable to barrier outliers, open-shell convergence failures, or gas-phase
  transition-state ordering inversions. Here we show that a language-model agent,
  given explicit physical constraints and five brief milestone prompts, drives analytical
  formulation, failure diagnosis, and parameter compression to yield GQC-Rxn-3c: a
  self-consistent Kohn-Sham composite functional with 16 fitted exact rational parameters
  and no neural layers inside the SCF cycle. Trained jointly on reaction energies
  and coupled-cluster path forces via implicit adjoint differentiation, the model
  underwent three diagnostic redesign cycles--two cutting free parameters (20->17->16)--while
  force supervision cuts held-out path-force errors by ~40% over matched energy-only
  refits. Trained on 10 main-group elements and supporting 72 (H-La, Hf-Rn), GQC-Rxn-3c
  reaches 1.82 kcal/mol MAE on held-out BH9 barriers at 5.1-7.5x single-GPU speedups
  over triple-zeta $ω$B97M-V and Skala-1.1 on a 45-atom molecule, matching triple-zeta
  accuracy on zero-metal-training closed-shell organometallics (1.54-1.98 kcal/mol
  on MOBH28/MOR41). On hundred-atom open-shell Ni(III) catalysts, it achieves 100%
  convergence (including in continuum solvent, capturing a dielectric sign reversal
  inaccessible to vacuum MLIPs) and matches composite gas-phase DFT diastereomeric
  ordering on all 9/9 fixed-geometry pairs. On 160 post-freeze prospective barriers
  (158 converged), it records 3.47 kcal/mol MAE--ahead of r$^2$SCAN-3c yet behind
  triple-zeta hybrids (within uncertainty of $ω$B97X-3c and MACE-OMOL-0)--exposing
  delocalization and polar-bonding limits while showing how constrained human-AI discovery
  can compress rather than inflate physical theories.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.33414'
  categories:
  - physics.chem-ph
---

# Human-AI design of a force-supervised 16-parameter reaction density functional

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.33414
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Longhan Shen, Tong Zhu, Jinzhe Zeng
- **Published:** 2026-12-20

## Summary
In quantum chemistry, machine-learning potentials and neural exchange-correlation functionals rely on massive parameterizations at the expense of transparency, yet remain vulnerable to barrier outliers, open-shell convergence failures, or gas-phase transition-state ordering inversions. Here we show that a language-model agent, given explicit physical constraints and five brief milestone prompts, drives analytical formulation, failure diagnosis, and parameter compression to yield GQC-Rxn-3c: a self-consistent Kohn-Sham composite functional with 16 fitted exact rational parameters and no neural layers inside the SCF cycle. Trained jointly on reaction energies and coupled-cluster path forces via implicit adjoint differentiation, the model underwent three diagnostic redesign cycles--two cutting free parameters (20->17->16)--while force supervision cuts held-out path-force errors by ~40% over matched energy-only refits. Trained on 10 main-group elements and supporting 72 (H-La, Hf-Rn), GQC-Rxn-3c reaches 1.82 kcal/mol MAE on held-out BH9 barriers at 5.1-7.5x single-GPU speedups over triple-zeta $ω$B97M-V and Skala-1.1 on a 45-atom molecule, matching triple-zeta accuracy on zero-metal-training closed-shell organometallics (1.54-1.98 kcal/mol on MOBH28/MOR41). On hundred-atom open-shell Ni(III) catalysts, it achieves 100% convergence (including in continuum solvent, capturing a dielectric sign reversal inaccessible to vacuum MLIPs) and matches composite gas-phase DFT diastereomeric ordering on all 9/9 fixed-geometry pairs. On 160 post-freeze prospective barriers (158 converged), it records 3.47 kcal/mol MAE--ahead of r$^2$SCAN-3c yet behind triple-zeta hybrids (within uncertainty of $ω$B97X-3c and MACE-OMOL-0)--exposing delocalization and polar-bonding limits while showing how constrained human-AI discovery can compress rather than inflate physical theories.

## Provider details
- **Arxiv Id:** 2612.33414
- **Categories:** ["physics.chem-ph"]
