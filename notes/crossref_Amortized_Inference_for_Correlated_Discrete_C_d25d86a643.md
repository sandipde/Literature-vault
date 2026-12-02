---
title: Amortized Inference for Correlated Discrete Choice Models via Equivariant Neural
  Networks
type: paper
source: https://doi.org/10.2139/ssrn.7734942
canonical_url: https://doi.org/10.2139/ssrn.7734942
captured_by: auto-scanner
date: '2026-12-02'
captured_at: '2026-12-02T14:16:38+00:00'
last_requested: '2026-12-02T14:16:38+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Easton Huch
- Michael P. Keane
published: '2026-12-01'
abstract: Discrete choice models are fundamental tools in management science, economics,
  and marketing. Logit models dominate applied work because they yield closed-form
  choice probabilities, but IID Gumbel errors impose restrictive substitution patterns.
  We propose an amortized inference approach based on a neural network emulator that
  approximates choice probabilities under general, potentially correlated, error distributions.
  We develop a specialized neural network architecture respecting the invariance properties
  of discrete choice models and provide group-theoretic foundations for universal
  approximation from a minimal set of invariant features. Using Sobolev training,
  the emulator learns choice probabilities and their derivatives, enabling rapid likelihood
  and gradient evaluation. We show that emulator-based maximum likelihood estimators
  are consistent and asymptotically normal under mild approximation conditions. Simulations
  show substantial gains over the GHK simulator in accuracy and speed. Using NielsenIQ
  data on household laundry-detergent purchases, we estimate correlated-probit and
  correlated-Gumbel models with rich household-level random effects. The IID period-error
  restriction—and hence the conditional-IIA restriction underlying conventional mixed
  logit—is strongly rejected. The Bayesian information criterion (BIC) selects a correlated-Gumbel
  model with a three-factor period-error covariance structure. We find that allowing
  correlated period errors materially changes predicted product substitution patterns.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.2139/ssrn.7734942
  journal: ''
  publisher: Elsevier BV
  type: posted-content
  subjects: []
---

# Amortized Inference for Correlated Discrete Choice Models via Equivariant Neural Networks

- **Type:** paper
- **Source:** https://doi.org/10.2139/ssrn.7734942
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Easton Huch, Michael P. Keane
- **Published:** 2026-12-01

## Summary
Discrete choice models are fundamental tools in management science, economics, and marketing. Logit models dominate applied work because they yield closed-form choice probabilities, but IID Gumbel errors impose restrictive substitution patterns. We propose an amortized inference approach based on a neural network emulator that approximates choice probabilities under general, potentially correlated, error distributions. We develop a specialized neural network architecture respecting the invariance properties of discrete choice models and provide group-theoretic foundations for universal approximation from a minimal set of invariant features. Using Sobolev training, the emulator learns choice probabilities and their derivatives, enabling rapid likelihood and gradient evaluation. We show that emulator-based maximum likelihood estimators are consistent and asymptotically normal under mild approximation conditions. Simulations show substantial gains over the GHK simulator in accuracy and speed. Using NielsenIQ data on household laundry-detergent purchases, we estimate correlated-probit and correlated-Gumbel models with rich household-level random effects. The IID period-error restriction—and hence the conditional-IIA restriction underlying conventional mixed logit—is strongly rejected. The Bayesian information criterion (BIC) selects a correlated-Gumbel model with a three-factor period-error covariance structure. We find that allowing correlated period errors materially changes predicted product substitution patterns.

## Provider details
- **Doi:** 10.2139/ssrn.7734942
- **Publisher:** Elsevier BV
- **Type:** posted-content
