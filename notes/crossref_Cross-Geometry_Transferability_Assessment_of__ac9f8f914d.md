---
title: 'Cross-Geometry Transferability Assessment of Universal Machine Learning Interatomic
  Potentials: From Bulk Materials to Atomic Nanowires'
type: paper
source: https://doi.org/10.1021/acsanm.6c03788
canonical_url: https://doi.org/10.1021/acsanm.6c03788
captured_by: auto-scanner
date: '2026-12-24'
captured_at: '2026-12-24T21:47:37+00:00'
last_requested: '2026-12-24T21:47:37+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Pedro H. M. Zanineli
- Bruno Focassio
- Gabriel R. Schleder
published: '2026-12-24'
abstract: Abstract Universal machine-learning interatomic potentials (MLIPs) enable
  atomistic simulations at substantially lower computational cost than first-principles
  methods, but their reliability across structural geometries remains insufficiently
  understood. Here, we construct a density-functional-theory dataset of ZrO2 configurations
  spanning bulk, slab, particle, neck, and atomically thin wire environments motivated
  by an experimentally observed ZrO2 desintering process involving neck thinning and
  atomic wire formation. We first benchmark 26 pretrained MLIPs and observe pronounced
  geometry-dependent degradation in zero-shot predictions. Without any target-domain
  training, and after training-only reference-energy alignment, ORB-V3 yields an aligned
  energy RMSE of 31.27 meV atom−1 and the lowest force RMSE among the evaluated models,
  197.3 meV Å−1. We then compare zero-shot inference, fine-tuning, and training from
  scratch strategies. Using validation-based early stopping and best-validation checkpoint
  selection, fine-tuning yields lower energy and force prediction errors than training
  from scratch under the adopted optimization protocol. Geometry-specific fine-tuning
  improves in-domain accuracy but frequently produces negative transfer to other structural
  classes, whereas mixed-geometry fine-tuning reduces cross-geometry errors. Evaluations
  of elastic and vibrational properties, surface energies, and neck dynamics further
  show that rankings based on average energy and force errors do not universally predict
  property-level behavior. These results demonstrate that geometry-diverse target
  data and independent physical validations are necessary when adapting universal
  MLIPs to low-coordination (ionic) nanostructures.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1021/acsanm.6c03788
  journal: ACS Applied Nano Materials
  publisher: American Chemical Society (ACS)
  type: journal-article
  subjects: []
---

# Cross-Geometry Transferability Assessment of Universal Machine Learning Interatomic Potentials: From Bulk Materials to Atomic Nanowires

- **Type:** paper
- **Source:** https://doi.org/10.1021/acsanm.6c03788
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Pedro H. M. Zanineli, Bruno Focassio, Gabriel R. Schleder
- **Published:** 2026-12-24

## Summary
Abstract Universal machine-learning interatomic potentials (MLIPs) enable atomistic simulations at substantially lower computational cost than first-principles methods, but their reliability across structural geometries remains insufficiently understood. Here, we construct a density-functional-theory dataset of ZrO2 configurations spanning bulk, slab, particle, neck, and atomically thin wire environments motivated by an experimentally observed ZrO2 desintering process involving neck thinning and atomic wire formation. We first benchmark 26 pretrained MLIPs and observe pronounced geometry-dependent degradation in zero-shot predictions. Without any target-domain training, and after training-only reference-energy alignment, ORB-V3 yields an aligned energy RMSE of 31.27 meV atom−1 and the lowest force RMSE among the evaluated models, 197.3 meV Å−1. We then compare zero-shot inference, fine-tuning, and training from scratch strategies. Using validation-based early stopping and best-validation checkpoint selection, fine-tuning yields lower energy and force prediction errors than training from scratch under the adopted optimization protocol. Geometry-specific fine-tuning improves in-domain accuracy but frequently produces negative transfer to other structural classes, whereas mixed-geometry fine-tuning reduces cross-geometry errors. Evaluations of elastic and vibrational properties, surface energies, and neck dynamics further show that rankings based on average energy and force errors do not universally predict property-level behavior. These results demonstrate that geometry-diverse target data and independent physical validations are necessary when adapting universal MLIPs to low-coordination (ionic) nanostructures.

## Provider details
- **Doi:** 10.1021/acsanm.6c03788
- **Journal:** ACS Applied Nano Materials
- **Publisher:** American Chemical Society (ACS)
- **Type:** journal-article
