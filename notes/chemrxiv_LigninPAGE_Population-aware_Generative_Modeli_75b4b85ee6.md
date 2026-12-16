---
title: 'LigninPAGE: Population-aware Generative Modeling of Lignin Ensembles for Atomistic
  Simulations'
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15008225/v2
canonical_url: https://doi.org/10.26434/chemrxiv.15008225/v2
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T00:53:31+00:00'
last_requested: '2026-12-16T00:53:31+00:00'
issue: scan:mlip-development-chemrxiv
status: to-read
authors:
- Anthony Val Camposano
- Hampus Gummesson Svensson
- Karl Löwenmark
- Aleksandar Y. Mehandzhiyski
- Igor Zozoulenko
published: '2026-12-15'
abstract: Lignin is a structurally heterogeneous biopolymer whose monomer composition,
  interunit linkage types, branching, and molecular-weight distribution vary across
  plant sources and among individual polymer chains. This heterogeneity is essential
  for understanding lignin self-assembly and morphology but is difficult to represent
  in molecular dynamics simulations because existing rule-based and stochastic generators
  become inefficient at larger chains. Here, we present LigninPAGE, a population-aware
  generative framework that combines autoregressive molecular generation with reinforcement
  learning to generate chemically diverse lignin ensembles constrained by experimentally
  informed population statistics. Trained on approximately 1M lignin structures generated
  using LigninGraphs and represented as SMILES, the model is subsequently optimized
  to reproduce feedstock-specific monomer compositions, interunit-linkage distributions,
  molecular-weight statistics, and branching. Unlike conventional molecule-centered
  reinforcement learning, our approach evaluates generated structures collectively
  and assigns rewards based on their contributions to the target population statistics.
  We show that this approach enables feedstock-specific conditioning across hardwood,
  softwood, and herbaceous lignin while preserving structural diversity and generating
  reproducible population statistics. Once conditioned, LigninPAGE achieves a 17-fold
  faster generation time than LigninGraphs enabling efficient generation of large
  molecular populations. Molecular-fingerprint and Uniform Manifold Approximation
  and Projection (UMAP) dimensionality-reduction analyses indicate that the generated
  structures predominantly occupy the chemical space represented by the training dataset
  while producing structures unseen in the training dataset. LigninPAGE also includes
  modules to automate the conversion of the generated lignin structures into three-dimensional,
  force-field-parameterized, solvated molecular systems ready for molecular dynamics
  simulations. Together, these capabilities provide a direct route from experimentally
  informed lignin population statistics to atomistic molecular systems. This approach
  facilitates explicit incorporation of molecular heterogeneity into atomistic simulations
  and opens the possibility for systematic investigations of how it governs lignin
  aggregation, morphology, and self-assembly.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15008225/v2
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# LigninPAGE: Population-aware Generative Modeling of Lignin Ensembles for Atomistic Simulations

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15008225/v2
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Anthony Val Camposano, Hampus Gummesson Svensson, Karl Löwenmark, Aleksandar Y. Mehandzhiyski, Igor Zozoulenko
- **Published:** 2026-12-15

## Summary
Lignin is a structurally heterogeneous biopolymer whose monomer composition, interunit linkage types, branching, and molecular-weight distribution vary across plant sources and among individual polymer chains. This heterogeneity is essential for understanding lignin self-assembly and morphology but is difficult to represent in molecular dynamics simulations because existing rule-based and stochastic generators become inefficient at larger chains. Here, we present LigninPAGE, a population-aware generative framework that combines autoregressive molecular generation with reinforcement learning to generate chemically diverse lignin ensembles constrained by experimentally informed population statistics. Trained on approximately 1M lignin structures generated using LigninGraphs and represented as SMILES, the model is subsequently optimized to reproduce feedstock-specific monomer compositions, interunit-linkage distributions, molecular-weight statistics, and branching. Unlike conventional molecule-centered reinforcement learning, our approach evaluates generated structures collectively and assigns rewards based on their contributions to the target population statistics. We show that this approach enables feedstock-specific conditioning across hardwood, softwood, and herbaceous lignin while preserving structural diversity and generating reproducible population statistics. Once conditioned, LigninPAGE achieves a 17-fold faster generation time than LigninGraphs enabling efficient generation of large molecular populations. Molecular-fingerprint and Uniform Manifold Approximation and Projection (UMAP) dimensionality-reduction analyses indicate that the generated structures predominantly occupy the chemical space represented by the training dataset while producing structures unseen in the training dataset. LigninPAGE also includes modules to automate the conversion of the generated lignin structures into three-dimensional, force-field-parameterized, solvated molecular systems ready for molecular dynamics simulations. Together, these capabilities provide a direct route from experimentally informed lignin population statistics to atomistic molecular systems. This approach facilitates explicit incorporation of molecular heterogeneity into atomistic simulations and opens the possibility for systematic investigations of how it governs lignin aggregation, morphology, and self-assembly.

## Provider details
- **Doi:** 10.26434/chemrxiv.15008225/v2
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
