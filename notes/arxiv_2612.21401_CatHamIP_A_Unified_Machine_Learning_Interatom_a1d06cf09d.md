---
title: 'CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic
  Hamiltonian Model for Heterogeneous Catalysis'
type: arxiv
source: https://arxiv.org/abs/2612.21401
canonical_url: https://arxiv.org/abs/2612.21401
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T00:53:31+00:00'
last_requested: '2026-12-16T00:53:31+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Taishiro Wakamiya
- Atsushi Ishikawa
published: '2026-12-14'
abstract: We present CatHamIP, a single equivariant graph neural network for heterogeneous
  catalysis that predicts energy, forces, stress, and spin-polarized Kohn--Sham Hamiltonian
  matrices of multielement periodic systems in an atomic orbital basis. We pretrained
  CatHamIP on energies, forces, and stresses from a large-scale density-functional
  theory (DFT) dataset and on spin-independent Hamiltonian matrices distilled from
  a general-purpose machine-learning Hamiltonian model, and fine-tuned it on spin-polarized
  DFT data, mainly for metal surfaces and adsorbates. On surface test structures,
  CatHamIP predicted adsorption energies, band energies, and d-band centers with accuracy
  close to that of two standalone models trained separately, one on energy, forces,
  and stress only and the other on Hamiltonian matrices and magnetic moments. It also
  reproduced the well-known correlation between the adsorption energy and the d-band
  center on metals and alloys. For the H$_2$ dissociative adsorption on Cu(111), the
  activation energy relative to gas-phase H$_2$ and the clean surface agreed well
  with DFT calculations along the reaction path. The occupation of the anti-bonding
  $σ^*$ orbital of H$_2$, obtained from the predicted Hamiltonian matrices, increased
  sharply before the transition state, as in DFT, capturing the weakening and cleavage
  of the H--H bond in terms of electronic structure. In molecular dynamics of O on
  Co(0001), the d-band exchange splitting of O-bonded Co atoms correlated positively
  with the Co--O distance, again reproducing the DFT results. CatHamIP enables electronic
  structure analysis to be integrated directly into geometry optimization, reaction
  path searches, and molecular dynamics simulations.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.21401'
  categories:
  - physics.comp-ph
  - cond-mat.mtrl-sci
  - physics.chem-ph
---

# CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic Hamiltonian Model for Heterogeneous Catalysis

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.21401
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Taishiro Wakamiya, Atsushi Ishikawa
- **Published:** 2026-12-14

## Summary
We present CatHamIP, a single equivariant graph neural network for heterogeneous catalysis that predicts energy, forces, stress, and spin-polarized Kohn--Sham Hamiltonian matrices of multielement periodic systems in an atomic orbital basis. We pretrained CatHamIP on energies, forces, and stresses from a large-scale density-functional theory (DFT) dataset and on spin-independent Hamiltonian matrices distilled from a general-purpose machine-learning Hamiltonian model, and fine-tuned it on spin-polarized DFT data, mainly for metal surfaces and adsorbates. On surface test structures, CatHamIP predicted adsorption energies, band energies, and d-band centers with accuracy close to that of two standalone models trained separately, one on energy, forces, and stress only and the other on Hamiltonian matrices and magnetic moments. It also reproduced the well-known correlation between the adsorption energy and the d-band center on metals and alloys. For the H$_2$ dissociative adsorption on Cu(111), the activation energy relative to gas-phase H$_2$ and the clean surface agreed well with DFT calculations along the reaction path. The occupation of the anti-bonding $σ^*$ orbital of H$_2$, obtained from the predicted Hamiltonian matrices, increased sharply before the transition state, as in DFT, capturing the weakening and cleavage of the H--H bond in terms of electronic structure. In molecular dynamics of O on Co(0001), the d-band exchange splitting of O-bonded Co atoms correlated positively with the Co--O distance, again reproducing the DFT results. CatHamIP enables electronic structure analysis to be integrated directly into geometry optimization, reaction path searches, and molecular dynamics simulations.

## Provider details
- **Arxiv Id:** 2612.21401
- **Categories:** ["physics.comp-ph", "cond-mat.mtrl-sci", "physics.chem-ph"]
