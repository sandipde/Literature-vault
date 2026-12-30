---
title: How Training Labels and Physical Descriptors Shape Predictions of Superconducting
  Transition Temperatures
type: arxiv
source: https://arxiv.org/abs/2612.47067
canonical_url: https://arxiv.org/abs/2612.47067
captured_by: auto-scanner
date: '2026-12-30'
captured_at: '2026-12-30T22:38:42+00:00'
last_requested: '2026-12-30T22:38:42+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Akilan Ramasamy
- Leonardo Matone
- Jorge Vega Bazantes
- Huibo Cao
- Daniel B. Straus
- Aron Culotta
- Jianwei Sun
- Ruiqi Zhang
published: '2026-12-29'
abstract: Predicting the superconducting transition temperature Tc with machine learning
  is a central topic in condensed-matter physics and materials science. Two limitations
  are the reliability of experimental training labels and how materials are represented.
  We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that
  no transition was observed down to the experimental limit or that no Tc was reported.
  We resolve 3,236 of 3,966 such entries. In cross-validation grouped by chemical
  system on the same 7,935 verified compounds, label curation lowers mean squared
  logarithmic error by about a third across three feature sets and five models, including
  three graph neural networks. We also develop 51 physics-informed magnetic, electronic,
  and structural (PIMES) features encoding carrier doping relative to the undoped
  parent, active-site geometry, magnetic impurities, local magnetism, and the density
  of states at the Fermi level. We estimate the latter from available Materials Project
  data for the parent without new first-principles calculations. With curated labels,
  composition plus PIMES gives the lowest error among the three XGBoost representations
  at every training size tested. Adding PIMES lowers mean test error by 1.4-8.5% across
  two tree ensembles and three graph neural networks, including pretrained models.
  These results demonstrate the importance of reliable experimental labels and compact
  physics-informed descriptors for predicting Tc
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.47067'
  categories:
  - cond-mat.supr-con
  - cond-mat.mtrl-sci
---

# How Training Labels and Physical Descriptors Shape Predictions of Superconducting Transition Temperatures

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.47067
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Akilan Ramasamy, Leonardo Matone, Jorge Vega Bazantes, Huibo Cao, Daniel B. Straus, Aron Culotta, Jianwei Sun, Ruiqi Zhang
- **Published:** 2026-12-29

## Summary
Predicting the superconducting transition temperature Tc with machine learning is a central topic in condensed-matter physics and materials science. Two limitations are the reliability of experimental training labels and how materials are represented. We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that no transition was observed down to the experimental limit or that no Tc was reported. We resolve 3,236 of 3,966 such entries. In cross-validation grouped by chemical system on the same 7,935 verified compounds, label curation lowers mean squared logarithmic error by about a third across three feature sets and five models, including three graph neural networks. We also develop 51 physics-informed magnetic, electronic, and structural (PIMES) features encoding carrier doping relative to the undoped parent, active-site geometry, magnetic impurities, local magnetism, and the density of states at the Fermi level. We estimate the latter from available Materials Project data for the parent without new first-principles calculations. With curated labels, composition plus PIMES gives the lowest error among the three XGBoost representations at every training size tested. Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models. These results demonstrate the importance of reliable experimental labels and compact physics-informed descriptors for predicting Tc

## Provider details
- **Arxiv Id:** 2612.47067
- **Categories:** ["cond-mat.supr-con", "cond-mat.mtrl-sci"]
