---
title: Differentiable 3D Quantum Transport Beyond Potentials
type: arxiv
source: https://arxiv.org/abs/2612.06186
canonical_url: https://arxiv.org/abs/2612.06186
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Eshwar R A
- Shreyus Goutham Kumar
published: '2026-12-03'
abstract: 'The design variables of a nanoscale electron device are mostly material
  and geometric: layer thicknesses, alloy compositions and cross-sections. Gradient-based
  design therefore needs derivatives of the transmission with respect to these quantities,
  whereas existing differentiable transport solvers act on potentials or tight-binding
  matrix elements in one, two or atomistic dimensions. We develop a three-dimensional
  finite-volume NEGF solver whose transmission is differentiated exactly, as a discrete
  model, with respect to the effective-mass field, the cell widths and interface positions,
  the lead parameters and the device-lead coupling. Leads whose mass varies across
  the cross-section are solved exactly and differentiated through Stein equations
  that diagonalise in a transverse basis. The recursive adjoints need 16 times less
  memory than automatic differentiation, and all derivatives agree with finite differences.
  In a resonant-tunnelling nanowire, optimising interface positions outperformed composition-only
  optimisation in all 20 paired runs. Code and data are available at https://github.com/eshwarRA/diff-negf-3d'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.06186'
  categories:
  - cs.LG
  - cond-mat.mtrl-sci
  - math.NA
---

# Differentiable 3D Quantum Transport Beyond Potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.06186
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Eshwar R A, Shreyus Goutham Kumar
- **Published:** 2026-12-03

## Summary
The design variables of a nanoscale electron device are mostly material and geometric: layer thicknesses, alloy compositions and cross-sections. Gradient-based design therefore needs derivatives of the transmission with respect to these quantities, whereas existing differentiable transport solvers act on potentials or tight-binding matrix elements in one, two or atomistic dimensions. We develop a three-dimensional finite-volume NEGF solver whose transmission is differentiated exactly, as a discrete model, with respect to the effective-mass field, the cell widths and interface positions, the lead parameters and the device-lead coupling. Leads whose mass varies across the cross-section are solved exactly and differentiated through Stein equations that diagonalise in a transverse basis. The recursive adjoints need 16 times less memory than automatic differentiation, and all derivatives agree with finite differences. In a resonant-tunnelling nanowire, optimising interface positions outperformed composition-only optimisation in all 20 paired runs. Code and data are available at https://github.com/eshwarRA/diff-negf-3d

## Provider details
- **Arxiv Id:** 2612.06186
- **Categories:** ["cs.LG", "cond-mat.mtrl-sci", "math.NA"]
