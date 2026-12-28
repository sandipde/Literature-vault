---
title: 'Reference-quality bias in uncertainty-quantification benchmarks for universal
  machine-learning interatomic potentials: evidence from molecular systems'
type: paper
source: https://doi.org/10.21203/rs.3.rs-12077661/v1
canonical_url: https://doi.org/10.21203/rs.3.rs-12077661/v1
captured_by: auto-scanner
date: '2026-12-28'
captured_at: '2026-12-28T13:51:28+00:00'
last_requested: '2026-12-28T13:51:28+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Neslinaz Çermik
published: '2026-12-28'
abstract: 'Abstract Uncertainty-quantification (UQ) signals for machine-learning interatomic
  potentials are judged by how well they rank the model''s errors against a reference
  calculation, yet the reference carries error of its own. We show that this reference
  error changes the conclusions of UQ benchmarks, because a signal can be rewarded
  for predicting where the reference is wrong rather than where the model is wrong.
  Holding models, structures and signals fixed, we vary only the reference along a
  PBE ladder (STO-3G, 6-31G*, def2-SVP, loose-numerics and converged def2-TZVP, the
  last used as an operational reference) and score seven training-free signals for
  two universal potentials, MACE-MP-0 and CHGNet, on 370 randomly distorted structures
  of 97 molecules, 157 GFN2-xTB molecular-dynamics snapshots, 36 structures of 15–26-atom
  molecules, and against ωB97X. Three failures appear. (i) With minimal-basis labels
  the ranking of signals degrades (Kendall τ down to 0.52), and real differences between
  signals vanish or reverse. (ii) Split-valence labels, whose noise is about 0.5–0.8
  times the model error, preserve the coarse ranking but change pairwise conclusions
  in both directions: with Holm correction over all signal pairs, def2-SVP labels
  erase between 1 and 11 of the 16–20 significant differences per setting, and in
  one setting declare two differences significant that the operational reference does
  not support; a tied pair of committees is also pushed consistently to one side (in
  97–99% of bootstrap replicates, at borderline unadjusted significance). (iii) Inverse
  nearest-neighbour distance gains apparent skill: for MACE-MP-0 its ρ rises from
  0.011 [−0.061, 0.088] to 0.175 [0.108, 0.253] with def2-SVP, and def2-SVP shifts
  it upward in every set and for both models. The cause is the structure of the noise
  rather than its size: def2-SVP noise is concentrated at short contacts in every
  set (rank correlation with 1/dmin 0.32–0.56), whereas the larger ωB97X–PBE difference
  is not and distorts rankings less, and integration-grid noise is benign. In a molecule-grouped
  held-out test on this data set, split-valence labels suffice for a coarse ranking,
  and a clean set of 10 molecules (about 38 structures) kept the false-claim rate
  for a tied pair near nominal (6%) while detecting a real difference in 95% of draws.'
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.21203/rs.3.rs-12077661/v1
  journal: ''
  publisher: Springer Science and Business Media LLC
  type: posted-content
  subjects: []
---

# Reference-quality bias in uncertainty-quantification benchmarks for universal machine-learning interatomic potentials: evidence from molecular systems

- **Type:** paper
- **Source:** https://doi.org/10.21203/rs.3.rs-12077661/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Neslinaz Çermik
- **Published:** 2026-12-28

## Summary
Abstract Uncertainty-quantification (UQ) signals for machine-learning interatomic potentials are judged by how well they rank the model's errors against a reference calculation, yet the reference carries error of its own. We show that this reference error changes the conclusions of UQ benchmarks, because a signal can be rewarded for predicting where the reference is wrong rather than where the model is wrong. Holding models, structures and signals fixed, we vary only the reference along a PBE ladder (STO-3G, 6-31G*, def2-SVP, loose-numerics and converged def2-TZVP, the last used as an operational reference) and score seven training-free signals for two universal potentials, MACE-MP-0 and CHGNet, on 370 randomly distorted structures of 97 molecules, 157 GFN2-xTB molecular-dynamics snapshots, 36 structures of 15–26-atom molecules, and against ωB97X. Three failures appear. (i) With minimal-basis labels the ranking of signals degrades (Kendall τ down to 0.52), and real differences between signals vanish or reverse. (ii) Split-valence labels, whose noise is about 0.5–0.8 times the model error, preserve the coarse ranking but change pairwise conclusions in both directions: with Holm correction over all signal pairs, def2-SVP labels erase between 1 and 11 of the 16–20 significant differences per setting, and in one setting declare two differences significant that the operational reference does not support; a tied pair of committees is also pushed consistently to one side (in 97–99% of bootstrap replicates, at borderline unadjusted significance). (iii) Inverse nearest-neighbour distance gains apparent skill: for MACE-MP-0 its ρ rises from 0.011 [−0.061, 0.088] to 0.175 [0.108, 0.253] with def2-SVP, and def2-SVP shifts it upward in every set and for both models. The cause is the structure of the noise rather than its size: def2-SVP noise is concentrated at short contacts in every set (rank correlation with 1/dmin 0.32–0.56), whereas the larger ωB97X–PBE difference is not and distorts rankings less, and integration-grid noise is benign. In a molecule-grouped held-out test on this data set, split-valence labels suffice for a coarse ranking, and a clean set of 10 molecules (about 38 structures) kept the false-claim rate for a tied pair near nominal (6%) while detecting a real difference in 95% of draws.

## Provider details
- **Doi:** 10.21203/rs.3.rs-12077661/v1
- **Publisher:** Springer Science and Business Media LLC
- **Type:** posted-content
