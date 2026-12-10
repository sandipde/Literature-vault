---
title: Same accuracy, different physics? Model multiplicity in machine-learned structure-property
  relations
type: arxiv
source: https://arxiv.org/abs/2612.15341
canonical_url: https://arxiv.org/abs/2612.15341
captured_by: auto-scanner
date: '2026-12-10'
captured_at: '2026-12-10T20:31:46+00:00'
last_requested: '2026-12-10T20:31:46+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Mohammed Mahshook
- Rudra Banerjee
published: '2026-12-09'
abstract: 'Machine-learning models are increasingly used to extract structure-property
  relations, not only to predict properties. This assumes that the relations learned
  by the best-performing models are determined by the data. We test this assumption
  using eight regressors from four model families across 25 (property, database, descriptor-tier)
  settings from the Materials Project and JARVIS-DFT. In every setting, two to six
  models achieve test $R^2$ values within 0.05 of the best-performing model. Using
  accumulated local effects for interpretation, we find that these near-optimal models
  typically share only two to eight of their ten most important descriptors. Where
  smooth models are near-optimal, their effect shapes differ systematically from those
  of tree-based models. These disagreements exceed the variation attributable to hyperparameters,
  random seeds, and training samples, and persist for exact kernel models and among
  statistically tied models. However, they rarely imply contradictory physical interpretations:
  sign reversals are uncommon and small, and most disagreement reflects the redistribution
  of a shared trend among correlated descriptors. When summed over such descriptor
  groups, near-optimal models agree on the decrease in bulk modulus with increasing
  volume, the exothermicity of halides, and the gap-widening effect of wide-gap constituents.
  For targets generated from a known physical law, the underlying relation is recovered
  at the group level but is arbitrarily distributed among descriptors within the group.
  Averaging near-optimal models stabilizes the explanations and reduces prediction
  errors on held-out chemical families. These results suggest that structure-property
  relations should be interpreted through descriptor groups on which near-optimal
  models agree, rather than through individual descriptors selected by a single best-performing
  model.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.15341'
  categories:
  - cond-mat.mtrl-sci
---

# Same accuracy, different physics? Model multiplicity in machine-learned structure-property relations

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.15341
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Mohammed Mahshook, Rudra Banerjee
- **Published:** 2026-12-09

## Summary
Machine-learning models are increasingly used to extract structure-property relations, not only to predict properties. This assumes that the relations learned by the best-performing models are determined by the data. We test this assumption using eight regressors from four model families across 25 (property, database, descriptor-tier) settings from the Materials Project and JARVIS-DFT. In every setting, two to six models achieve test $R^2$ values within 0.05 of the best-performing model. Using accumulated local effects for interpretation, we find that these near-optimal models typically share only two to eight of their ten most important descriptors. Where smooth models are near-optimal, their effect shapes differ systematically from those of tree-based models. These disagreements exceed the variation attributable to hyperparameters, random seeds, and training samples, and persist for exact kernel models and among statistically tied models. However, they rarely imply contradictory physical interpretations: sign reversals are uncommon and small, and most disagreement reflects the redistribution of a shared trend among correlated descriptors. When summed over such descriptor groups, near-optimal models agree on the decrease in bulk modulus with increasing volume, the exothermicity of halides, and the gap-widening effect of wide-gap constituents. For targets generated from a known physical law, the underlying relation is recovered at the group level but is arbitrarily distributed among descriptors within the group. Averaging near-optimal models stabilizes the explanations and reduces prediction errors on held-out chemical families. These results suggest that structure-property relations should be interpreted through descriptor groups on which near-optimal models agree, rather than through individual descriptors selected by a single best-performing model.

## Provider details
- **Arxiv Id:** 2612.15341
- **Categories:** ["cond-mat.mtrl-sci"]
