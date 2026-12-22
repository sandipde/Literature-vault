---
title: Staged Crystal Generation for Structure Prediction and Bandgap-Guided Discovery
type: arxiv
source: https://arxiv.org/abs/2612.33361
canonical_url: https://arxiv.org/abs/2612.33361
captured_by: auto-scanner
date: '2026-12-22'
captured_at: '2026-12-22T21:48:00+00:00'
last_requested: '2026-12-22T21:48:00+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Jiaqi Wan
- Zhennan Zhang
- Haoting Zhang
- Junjie Wang
- Jian Sun
published: '2026-12-20'
abstract: Crystal structure prediction and property-guided materials discovery rely
  on generating plausible crystal candidates, yet chemical composition, lattice parameters,
  and atomic coordinates have distinct representations and conditional dependencies.
  Monolithic sequence models require large parameter counts and struggle to propagate
  structural conditions accurately across variables. Here we present StageCrystal,
  a staged framework that decouples crystal generation into conditionally linked composition,
  lattice, and fractional-coordinate modules, using feature-wise linear modulation
  (FiLM) and cross-attention to unify crystal structure prediction and bandgap-guided
  design. Given composition alone, StageCrystal (about 65 M parameters, under one-third
  the size of 200 M-scale autoregressive baselines) exceeds an 80% match rate across
  20 candidates on MP-20, outperforming 200 M-scale counterparts. For 3.0 eV wide-bandgap
  discovery, StageCrystal (about 42 M parameters) achieves a 6.3% overall yield of
  stability-, novelty-, and first-principles-verified target candidates. Ablations
  confirm that lattice FiLM conditioning and coordinate cross-attention drive these
  gains, establishing dependency-aware modular decoupling as a compact paradigm for
  crystal generation.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.33361'
  categories:
  - cond-mat.mtrl-sci
  - cs.LG
  - physics.comp-ph
---

# Staged Crystal Generation for Structure Prediction and Bandgap-Guided Discovery

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.33361
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jiaqi Wan, Zhennan Zhang, Haoting Zhang, Junjie Wang, Jian Sun
- **Published:** 2026-12-20

## Summary
Crystal structure prediction and property-guided materials discovery rely on generating plausible crystal candidates, yet chemical composition, lattice parameters, and atomic coordinates have distinct representations and conditional dependencies. Monolithic sequence models require large parameter counts and struggle to propagate structural conditions accurately across variables. Here we present StageCrystal, a staged framework that decouples crystal generation into conditionally linked composition, lattice, and fractional-coordinate modules, using feature-wise linear modulation (FiLM) and cross-attention to unify crystal structure prediction and bandgap-guided design. Given composition alone, StageCrystal (about 65 M parameters, under one-third the size of 200 M-scale autoregressive baselines) exceeds an 80% match rate across 20 candidates on MP-20, outperforming 200 M-scale counterparts. For 3.0 eV wide-bandgap discovery, StageCrystal (about 42 M parameters) achieves a 6.3% overall yield of stability-, novelty-, and first-principles-verified target candidates. Ablations confirm that lattice FiLM conditioning and coordinate cross-attention drive these gains, establishing dependency-aware modular decoupling as a compact paradigm for crystal generation.

## Provider details
- **Arxiv Id:** 2612.33361
- **Categories:** ["cond-mat.mtrl-sci", "cs.LG", "physics.comp-ph"]
