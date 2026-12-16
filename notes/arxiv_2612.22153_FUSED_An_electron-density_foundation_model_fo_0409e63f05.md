---
title: 'FUSED: An electron-density foundation model for large-scale materials'
type: arxiv
source: https://arxiv.org/abs/2612.22153
canonical_url: https://arxiv.org/abs/2612.22153
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T00:53:31+00:00'
last_requested: '2026-12-16T00:53:31+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Ning Mao
- Gen Zu
- Claudia Felser
- Yang Zhang
published: '2026-12-14'
abstract: For large-scale materials, including twisted, incommensurate, and disordered
  systems, unit cells containing thousands of atoms make density functional theory
  computationally expensive and sometimes difficult even to reach self-consistency.
  Machine-learning electronic models have so far generally reached such cells one
  material at a time, whereas universal models have been benchmarked on small cells.
  To overcome this limitation, one needs a learned quantity that is sufficiently local
  to transfer from small cells to large ones, while still correcting the long-range
  electrostatics, together with a representation whose size is independent of the
  number of chemical elements. In this work, we introduce the Fully-relativistic Universal
  Site-resolved Electron Density (FUSED) model, a foundation model for the all-electron
  Kohn-Sham density in the site-resolved form, which we generate with the full-potential
  local-orbital code FPLO. The site-resolved density is local, unique, and well conditioned,
  and it fixes the long-range electrostatics exactly via its low-order multipole moments.
  A single radial basis, derived from the training densities themselves and independent
  of the basis set of the FPLO code, is shared across all elements and materials.
  This basis compresses the density to approximately 6 kB per atom, so that the training
  set of 67k fully relativistic bilayer unit cells occupies 4.6 GB. With the electron
  density inferred by the foundation model, a single non-self-consistent step reproduces
  the self-consistent bands of moiré, incommensurate and disordered structures with
  a mean error of 1.85 meV.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.22153'
  categories:
  - cond-mat.mtrl-sci
  - physics.comp-ph
---

# FUSED: An electron-density foundation model for large-scale materials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.22153
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Ning Mao, Gen Zu, Claudia Felser, Yang Zhang
- **Published:** 2026-12-14

## Summary
For large-scale materials, including twisted, incommensurate, and disordered systems, unit cells containing thousands of atoms make density functional theory computationally expensive and sometimes difficult even to reach self-consistency. Machine-learning electronic models have so far generally reached such cells one material at a time, whereas universal models have been benchmarked on small cells. To overcome this limitation, one needs a learned quantity that is sufficiently local to transfer from small cells to large ones, while still correcting the long-range electrostatics, together with a representation whose size is independent of the number of chemical elements. In this work, we introduce the Fully-relativistic Universal Site-resolved Electron Density (FUSED) model, a foundation model for the all-electron Kohn-Sham density in the site-resolved form, which we generate with the full-potential local-orbital code FPLO. The site-resolved density is local, unique, and well conditioned, and it fixes the long-range electrostatics exactly via its low-order multipole moments. A single radial basis, derived from the training densities themselves and independent of the basis set of the FPLO code, is shared across all elements and materials. This basis compresses the density to approximately 6 kB per atom, so that the training set of 67k fully relativistic bilayer unit cells occupies 4.6 GB. With the electron density inferred by the foundation model, a single non-self-consistent step reproduces the self-consistent bands of moiré, incommensurate and disordered structures with a mean error of 1.85 meV.

## Provider details
- **Arxiv Id:** 2612.22153
- **Categories:** ["cond-mat.mtrl-sci", "physics.comp-ph"]
