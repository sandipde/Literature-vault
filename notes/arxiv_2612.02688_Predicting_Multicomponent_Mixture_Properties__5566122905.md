---
title: Predicting Multicomponent Mixture Properties with Hierarchical Representation
  Learning
type: arxiv
source: https://arxiv.org/abs/2612.02688
canonical_url: https://arxiv.org/abs/2612.02688
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Luca Mondonico
- Jacob Florian
- Ryan Lam
- Yi Cui
- Zhenan Bao
published: '2026-12-01'
abstract: The properties of multicomponent mixtures, from battery electrolytes to
  ionic liquids and deep eutectic solvents, depend on the molecular structure of each
  component, the composition and the interactions among components. Machine-learning
  models for such mixtures often assign fixed solvent and salt roles or accept only
  a single salt, which limits the formulations they can represent. Here we introduce
  PerForm, a hierarchical model that represents a mixture from chemical moieties to
  molecules to the full formulation and treats all components interchangeably, so
  that one architecture handles variable numbers of solvents and salts, including
  salt-free mixtures, with predictions invariant to component order. On public benchmarks
  of ionic conductivity, viscosity, density and enthalpy of mixing, PerForm achieves
  state-of-the-art performance on four of the five tasks against seven baselines,
  reducing root-mean-square error by up to 26% relative to the strongest baseline,
  without pretraining or three-dimensional structures. Ablations attribute this performance
  to both the moiety-level molecular encoder and attention across components, and
  the model generalizes to unseen compositions. We further validate PerForm experimentally
  by measuring the conductivity of published electrolyte formulations excluded from
  its training data.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.02688'
  categories:
  - cs.LG
  - cond-mat.mtrl-sci
  - physics.chem-ph
---

# Predicting Multicomponent Mixture Properties with Hierarchical Representation Learning

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.02688
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Luca Mondonico, Jacob Florian, Ryan Lam, Yi Cui, Zhenan Bao
- **Published:** 2026-12-01

## Summary
The properties of multicomponent mixtures, from battery electrolytes to ionic liquids and deep eutectic solvents, depend on the molecular structure of each component, the composition and the interactions among components. Machine-learning models for such mixtures often assign fixed solvent and salt roles or accept only a single salt, which limits the formulations they can represent. Here we introduce PerForm, a hierarchical model that represents a mixture from chemical moieties to molecules to the full formulation and treats all components interchangeably, so that one architecture handles variable numbers of solvents and salts, including salt-free mixtures, with predictions invariant to component order. On public benchmarks of ionic conductivity, viscosity, density and enthalpy of mixing, PerForm achieves state-of-the-art performance on four of the five tasks against seven baselines, reducing root-mean-square error by up to 26% relative to the strongest baseline, without pretraining or three-dimensional structures. Ablations attribute this performance to both the moiety-level molecular encoder and attention across components, and the model generalizes to unseen compositions. We further validate PerForm experimentally by measuring the conductivity of published electrolyte formulations excluded from its training data.

## Provider details
- **Arxiv Id:** 2612.02688
- **Categories:** ["cs.LG", "cond-mat.mtrl-sci", "physics.chem-ph"]
