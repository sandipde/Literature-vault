---
title: Benchmarking Universal Machine-Learning Interatomic Potentials for Temperature-Dependent
  Elasticity of Binary and High-Entropy Refractory Carbides
type: paper
source: https://doi.org/10.1021/acs.jcim.6c03686
canonical_url: https://doi.org/10.1021/acs.jcim.6c03686
captured_by: auto-scanner
date: '2026-12-17'
captured_at: '2026-12-17T11:25:14+00:00'
last_requested: '2026-12-17T11:25:14+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Miroslav Lebeda
- Jan Drahokoupil
- Šimon Svoboda
- Petr Vlčák
published: '2026-12-17'
abstract: Abstract Predicting how the stiffness of refractory carbides changes with
  temperature is essential for assessing their high-temperature performance, yet the
  computational cost of ab initio molecular dynamics (AIMD) limits systematic investigations
  across compositions and temperatures. Universal machine-learning interatomic potentials
  (uMLIPs) offer an efficient alternative, but their accuracy for this task remains
  insufficiently established. Here, we benchmark nine uMLIPs against consistent AIMD
  reference data for five binary and two high-entropy (HE) carbides between 300 and
  1200 K. Elastic constants and the corresponding bulk, shear, and Young’s moduli
  are obtained using stress–strain molecular dynamics, explicitly sampling thermal
  atomic motion and anharmonic effects beyond thermal expansion alone. We assess absolute
  elastic properties and thermal softening separately. Relative to AIMD, MACE-MH-1
  achieves the lowest mean absolute percentage error (MAPE, 5.7%), and MACE-MH-1 and
  DPA4 mini reproduce the softening most accurately (mean deviations of 2.5 and 2.3
  percentage points). Static density functional theory calculations show that the
  general underestimation of stiffness mainly reflects too small AIMD volumes caused
  by their low plane-wave cutoff, whereas all uMLIPs reproduce the converged lattice
  parameters within 0.7%. After correcting for this effect, MACE-MH-1 performs comparably
  to five other models (MAPE 7.0–7.9%), while SevenNet-Nano and ALIGNN-FF remain the
  least accurate. Between 300 and 1200 K, the moduli decrease by 11.1% on average,
  of which 9.8% results from the volume expansion and 1.3% from the atomic vibrations.
  C12 exhibits the largest model-dependent errors. The HE carbides are described with
  accuracy comparable to that of the binary carbides, indicating no apparent accuracy
  penalty from chemical complexity. Accuracy instead varies with transition-metal
  composition, with group-V carbides presenting the greatest challenge, particularly
  TaC relative to AIMD. These results identify promising pretrained models for finite-temperature
  elasticity in carbides and show why accurate absolute stiffness and thermal softening
  must be assessed independently.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1021/acs.jcim.6c03686
  journal: 'Journal of Chemical Information

    and Modeling'
  publisher: American Chemical Society (ACS)
  type: journal-article
  subjects: []
---

# Benchmarking Universal Machine-Learning Interatomic Potentials for Temperature-Dependent Elasticity of Binary and High-Entropy Refractory Carbides

- **Type:** paper
- **Source:** https://doi.org/10.1021/acs.jcim.6c03686
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Miroslav Lebeda, Jan Drahokoupil, Šimon Svoboda, Petr Vlčák
- **Published:** 2026-12-17

## Summary
Abstract Predicting how the stiffness of refractory carbides changes with temperature is essential for assessing their high-temperature performance, yet the computational cost of ab initio molecular dynamics (AIMD) limits systematic investigations across compositions and temperatures. Universal machine-learning interatomic potentials (uMLIPs) offer an efficient alternative, but their accuracy for this task remains insufficiently established. Here, we benchmark nine uMLIPs against consistent AIMD reference data for five binary and two high-entropy (HE) carbides between 300 and 1200 K. Elastic constants and the corresponding bulk, shear, and Young’s moduli are obtained using stress–strain molecular dynamics, explicitly sampling thermal atomic motion and anharmonic effects beyond thermal expansion alone. We assess absolute elastic properties and thermal softening separately. Relative to AIMD, MACE-MH-1 achieves the lowest mean absolute percentage error (MAPE, 5.7%), and MACE-MH-1 and DPA4 mini reproduce the softening most accurately (mean deviations of 2.5 and 2.3 percentage points). Static density functional theory calculations show that the general underestimation of stiffness mainly reflects too small AIMD volumes caused by their low plane-wave cutoff, whereas all uMLIPs reproduce the converged lattice parameters within 0.7%. After correcting for this effect, MACE-MH-1 performs comparably to five other models (MAPE 7.0–7.9%), while SevenNet-Nano and ALIGNN-FF remain the least accurate. Between 300 and 1200 K, the moduli decrease by 11.1% on average, of which 9.8% results from the volume expansion and 1.3% from the atomic vibrations. C12 exhibits the largest model-dependent errors. The HE carbides are described with accuracy comparable to that of the binary carbides, indicating no apparent accuracy penalty from chemical complexity. Accuracy instead varies with transition-metal composition, with group-V carbides presenting the greatest challenge, particularly TaC relative to AIMD. These results identify promising pretrained models for finite-temperature elasticity in carbides and show why accurate absolute stiffness and thermal softening must be assessed independently.

## Provider details
- **Doi:** 10.1021/acs.jcim.6c03686
- **Journal:** Journal of Chemical Information
and Modeling
- **Publisher:** American Chemical Society (ACS)
- **Type:** journal-article
