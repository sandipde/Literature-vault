---
title: 'Local natural orbital coupled-cluster theory with gradients I: Analytical
  formalism and implementation'
type: arxiv
source: https://arxiv.org/abs/2612.29382
canonical_url: https://arxiv.org/abs/2612.29382
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T10:55:02+00:00'
last_requested: '2026-12-18T10:55:02+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Yu Jin
- Bokang Hou
- Zhenling Wang
- Jiace Sun
- Xing Zhang
- Sandeep Sharma
- Garnet Kin-Lic Chan
- Huanchen Zhai
- Timothy C. Berkelbach
published: '2026-12-17'
abstract: We derive and implement analytical nuclear gradients for local natural orbital
  coupled-cluster theory with single, double, and perturbative triple excitations
  [LNO-CCSD(T)] based on a closed-shell Hartree-Fock reference. Starting from the
  coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting
  for the response of molecular orbitals, localized occupied orbitals, molecular MP2
  amplitudes, retained fragment orbital spaces, and fragment coupled-cluster amplitudes.
  Combined with density fitting and a memory-efficient treatment of the molecular
  MP2 amplitudes and their response, the present implementation enables energy and
  gradient calculations for systems containing 2,000 atomic orbitals in a few hours
  and 4,000-5,000 atomic orbitals in 1-2 days, all on a single computational node.
  We examine the accuracy and smoothness of LNO-CCSD(T) potential energy surfaces
  and demonstrate that an MP2 correction for LNO truncation improves the accuracy
  of both energies and analytical nuclear gradients. Applications to the water octamer
  yield sub-milliangstrom agreement with the canonical CCSD(T) equilibrium geometry
  at tight truncation thresholds and root-mean-square errors in harmonic vibrational
  frequencies below 4 cm$^{-1}$ for all thresholds considered. We further demonstrate
  the feasibility of transition-state optimization for a molecular complex containing
  63 atoms and 2,203 atomic orbitals. These developments enable high-accuracy investigations
  of molecular structures, chemical reactions, and vibrational properties beyond the
  practical reach of canonical CCSD(T), as well as the nuclear forces needed for the
  efficient training of machine-learning interatomic potentials.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.29382'
  categories:
  - physics.chem-ph
---

# Local natural orbital coupled-cluster theory with gradients I: Analytical formalism and implementation

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.29382
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Yu Jin, Bokang Hou, Zhenling Wang, Jiace Sun, Xing Zhang, Sandeep Sharma, Garnet Kin-Lic Chan, Huanchen Zhai, Timothy C. Berkelbach
- **Published:** 2026-12-17

## Summary
We derive and implement analytical nuclear gradients for local natural orbital coupled-cluster theory with single, double, and perturbative triple excitations [LNO-CCSD(T)] based on a closed-shell Hartree-Fock reference. Starting from the coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting for the response of molecular orbitals, localized occupied orbitals, molecular MP2 amplitudes, retained fragment orbital spaces, and fragment coupled-cluster amplitudes. Combined with density fitting and a memory-efficient treatment of the molecular MP2 amplitudes and their response, the present implementation enables energy and gradient calculations for systems containing 2,000 atomic orbitals in a few hours and 4,000-5,000 atomic orbitals in 1-2 days, all on a single computational node. We examine the accuracy and smoothness of LNO-CCSD(T) potential energy surfaces and demonstrate that an MP2 correction for LNO truncation improves the accuracy of both energies and analytical nuclear gradients. Applications to the water octamer yield sub-milliangstrom agreement with the canonical CCSD(T) equilibrium geometry at tight truncation thresholds and root-mean-square errors in harmonic vibrational frequencies below 4 cm$^{-1}$ for all thresholds considered. We further demonstrate the feasibility of transition-state optimization for a molecular complex containing 63 atoms and 2,203 atomic orbitals. These developments enable high-accuracy investigations of molecular structures, chemical reactions, and vibrational properties beyond the practical reach of canonical CCSD(T), as well as the nuclear forces needed for the efficient training of machine-learning interatomic potentials.

## Provider details
- **Arxiv Id:** 2612.29382
- **Categories:** ["physics.chem-ph"]
