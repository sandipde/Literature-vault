---
title: Fast training of bespoke Open Force Field valence parameters using machine
  learning interatomic potentials
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15004169/v3
canonical_url: https://doi.org/10.26434/chemrxiv.15004169/v3
captured_by: auto-scanner
date: '2026-12-02'
captured_at: '2026-12-02T14:16:38+00:00'
last_requested: '2026-12-02T14:16:38+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Finlay Clark
- Thomas Pope
- Sarah Maier
- Simon Boothroyd
- Joshua T. Horton
- Kevin Ryczko
- Andrea Bortolato
- Daniel J. Cole
published: '2026-12-01'
abstract: Molecular mechanics force fields enable the thorough sampling required for
  applications such as alchemical binding free energy calculations for computer-aided
  drug design. However, parameters from transferable molecular mechanics force fields
  can be unreliable, and training accurate molecule-specific parameters against quantum
  mechanical (QM) reference data is slow. Here, we present presto (https://github.com/cole-group/presto),
  a Python package for fast training of bespoke SMIRKS-Native Open Force Field (SMIRNOFF)
  format force fields. presto generates training data using high-temperature molecular
  dynamics with well-tempered metadynamics. It iteratively fits all valence parameters
  to energies and forces from transferable machine learning interatomic potentials
  (MLIPs). By leveraging fast MLIP evaluations and training on the GPU using PyTorch
  (via the packages smee and descent), the fully-automated workflow completes in around
  22 minutes for a 44-atom molecule on a single GPU. presto reduces torsion scan errors
  by a factor of three relative to Open Force Field Sage 2.3.0 on 400 molecules from
  TorsionNet500. It also achieves torsion scan performance comparable to direct QM
  fitting on a benchmark dataset of fragmented drug-like molecules, and relative conformer
  energies of 510 molecules from the set of Folmsbee and Hutchison are significantly
  improved compared to both Sage and espaloma. presto allows simultaneous fitting
  of congeneric series with partially shared parameters. It produces comparable relative
  binding free energy performance to OpenFF 1.3.1 (Parsley) on systems where Parsley
  already performs well, and may improve performance in cases where initial parameters
  are particularly poor.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15004169/v3
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# Fast training of bespoke Open Force Field valence parameters using machine learning interatomic potentials

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15004169/v3
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Finlay Clark, Thomas Pope, Sarah Maier, Simon Boothroyd, Joshua T. Horton, Kevin Ryczko, Andrea Bortolato, Daniel J. Cole
- **Published:** 2026-12-01

## Summary
Molecular mechanics force fields enable the thorough sampling required for applications such as alchemical binding free energy calculations for computer-aided drug design. However, parameters from transferable molecular mechanics force fields can be unreliable, and training accurate molecule-specific parameters against quantum mechanical (QM) reference data is slow. Here, we present presto (https://github.com/cole-group/presto), a Python package for fast training of bespoke SMIRKS-Native Open Force Field (SMIRNOFF) format force fields. presto generates training data using high-temperature molecular dynamics with well-tempered metadynamics. It iteratively fits all valence parameters to energies and forces from transferable machine learning interatomic potentials (MLIPs). By leveraging fast MLIP evaluations and training on the GPU using PyTorch (via the packages smee and descent), the fully-automated workflow completes in around 22 minutes for a 44-atom molecule on a single GPU. presto reduces torsion scan errors by a factor of three relative to Open Force Field Sage 2.3.0 on 400 molecules from TorsionNet500. It also achieves torsion scan performance comparable to direct QM fitting on a benchmark dataset of fragmented drug-like molecules, and relative conformer energies of 510 molecules from the set of Folmsbee and Hutchison are significantly improved compared to both Sage and espaloma. presto allows simultaneous fitting of congeneric series with partially shared parameters. It produces comparable relative binding free energy performance to OpenFF 1.3.1 (Parsley) on systems where Parsley already performs well, and may improve performance in cases where initial parameters are particularly poor.

## Provider details
- **Doi:** 10.26434/chemrxiv.15004169/v3
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
