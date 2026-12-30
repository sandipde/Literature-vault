---
title: 'Exact Mirror Geometry of ReLU Policy Gradient for Homogeneously Constrained
  LQR: The Scalar Case'
type: arxiv
source: https://arxiv.org/abs/2612.46968
canonical_url: https://arxiv.org/abs/2612.46968
captured_by: auto-scanner
date: '2026-12-30'
captured_at: '2026-12-30T12:30:18+00:00'
last_requested: '2026-12-30T12:30:18+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Jhojan A. Rodriguez-Gil
- César A. Uribe
published: '2026-12-29'
abstract: We study the exact mirror geometry of policy-gradient dynamics for the homogeneously
  constrained linear-quadratic regulator (LQR) in the scalar case. It is known that
  the optimal controller for the constrained LQR in this setting is piecewise linear,
  and thus can be represented exactly by a ReLU network. However, representability
  does not imply that policy gradient will learn the optimal controller. Therefore,
  we focus on analyzing the geometry of the training dynamics and the global convergence
  of policy gradient in ReLU-parameterized controllers. We establish that the constrained
  gain problem has a unique finite-cost KKT point whose controller is optimal among
  all admissible controllers. We prove that the projected weight flow induces an exact
  projected mirror flow on the residual gains, with an initialization-dependent hypentropy
  potential and a feasible set that is a product of half-lines in mirror coordinates.
  Under the stated initialization conditions, the projected weight flow is globally
  well-posed and preserves feasibility and activation groups. The cost gap decays
  exponentially, and the gains and weights converge exponentially to the optimal gain
  pair and an initialization-dependent global minimizer, respectively. Additionally,
  we propose a rollout-based discrete-time algorithm with exact policy evaluation
  from noiseless transitions and a Bellman acceptance test. Every applied action is
  feasible, and the retained controllers have nonincreasing finite cost and converge
  almost surely to the optimal controller under the stated initialization and sampling
  conditions for discounted costs. Numerical experiments illustrate these results.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.46968'
  categories:
  - math.OC
---

# Exact Mirror Geometry of ReLU Policy Gradient for Homogeneously Constrained LQR: The Scalar Case

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.46968
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jhojan A. Rodriguez-Gil, César A. Uribe
- **Published:** 2026-12-29

## Summary
We study the exact mirror geometry of policy-gradient dynamics for the homogeneously constrained linear-quadratic regulator (LQR) in the scalar case. It is known that the optimal controller for the constrained LQR in this setting is piecewise linear, and thus can be represented exactly by a ReLU network. However, representability does not imply that policy gradient will learn the optimal controller. Therefore, we focus on analyzing the geometry of the training dynamics and the global convergence of policy gradient in ReLU-parameterized controllers. We establish that the constrained gain problem has a unique finite-cost KKT point whose controller is optimal among all admissible controllers. We prove that the projected weight flow induces an exact projected mirror flow on the residual gains, with an initialization-dependent hypentropy potential and a feasible set that is a product of half-lines in mirror coordinates. Under the stated initialization conditions, the projected weight flow is globally well-posed and preserves feasibility and activation groups. The cost gap decays exponentially, and the gains and weights converge exponentially to the optimal gain pair and an initialization-dependent global minimizer, respectively. Additionally, we propose a rollout-based discrete-time algorithm with exact policy evaluation from noiseless transitions and a Bellman acceptance test. Every applied action is feasible, and the retained controllers have nonincreasing finite cost and converge almost surely to the optimal controller under the stated initialization and sampling conditions for discounted costs. Numerical experiments illustrate these results.

## Provider details
- **Arxiv Id:** 2612.46968
- **Categories:** ["math.OC"]
