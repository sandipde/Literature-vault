---
title: Statistical model distillation for discovery of inelastic constitutive models
  with quantified uncertainty
type: arxiv
source: https://arxiv.org/abs/2612.02550
canonical_url: https://arxiv.org/abs/2612.02550
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Atharva Potnis
- Jorge-Humberto Urrea-Quintero
- David Anton
- Henning Wessels
published: '2026-12-01'
abstract: We present a probabilistic framework based on statistical model distillation
  to discover inelastic constitutive material models with quantified uncertainties.
  Noisy and finite stress-strain observations are subject to non-negligible uncertainty.
  As a consequence, relying on a deterministic point estimate of the material parameters
  can lead to overconfident constitutive model identification and predictions. The
  proposed framework infers a joint probability density over the parameters of a generalized
  standard material model by matching its history-dependent stress response density
  to a Gaussian process conditioned on noisy stress-strain observations. Neural network
  based normalizing flows represent expressive material parameter densities, which
  are determined by minimizing the Wasserstein-1 distance between the target and the
  response density induced by the constitutive model. This transfers the uncertainty
  from the stress-strain response level to the constitutive parameters without requiring
  an explicit prior density on material parameters. We subsequently sparsify the initially
  distilled model based on parameter sensitivities to remove unsupported mechanisms
  and discover the structure of the constitutive model supported by the data. We assess
  the framework on five incompressible benchmark models representing elastic, viscoelastic,
  viscoelastic-elastoplastic, elastic-viscoplastic, and viscoelastic-viscoplastic
  responses and analyze the results statistically.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.02550'
  categories:
  - cond-mat.mtrl-sci
  - cs.LG
---

# Statistical model distillation for discovery of inelastic constitutive models with quantified uncertainty

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.02550
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Atharva Potnis, Jorge-Humberto Urrea-Quintero, David Anton, Henning Wessels
- **Published:** 2026-12-01

## Summary
We present a probabilistic framework based on statistical model distillation to discover inelastic constitutive material models with quantified uncertainties. Noisy and finite stress-strain observations are subject to non-negligible uncertainty. As a consequence, relying on a deterministic point estimate of the material parameters can lead to overconfident constitutive model identification and predictions. The proposed framework infers a joint probability density over the parameters of a generalized standard material model by matching its history-dependent stress response density to a Gaussian process conditioned on noisy stress-strain observations. Neural network based normalizing flows represent expressive material parameter densities, which are determined by minimizing the Wasserstein-1 distance between the target and the response density induced by the constitutive model. This transfers the uncertainty from the stress-strain response level to the constitutive parameters without requiring an explicit prior density on material parameters. We subsequently sparsify the initially distilled model based on parameter sensitivities to remove unsupported mechanisms and discover the structure of the constitutive model supported by the data. We assess the framework on five incompressible benchmark models representing elastic, viscoelastic, viscoelastic-elastoplastic, elastic-viscoplastic, and viscoelastic-viscoplastic responses and analyze the results statistically.

## Provider details
- **Arxiv Id:** 2612.02550
- **Categories:** ["cond-mat.mtrl-sci", "cs.LG"]
