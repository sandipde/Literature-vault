---
title: Data-efficient adaptation of machine-learned interatomic potentials for catalysis
  without fine-tuning
type: paper
source: https://doi.org/10.1063/5.0361467
canonical_url: https://doi.org/10.1063/5.0361467
captured_by: auto-scanner
date: '2026-12-09'
captured_at: '2026-12-09T02:15:09+00:00'
last_requested: '2026-12-09T02:15:09+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Avery F. Hill
- Matthew M. Montemore
published: '2026-12-14'
abstract: Machine-learned interatomic potentials (MLIPs) can accelerate discovery
  of catalytic materials, but deployment is limited by transfer errors, anomalous
  relaxations, and uncertainty about a given MLIP’s accuracy for a target task. We
  present a workflow that allows off-the-shelf adaptation across datasets of varying
  types and sizes by filtering unreliable model outputs and switching among ensemble
  strategies as new labels become available. Ten MLIPs spanning multiple architectures
  are evaluated on eight adsorption benchmark datasets covering metallic, oxide, and
  large-adsorbate regimes. Accounting for anomalies in zero-shot prediction improves
  accuracy in some cases, reaching RMSE reductions of up to 31.8% relative to the
  zero-shot all-MLIP baseline evaluated on the same retained structures. To adapt
  to a target dataset, we compare mean-residual correction, linear and regularized
  linear ensembles, and kernel ridge regression. With sparse labels, low-flexibility
  corrections are often most effective, whereas more expressive ensembles become preferable
  as data increase; no single method is uniformly best across budgets or datasets.
  We also test whether the most accurate method can be selected from only a small
  training set on the target task. Cross-validation usually identifies ensembles within
  ≈0.2 eV of the retrospectively best choice in the low-data regime and within 0.05
  eV at 94.6% of evaluated points at larger budgets. Some methods give uncertainty
  estimates with good empirical coverage, but the most accurate method for a given
  task does not necessarily do so. Together, these results show that effective MLIP
  adaptation requires both inference-time reliability signals and effective selection
  of the method based on the available data.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1063/5.0361467
  journal: The Journal of Chemical Physics
  publisher: AIP Publishing
  type: journal-article
  subjects: []
---

# Data-efficient adaptation of machine-learned interatomic potentials for catalysis without fine-tuning

- **Type:** paper
- **Source:** https://doi.org/10.1063/5.0361467
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Avery F. Hill, Matthew M. Montemore
- **Published:** 2026-12-14

## Summary
Machine-learned interatomic potentials (MLIPs) can accelerate discovery of catalytic materials, but deployment is limited by transfer errors, anomalous relaxations, and uncertainty about a given MLIP’s accuracy for a target task. We present a workflow that allows off-the-shelf adaptation across datasets of varying types and sizes by filtering unreliable model outputs and switching among ensemble strategies as new labels become available. Ten MLIPs spanning multiple architectures are evaluated on eight adsorption benchmark datasets covering metallic, oxide, and large-adsorbate regimes. Accounting for anomalies in zero-shot prediction improves accuracy in some cases, reaching RMSE reductions of up to 31.8% relative to the zero-shot all-MLIP baseline evaluated on the same retained structures. To adapt to a target dataset, we compare mean-residual correction, linear and regularized linear ensembles, and kernel ridge regression. With sparse labels, low-flexibility corrections are often most effective, whereas more expressive ensembles become preferable as data increase; no single method is uniformly best across budgets or datasets. We also test whether the most accurate method can be selected from only a small training set on the target task. Cross-validation usually identifies ensembles within ≈0.2 eV of the retrospectively best choice in the low-data regime and within 0.05 eV at 94.6% of evaluated points at larger budgets. Some methods give uncertainty estimates with good empirical coverage, but the most accurate method for a given task does not necessarily do so. Together, these results show that effective MLIP adaptation requires both inference-time reliability signals and effective selection of the method based on the available data.

## Provider details
- **Doi:** 10.1063/5.0361467
- **Journal:** The Journal of Chemical Physics
- **Publisher:** AIP Publishing
- **Type:** journal-article
