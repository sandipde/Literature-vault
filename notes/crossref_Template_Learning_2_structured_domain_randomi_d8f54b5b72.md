---
title: 'Template Learning 2: structured domain randomization and on-the-fly simulation
  for particle picking in cryo-electron tomography'
type: paper
source: https://doi.org/10.64898/2026.12.10.772825
canonical_url: https://doi.org/10.64898/2026.12.10.772825
captured_by: auto-scanner
date: '2026-12-13'
captured_at: '2026-12-13T19:41:09+00:00'
last_requested: '2026-12-13T19:41:09+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Inzhu Tanoz
- Jean-Yves Tinevez
- Mikhail Eltsov
- Mohamad Harastani
published: '2026-12-13'
abstract: 'Particle picking is a bottleneck in cryo-electron tomography (cryo-ET):
  template matching is slow and prone to false positives, whereas supervised deep
  learning requires target- and dataset-specific annotations. Template Learning trains
  networks on simulations generated from target structures alone, but its first version
  relied on user-defined crowding and target abundance, while costly atomic-level
  physics-based simulations limited the range of acquisition settings. Here, we present
  Template Learning 2 (TL2), which addresses these limitations. First, self-configuring
  structured domain randomization assembles clean specimen volumes from templates
  of one or more targets, varying target composition, conformation, abundance and
  crowding. Second, the cryo-ET forward model is simulated on the fly per training
  patch, with resampled acquisition parameters. A network (here, DeepFinder) is trained
  in approximately one day on a single GPU and can be used directly or fine-tuned
  on experimental annotations. On EMPIAR-10988 phase-plate tomograms, simulation-only
  networks detected ribosomes nearly as accurately as DeePiCt and DeepFinder trained
  on eight annotated tomograms (median per-tomogram F1 of 0.77 across three models
  versus 0.79-0.83), outperforming them after fine-tuning on two annotated tomograms
  for ribosomes (0.85) and eight for the rarer fatty acid synthase (0.54 versus 0.46).
  For nucleosomes, varying crowding and abundance increased mean recovery of expert
  annotations from 69% to 89% on purified chromosomes and from 35% to 63% in situ.
  On the phantom dataset of the Chan Zuckerberg Imaging Institute CryoET Object Identification
  challenge, a simulation-pretrained network fine-tuned on seven training tomograms
  outperformed the organizers'' supervised DeepFinder and DeepETPicker baselines (F4
  of 0.72 versus 0.57 and 0.68).'
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.64898/2026.12.10.772825
  journal: ''
  publisher: openRxiv
  type: posted-content
  subjects: []
---

# Template Learning 2: structured domain randomization and on-the-fly simulation for particle picking in cryo-electron tomography

- **Type:** paper
- **Source:** https://doi.org/10.64898/2026.12.10.772825
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Inzhu Tanoz, Jean-Yves Tinevez, Mikhail Eltsov, Mohamad Harastani
- **Published:** 2026-12-13

## Summary
Particle picking is a bottleneck in cryo-electron tomography (cryo-ET): template matching is slow and prone to false positives, whereas supervised deep learning requires target- and dataset-specific annotations. Template Learning trains networks on simulations generated from target structures alone, but its first version relied on user-defined crowding and target abundance, while costly atomic-level physics-based simulations limited the range of acquisition settings. Here, we present Template Learning 2 (TL2), which addresses these limitations. First, self-configuring structured domain randomization assembles clean specimen volumes from templates of one or more targets, varying target composition, conformation, abundance and crowding. Second, the cryo-ET forward model is simulated on the fly per training patch, with resampled acquisition parameters. A network (here, DeepFinder) is trained in approximately one day on a single GPU and can be used directly or fine-tuned on experimental annotations. On EMPIAR-10988 phase-plate tomograms, simulation-only networks detected ribosomes nearly as accurately as DeePiCt and DeepFinder trained on eight annotated tomograms (median per-tomogram F1 of 0.77 across three models versus 0.79-0.83), outperforming them after fine-tuning on two annotated tomograms for ribosomes (0.85) and eight for the rarer fatty acid synthase (0.54 versus 0.46). For nucleosomes, varying crowding and abundance increased mean recovery of expert annotations from 69% to 89% on purified chromosomes and from 35% to 63% in situ. On the phantom dataset of the Chan Zuckerberg Imaging Institute CryoET Object Identification challenge, a simulation-pretrained network fine-tuned on seven training tomograms outperformed the organizers' supervised DeepFinder and DeepETPicker baselines (F4 of 0.72 versus 0.57 and 0.68).

## Provider details
- **Doi:** 10.64898/2026.12.10.772825
- **Publisher:** openRxiv
- **Type:** posted-content
