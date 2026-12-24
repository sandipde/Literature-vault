---
title: 'Buckling-PIKAN: An energy-based Kolmogorov-Arnold network for post-buckling
  analysis'
type: arxiv
source: https://arxiv.org/abs/2612.39244
canonical_url: https://arxiv.org/abs/2612.39244
captured_by: auto-scanner
date: '2026-12-24'
captured_at: '2026-12-24T12:04:48+00:00'
last_requested: '2026-12-24T12:04:48+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Fanbo Gao
- Huichao Liu
- Yilun Liu
- Yan Chen
published: '2026-12-23'
abstract: Post-buckling drives slender solids from smooth global waves near onset
  to localized curvature, wrinkling patterns, snap-back, or kink bands. Capturing
  this progression along a chosen equilibrium branch requires a displacement field
  whose spatial scales adapt with load. We present Buckling-PIKAN, an energy-based
  Kolmogorov-Arnold network built on trainable sinusoidal edge functions whose frequencies
  and phases evolve during total potential energy minimization, paired with hard kinematic
  boundary constraints and incremental continuation. Across simply supported, clamped,
  and periodic Euler-Bernoulli beams, Buckling-PIKAN detects first-mode buckling onset
  within 0.625% of the theoretical critical strain in all 45 runs. On representative
  fifth- and eighth-order simply supported paths, all three tested KAN bases match
  finite-element loads within 0.10% near onset, whereas a standard multilayer perceptron
  overshoots by up to 7.64% and 15.92%. Retaining the same sinusoidal edge architecture
  across two- and three-dimensional structures, Buckling-PIKAN resolves membrane-force
  and bending-energy redistribution in compressed square plates, spot, stripe, and
  labyrinth wrinkle morphologies in supported films, snap-back and diamond buckling
  in imperfect cylindrical shells, and thickness-dependent arching, folding, and kink
  localization in layered van der Waals solids. These results show that trainable
  sinusoidal KANs provide a compact, differentiable variational framework for nonlinear
  post-buckling across slender thin-walled structures and coupled interaction energies.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.39244'
  categories:
  - cond-mat.mtrl-sci
  - cs.AI
  - physics.comp-ph
---

# Buckling-PIKAN: An energy-based Kolmogorov-Arnold network for post-buckling analysis

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.39244
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Fanbo Gao, Huichao Liu, Yilun Liu, Yan Chen
- **Published:** 2026-12-23

## Summary
Post-buckling drives slender solids from smooth global waves near onset to localized curvature, wrinkling patterns, snap-back, or kink bands. Capturing this progression along a chosen equilibrium branch requires a displacement field whose spatial scales adapt with load. We present Buckling-PIKAN, an energy-based Kolmogorov-Arnold network built on trainable sinusoidal edge functions whose frequencies and phases evolve during total potential energy minimization, paired with hard kinematic boundary constraints and incremental continuation. Across simply supported, clamped, and periodic Euler-Bernoulli beams, Buckling-PIKAN detects first-mode buckling onset within 0.625% of the theoretical critical strain in all 45 runs. On representative fifth- and eighth-order simply supported paths, all three tested KAN bases match finite-element loads within 0.10% near onset, whereas a standard multilayer perceptron overshoots by up to 7.64% and 15.92%. Retaining the same sinusoidal edge architecture across two- and three-dimensional structures, Buckling-PIKAN resolves membrane-force and bending-energy redistribution in compressed square plates, spot, stripe, and labyrinth wrinkle morphologies in supported films, snap-back and diamond buckling in imperfect cylindrical shells, and thickness-dependent arching, folding, and kink localization in layered van der Waals solids. These results show that trainable sinusoidal KANs provide a compact, differentiable variational framework for nonlinear post-buckling across slender thin-walled structures and coupled interaction energies.

## Provider details
- **Arxiv Id:** 2612.39244
- **Categories:** ["cond-mat.mtrl-sci", "cs.AI", "physics.comp-ph"]
