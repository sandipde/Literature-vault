---
title: Charge-aware distillation of machine learning interatomic potentials for large-scale
  simulations
type: paper
source: https://doi.org/10.21203/rs.3.rs-12036866/v1
canonical_url: https://doi.org/10.21203/rs.3.rs-12036866/v1
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T15:45:02+00:00'
last_requested: '2026-12-16T15:45:02+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Jeong Woo Han
- Jinuk Moon
published: '2026-12-16'
abstract: Abstract Charge transfer between atoms governs batteries, electrocatalysts
  and ionic melts. Interpreting it requires per-atom charges assigned under a fixed
  partitioning convention, yet DFT provides such charges only for hundreds of atoms
  over tens of picoseconds and large-scale molecular dynamics carries none. Charge-aware
  foundation machine learning interatomic potentials such as QET predict DDEC6-referenced
  per-atom charges but are too costly at this scale. Distillation removes this cost
  but has transferred only mechanical properties such as energies, forces and Hessians,
  and latent charges follow no partitioning convention. We introduce charge-aware
  distillation , making the teacher’s DDEC6 charge an explicit, total-charge-conserving
  target validated along the student’s own trajectories. With every atom now carrying
  a convention-defined charge in every frame, charge transfer can be watched atom
  by atom over thousands of events, revealing which atoms donate and accept charge
  and which local structures control each transfer. The student reproduces QET charges
  to 1.4–5.7 milli-electrons across five materials and fits 50–67 million atoms per
  CPU node. In a molten salt, Cl charge follows Ca coordination, consistent with DFT.
  With a DFT-fine-tuned teacher, the student resolves cation responses to 14,516 proton-transfer
  events at a Ru 2 MnO 4 –water interface; DFT confirms the direction of the Ru response.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.21203/rs.3.rs-12036866/v1
  journal: ''
  publisher: Springer Science and Business Media LLC
  type: posted-content
  subjects: []
---

# Charge-aware distillation of machine learning interatomic potentials for large-scale simulations

- **Type:** paper
- **Source:** https://doi.org/10.21203/rs.3.rs-12036866/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Jeong Woo Han, Jinuk Moon
- **Published:** 2026-12-16

## Summary
Abstract Charge transfer between atoms governs batteries, electrocatalysts and ionic melts. Interpreting it requires per-atom charges assigned under a fixed partitioning convention, yet DFT provides such charges only for hundreds of atoms over tens of picoseconds and large-scale molecular dynamics carries none. Charge-aware foundation machine learning interatomic potentials such as QET predict DDEC6-referenced per-atom charges but are too costly at this scale. Distillation removes this cost but has transferred only mechanical properties such as energies, forces and Hessians, and latent charges follow no partitioning convention. We introduce charge-aware distillation , making the teacher’s DDEC6 charge an explicit, total-charge-conserving target validated along the student’s own trajectories. With every atom now carrying a convention-defined charge in every frame, charge transfer can be watched atom by atom over thousands of events, revealing which atoms donate and accept charge and which local structures control each transfer. The student reproduces QET charges to 1.4–5.7 milli-electrons across five materials and fits 50–67 million atoms per CPU node. In a molten salt, Cl charge follows Ca coordination, consistent with DFT. With a DFT-fine-tuned teacher, the student resolves cation responses to 14,516 proton-transfer events at a Ru 2 MnO 4 –water interface; DFT confirms the direction of the Ru response.

## Provider details
- **Doi:** 10.21203/rs.3.rs-12036866/v1
- **Publisher:** Springer Science and Business Media LLC
- **Type:** posted-content
