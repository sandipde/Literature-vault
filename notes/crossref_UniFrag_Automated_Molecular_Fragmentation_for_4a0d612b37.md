---
title: 'UniFrag: Automated Molecular Fragmentation for Developing Generalizable Machine-Learned
  Interatomic Potentials'
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15015087/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15015087/v1
captured_by: auto-scanner
date: '2026-12-29'
captured_at: '2026-12-29T13:15:52+00:00'
last_requested: '2026-12-29T13:15:52+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Omer Tayfuroglu
published: '2026-12-29'
abstract: The development of generalizable machine-learned interatomic potentials
  (MLIPs) for extended atomistic systems remains challenging owing to the high computational
  cost of generating quantum mechanical (QM) reference data for large and structurally
  diverse materials. Here, we introduce UniFrag , an end-to-end computational framework
  for the automated generation of chemically meaningful, QM-ready molecular fragments
  from metal–organic frameworks (MOFs), covalent organic frameworks (COFs), and macromolecules.
  UniFrag enables scalable and highly parallelized QM reference data generation while
  preserving the local chemical environments of the parent structures. We demonstrate
  its applicability by generating 77 molecular fragments from 77 Mg-based MOFs and
  614 from 607 HCNO-based COFs. Smooth overlap of atomic positions (SOAP) analysis
  revealed average similarity scores exceeding 0.98 between the local atomic environments
  of the generated fragments and those of their parent periodic frameworks for both
  material families. As a step toward developing MLIPs that generalize across entire
  material families, we trained a separate MLIP for each family using only density
  functional theory (DFT) reference energies and atomic forces computed for molecular
  fragments. Molecular dynamics simulations reproduced experimental lattice lengths
  with mean absolute percentage errors of 0.58% for MOFs and 0.48% for COFs. The COF
  MLIP achieved comparable accuracy for previously unseen frameworks and accurately
  captured interlayer interactions. These findings establish UniFrag as a scalable
  framework for the computationally efficient generation of QM reference data and
  the development of generalizable MLIPs for chemically and structurally diverse extended
  systems.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15015087/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# UniFrag: Automated Molecular Fragmentation for Developing Generalizable Machine-Learned Interatomic Potentials

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15015087/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Omer Tayfuroglu
- **Published:** 2026-12-29

## Summary
The development of generalizable machine-learned interatomic potentials (MLIPs) for extended atomistic systems remains challenging owing to the high computational cost of generating quantum mechanical (QM) reference data for large and structurally diverse materials. Here, we introduce UniFrag , an end-to-end computational framework for the automated generation of chemically meaningful, QM-ready molecular fragments from metal–organic frameworks (MOFs), covalent organic frameworks (COFs), and macromolecules. UniFrag enables scalable and highly parallelized QM reference data generation while preserving the local chemical environments of the parent structures. We demonstrate its applicability by generating 77 molecular fragments from 77 Mg-based MOFs and 614 from 607 HCNO-based COFs. Smooth overlap of atomic positions (SOAP) analysis revealed average similarity scores exceeding 0.98 between the local atomic environments of the generated fragments and those of their parent periodic frameworks for both material families. As a step toward developing MLIPs that generalize across entire material families, we trained a separate MLIP for each family using only density functional theory (DFT) reference energies and atomic forces computed for molecular fragments. Molecular dynamics simulations reproduced experimental lattice lengths with mean absolute percentage errors of 0.58% for MOFs and 0.48% for COFs. The COF MLIP achieved comparable accuracy for previously unseen frameworks and accurately captured interlayer interactions. These findings establish UniFrag as a scalable framework for the computationally efficient generation of QM reference data and the development of generalizable MLIPs for chemically and structurally diverse extended systems.

## Provider details
- **Doi:** 10.26434/chemrxiv.15015087/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
