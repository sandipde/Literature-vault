---
title: Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows
  and Fine-Tuned Machine Learning Interatomic Potentials
type: arxiv
source: https://arxiv.org/abs/2612.05888
canonical_url: https://arxiv.org/abs/2612.05888
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Harveen Kaur
- Edgar Olehnovics
- Venkat Kapil
- Matteo Salvalaglio
published: '2026-12-03'
abstract: Predicting thermodynamic stability of molecular crystals requires accurate
  free energy calculations where both the energetic and entropic contributions are
  estimated from first-principles-derived anharmonic potential energy surfaces. Traditionally,
  thermodynamic integration-based approaches are used for free energy estimation,
  but the need for multiple intermediate states to achieve sufficient configurational
  overlap between consecutive states under free energy perturbation makes these approaches
  computationally expensive, even for simulations using (fine-tuned) foundation machine
  learning interatomic potentials. In this work, we apply normalizing flows in combination
  with fine-tuned machine learning interatomic potentials to estimate first-principles-quality
  anharmonic free energy in a computationally efficient single-shot manner. We use
  fine-tuned MACE-MP0-b3 foundation models at the vdW-DF2 level to sample potential
  energy surfaces via classical NVT simulations, thereby including anharmonic energetic
  contributions. Samples from molecular dynamics were then used to train normalizing-flow
  models to obtain anharmonic entropic contributions. Anharmonic lattice free energies
  calculated using this approach are compared with the harmonic approximation, which
  acts as a baseline reference here. Across X23, anharmonic lattice free-energy corrections
  have a mean absolute magnitude of 0.85 kJ/mol, exceed 1 kJ/mol for approximately
  40% of the systems, and are predominantly associated with configurational entropic
  contributions (approximately 1.00 kJ/mol of mean absolute magnitude), rather than
  energetic contributions (approximately 0.27 kJ/mol). These corrections are comparable
  to the free-energy differences separating competing molecular crystal polymorphs,
  highlighting the importance of accounting for anharmonicity when predicting their
  relative thermodynamic stability.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.05888'
  categories:
  - cond-mat.mtrl-sci
  - physics.chem-ph
---

# Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.05888
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Harveen Kaur, Edgar Olehnovics, Venkat Kapil, Matteo Salvalaglio
- **Published:** 2026-12-03

## Summary
Predicting thermodynamic stability of molecular crystals requires accurate free energy calculations where both the energetic and entropic contributions are estimated from first-principles-derived anharmonic potential energy surfaces. Traditionally, thermodynamic integration-based approaches are used for free energy estimation, but the need for multiple intermediate states to achieve sufficient configurational overlap between consecutive states under free energy perturbation makes these approaches computationally expensive, even for simulations using (fine-tuned) foundation machine learning interatomic potentials. In this work, we apply normalizing flows in combination with fine-tuned machine learning interatomic potentials to estimate first-principles-quality anharmonic free energy in a computationally efficient single-shot manner. We use fine-tuned MACE-MP0-b3 foundation models at the vdW-DF2 level to sample potential energy surfaces via classical NVT simulations, thereby including anharmonic energetic contributions. Samples from molecular dynamics were then used to train normalizing-flow models to obtain anharmonic entropic contributions. Anharmonic lattice free energies calculated using this approach are compared with the harmonic approximation, which acts as a baseline reference here. Across X23, anharmonic lattice free-energy corrections have a mean absolute magnitude of 0.85 kJ/mol, exceed 1 kJ/mol for approximately 40% of the systems, and are predominantly associated with configurational entropic contributions (approximately 1.00 kJ/mol of mean absolute magnitude), rather than energetic contributions (approximately 0.27 kJ/mol). These corrections are comparable to the free-energy differences separating competing molecular crystal polymorphs, highlighting the importance of accounting for anharmonicity when predicting their relative thermodynamic stability.

## Provider details
- **Arxiv Id:** 2612.05888
- **Categories:** ["cond-mat.mtrl-sci", "physics.chem-ph"]
