---
title: Data-Efficient Construction of Material-Specific Machine-Learning Interatomic
  Potentials from Ab Initio Molecular Dynamics Trajectories
type: paper
source: https://doi.org/10.1021/acs.jcim.6c02807
canonical_url: https://doi.org/10.1021/acs.jcim.6c02807
captured_by: auto-scanner
date: '2026-12-14'
captured_at: '2026-12-14T21:56:21+00:00'
last_requested: '2026-12-14T21:56:21+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Jonas Hänseroth
- Christian Dreßler
published: '2026-12-14'
abstract: Abstract Large-scale pretrained machine-learning interatomic potentials,
  so-called universal or foundation models, provide an appealing starting point for
  atomistic simulations, but their accuracy for material-specific observables often
  remains limited without additional reference data (fine-tuning). Here, we systematically
  quantify how much first-principles data are required to convert universal models
  into ab initio-accurate material-specific potentials, and we ask whether fine-tuning
  is necessarily preferable to training models from scratch. We compare five universal
  MLIP frameworks, MACE-MP-0 (small), SevenNet-0, GRACE-1L-OAM, MatterSim-v1.0.0–5M,
  and ORB-v2, across seven chemically diverse systems incorporating rare and reactive
  events. Fine-tuning on only 10 AIMD-derived configurations is for the investigated
  systems insufficient; 200 configurations succeed in favorable cases, but the outcome
  remains strongly system-dependent. By contrast, 2000 AIMD configurations constitute
  a robust default, yielding low force and energy errors and reproducing the investigated
  material-specific observables in most cases. Moderately dense subsampling of the
  AIMD trajectory reduces the required trajectory length 10-fold without substantially
  degrading model quality. Training from scratch on the same data sets is competitive
  with, and often slightly more accurate than, naive fine-tuning for MACE and SevenNet,
  whereas GRACE requires more data in this setting. The energy profile for a sulfur-vacancy
  jump in MoS2 demonstrates that low trajectory-level errors do not necessarily guarantee
  a correct reaction energy profile, highlighting the need for observable-level validation.
  Finally, we show that averaging independently trained models improves predictions
  in scarce-data regimes at no additional first-principles cost. Together, these results
  provide practical guidelines for converting limited AIMD reference data into reliable
  material-specific MLIPs for nanosecond-time-scale simulations at near-DFT accuracy.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1021/acs.jcim.6c02807
  journal: 'Journal of Chemical Information

    and Modeling'
  publisher: American Chemical Society (ACS)
  type: journal-article
  subjects: []
---

# Data-Efficient Construction of Material-Specific Machine-Learning Interatomic Potentials from Ab Initio Molecular Dynamics Trajectories

- **Type:** paper
- **Source:** https://doi.org/10.1021/acs.jcim.6c02807
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Jonas Hänseroth, Christian Dreßler
- **Published:** 2026-12-14

## Summary
Abstract Large-scale pretrained machine-learning interatomic potentials, so-called universal or foundation models, provide an appealing starting point for atomistic simulations, but their accuracy for material-specific observables often remains limited without additional reference data (fine-tuning). Here, we systematically quantify how much first-principles data are required to convert universal models into ab initio-accurate material-specific potentials, and we ask whether fine-tuning is necessarily preferable to training models from scratch. We compare five universal MLIP frameworks, MACE-MP-0 (small), SevenNet-0, GRACE-1L-OAM, MatterSim-v1.0.0–5M, and ORB-v2, across seven chemically diverse systems incorporating rare and reactive events. Fine-tuning on only 10 AIMD-derived configurations is for the investigated systems insufficient; 200 configurations succeed in favorable cases, but the outcome remains strongly system-dependent. By contrast, 2000 AIMD configurations constitute a robust default, yielding low force and energy errors and reproducing the investigated material-specific observables in most cases. Moderately dense subsampling of the AIMD trajectory reduces the required trajectory length 10-fold without substantially degrading model quality. Training from scratch on the same data sets is competitive with, and often slightly more accurate than, naive fine-tuning for MACE and SevenNet, whereas GRACE requires more data in this setting. The energy profile for a sulfur-vacancy jump in MoS2 demonstrates that low trajectory-level errors do not necessarily guarantee a correct reaction energy profile, highlighting the need for observable-level validation. Finally, we show that averaging independently trained models improves predictions in scarce-data regimes at no additional first-principles cost. Together, these results provide practical guidelines for converting limited AIMD reference data into reliable material-specific MLIPs for nanosecond-time-scale simulations at near-DFT accuracy.

## Provider details
- **Doi:** 10.1021/acs.jcim.6c02807
- **Journal:** Journal of Chemical Information
and Modeling
- **Publisher:** American Chemical Society (ACS)
- **Type:** journal-article
