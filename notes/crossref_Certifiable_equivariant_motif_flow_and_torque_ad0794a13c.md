---
title: Certifiable equivariant motif flow and torque readout for frustrated magnetism
type: paper
source: https://doi.org/10.21203/rs.3.rs-12063938/v1
canonical_url: https://doi.org/10.21203/rs.3.rs-12063938/v1
captured_by: auto-scanner
date: '2026-12-24'
captured_at: '2026-12-24T21:47:37+00:00'
last_requested: '2026-12-24T21:47:37+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Rong Fu
- Tianhao Su
- Shunbo Hu
- Musen Li
published: '2026-12-24'
abstract: Abstract Determining ground-state spin textures on (S²)ᴺ for frustrated
  and chiral magnets is NP-hard, yet local solvers stall in topological defects while
  black-box neural networks lack exact magnetic symmetry, optimality proofs, and physical
  transparency. Here we introduce SpinEvo, a three-phase computational framework for
  general 3 × 3 tensor spin Hamiltonians. In Phase I, a unified multi-scale primal–dual
  motif and gauge-renormalization-group network (252,088 parameters, 8-step inference)
  enforces exact O(3) × ℤ₂ᵀ symmetry (ε_T = 0, ε_O(3) ≤ 2.2 × 10⁻¹⁶ in float64). Factorizing
  global topological-barrier escape (8-step motif+RG flow) from local curvature refinement
  (50-step GPU Riemannian L-BFGS) wins or ties 100.0% of 50 five-seed trials against
  equal-time GPU parallel tempering, 94.0% against a larger pairwise ablation, 90.0%
  against equal-time GPU Riemannian Barzilai–Borwein, and 62.0% against equal-time
  random-start GPU Riemannian L-BFGS, while escaping domain walls on 512² (262,144-spin)
  Néel lattices in 4.63 s (−2.33075 versus −2.31785 for 450-step equal-time L-BFGS).
  In Phase II, a 3B × 3B periodic Bloch semidefinite program audited by integer-preserving
  Bareiss–Sylvester minors proves zero-floating-point-error lower bounds L_exact over
  ℚ, including literature-informed multi-sublattice Hamiltonians in TB2J format for
  P2₁3 B20 FeGe (B = 4) and P6₃/mmc Fe₃GeTe₂ (B = 3). In Phase III, non-circular in-operando
  torque readout explains 59.8%–88.8% of velocity variance and distills an autonomous
  zero-neural-network warm-start preconditioner (SpinEvo-Rule).
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.21203/rs.3.rs-12063938/v1
  journal: ''
  publisher: Springer Science and Business Media LLC
  type: posted-content
  subjects: []
---

# Certifiable equivariant motif flow and torque readout for frustrated magnetism

- **Type:** paper
- **Source:** https://doi.org/10.21203/rs.3.rs-12063938/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Rong Fu, Tianhao Su, Shunbo Hu, Musen Li
- **Published:** 2026-12-24

## Summary
Abstract Determining ground-state spin textures on (S²)ᴺ for frustrated and chiral magnets is NP-hard, yet local solvers stall in topological defects while black-box neural networks lack exact magnetic symmetry, optimality proofs, and physical transparency. Here we introduce SpinEvo, a three-phase computational framework for general 3 × 3 tensor spin Hamiltonians. In Phase I, a unified multi-scale primal–dual motif and gauge-renormalization-group network (252,088 parameters, 8-step inference) enforces exact O(3) × ℤ₂ᵀ symmetry (ε_T = 0, ε_O(3) ≤ 2.2 × 10⁻¹⁶ in float64). Factorizing global topological-barrier escape (8-step motif+RG flow) from local curvature refinement (50-step GPU Riemannian L-BFGS) wins or ties 100.0% of 50 five-seed trials against equal-time GPU parallel tempering, 94.0% against a larger pairwise ablation, 90.0% against equal-time GPU Riemannian Barzilai–Borwein, and 62.0% against equal-time random-start GPU Riemannian L-BFGS, while escaping domain walls on 512² (262,144-spin) Néel lattices in 4.63 s (−2.33075 versus −2.31785 for 450-step equal-time L-BFGS). In Phase II, a 3B × 3B periodic Bloch semidefinite program audited by integer-preserving Bareiss–Sylvester minors proves zero-floating-point-error lower bounds L_exact over ℚ, including literature-informed multi-sublattice Hamiltonians in TB2J format for P2₁3 B20 FeGe (B = 4) and P6₃/mmc Fe₃GeTe₂ (B = 3). In Phase III, non-circular in-operando torque readout explains 59.8%–88.8% of velocity variance and distills an autonomous zero-neural-network warm-start preconditioner (SpinEvo-Rule).

## Provider details
- **Doi:** 10.21203/rs.3.rs-12063938/v1
- **Publisher:** Springer Science and Business Media LLC
- **Type:** posted-content
