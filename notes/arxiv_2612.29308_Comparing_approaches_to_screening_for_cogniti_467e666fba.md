---
title: Comparing approaches to screening for cognitive impairment during sleep studies
  in the George B. Moody PhysioNet Challenge 2026
type: arxiv
source: https://arxiv.org/abs/2612.29308
canonical_url: https://arxiv.org/abs/2612.29308
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T10:55:02+00:00'
last_requested: '2026-12-18T10:55:02+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Xavier A Velez
- Audrey Weigle
- Qichen Li
- Zuzana Koscova
- Haoqi Sun
- Shenghan Wen
- Umakanth Katwa
- Robert Thomas
- Dennis Hwang
- Lynn M Trotti
- Emmanuel Mignot
- Reza Sameni
- Samaneh Nasiri
- M Brandon Westover
- Yashar Kiarashi
- Matthew A Reyna
- Gari D Clifford
published: '2026-12-17'
abstract: Sleep disturbances are associated with early neurodegeneration, and polysomnography
  (PSG) captures electrocortical, motor, autonomic, and respiratory physiology that
  may contain biomarkers of cognitive decline. The George B. Moody PhysioNet Challenge
  2026 asked teams to predict mild cognitive impairment, Alzheimer's disease, or dementia
  one to six years after a clinical PSG. Submissions were evaluated using age-conditioned
  AUROC (AC-AUROC) on data from a held-out institution. Identical data and evaluation
  across teams enabled comparison of modeling choices. We analyzed 41 submissions
  by tracing training and inference code with large language model assistance and
  manual verification. A 26-item rubric captured architecture, training objectives,
  signal and annotation inputs, and demographics. A five-class architectural taxonomy
  explained 26% of performance-rank variance, and we profiled 700 library calls. Teams
  combining classical machine learning with custom neural networks, without pretrained
  foundation models, achieved the highest AC-AUROC (mean 0.70 vs. 0.61-0.65; FDR-adjusted
  q = 0.018). Custom representation learning had the strongest positive association
  with performance (FDR-adjusted q = 0.002), whereas frozen foundation models showed
  no detectable association. Electrooculography input was negatively associated with
  performance, potentially reflecting broad multimodal input without an effective
  integration strategy. Fusion modeling with ECG or EMG was positively associated
  with performance. Similarity in library calls tracked similarity in performance
  (Mantel r = 0.20; p = 0.002). The best submissions achieved AC-AUROC below 0.75,
  suggesting that a single night of PSG contains information associated with future
  cognitive impairment but may not yet support reliable screening.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.29308'
  categories:
  - q-bio.QM
  - cs.LG
  - eess.SP
---

# Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.29308
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Xavier A Velez, Audrey Weigle, Qichen Li, Zuzana Koscova, Haoqi Sun, Shenghan Wen, Umakanth Katwa, Robert Thomas, Dennis Hwang, Lynn M Trotti, Emmanuel Mignot, Reza Sameni, Samaneh Nasiri, M Brandon Westover, Yashar Kiarashi, Matthew A Reyna, Gari D Clifford
- **Published:** 2026-12-17

## Summary
Sleep disturbances are associated with early neurodegeneration, and polysomnography (PSG) captures electrocortical, motor, autonomic, and respiratory physiology that may contain biomarkers of cognitive decline. The George B. Moody PhysioNet Challenge 2026 asked teams to predict mild cognitive impairment, Alzheimer's disease, or dementia one to six years after a clinical PSG. Submissions were evaluated using age-conditioned AUROC (AC-AUROC) on data from a held-out institution. Identical data and evaluation across teams enabled comparison of modeling choices. We analyzed 41 submissions by tracing training and inference code with large language model assistance and manual verification. A 26-item rubric captured architecture, training objectives, signal and annotation inputs, and demographics. A five-class architectural taxonomy explained 26% of performance-rank variance, and we profiled 700 library calls. Teams combining classical machine learning with custom neural networks, without pretrained foundation models, achieved the highest AC-AUROC (mean 0.70 vs. 0.61-0.65; FDR-adjusted q = 0.018). Custom representation learning had the strongest positive association with performance (FDR-adjusted q = 0.002), whereas frozen foundation models showed no detectable association. Electrooculography input was negatively associated with performance, potentially reflecting broad multimodal input without an effective integration strategy. Fusion modeling with ECG or EMG was positively associated with performance. Similarity in library calls tracked similarity in performance (Mantel r = 0.20; p = 0.002). The best submissions achieved AC-AUROC below 0.75, suggesting that a single night of PSG contains information associated with future cognitive impairment but may not yet support reliable screening.

## Provider details
- **Arxiv Id:** 2612.29308
- **Categories:** ["q-bio.QM", "cs.LG", "eess.SP"]
