---
title: 'CatalyticSkills: An Agent-Executable Framework for Machine Learning Interatomic
  Potential-Driven Homogeneous Catalyst Design and Evaluation'
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15014565/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15014565/v1
captured_by: auto-scanner
date: '2026-12-21'
captured_at: '2026-12-21T12:32:49+00:00'
last_requested: '2026-12-21T12:32:49+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Kun Tang
- Yongwen Zhang
- Yujing Zhao
- Lei Zhang
- Jian Du
- Qingwei Meng
- Qilei Liu
published: '2026-12-21'
abstract: High-throughput computational screening of homogeneous catalysts requires
  evaluating transition states, catalytic cycles, and conformer ensembles across large
  libraries, which remains computationally prohibitive with density functional theory
  (DFT) alone. Although foundation machine learning interatomic potentials (MLIPs)
  substantially accelerate atomistic calculations, routine catalyst screening still
  demands consistent three-dimensional structure generation, reliable saddle-point
  refinement, solvation treatment, and automated chemical validation. Here, we present
  CatalyticSkills, a modular, agent-executable framework of reusable scientific skills
  that pairs general-purpose large language model (LLM) agents with deterministic
  chemical validation for MLIP-driven homogeneous catalyst evaluation. Through standardized
  interfaces, these skills integrate template-guided structure assembly, constrained
  preoptimization, analytical-Hessian-assisted saddle-point refinement, implicit solvation,
  conformational sampling, ligand-property extraction, and reaction-mode verification.
  Guided by natural-language instructions, LLM agents invoke these skills for large-scale
  organocatalyst screening and transition-metal ligand evaluation. The framework was
  evaluated through two autonomous workflow demonstrations and two complementary applications
  in homogeneous catalysis. In a screen of 3,838 tertiary amines for the Morita–Baylis–Hillman
  reaction, constrained preoptimization raises proton-transfer transition-state convergence
  from 40.54% to 99.17%, and subsequent multistage MLIP and DFT catalytic-cycle refinement
  identifies 15 candidates with higher predicted turnover frequencies than triethylenediamine
  (DABCO). In Rh-catalyzed hydroformylation, MLIP-refined conformer ensembles of key
  reaction states and computed ligand-probe descriptors model experimental regioselectivity
  across 21 bidentate phosphorus ligands, achieving Q 2 = 0.615, r = 0.791 and MAE
  = 0.119 kcal·mol −1 under nested leave-one-ligand-out cross-validation.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15014565/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# CatalyticSkills: An Agent-Executable Framework for Machine Learning Interatomic Potential-Driven Homogeneous Catalyst Design and Evaluation

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15014565/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Kun Tang, Yongwen Zhang, Yujing Zhao, Lei Zhang, Jian Du, Qingwei Meng, Qilei Liu
- **Published:** 2026-12-21

## Summary
High-throughput computational screening of homogeneous catalysts requires evaluating transition states, catalytic cycles, and conformer ensembles across large libraries, which remains computationally prohibitive with density functional theory (DFT) alone. Although foundation machine learning interatomic potentials (MLIPs) substantially accelerate atomistic calculations, routine catalyst screening still demands consistent three-dimensional structure generation, reliable saddle-point refinement, solvation treatment, and automated chemical validation. Here, we present CatalyticSkills, a modular, agent-executable framework of reusable scientific skills that pairs general-purpose large language model (LLM) agents with deterministic chemical validation for MLIP-driven homogeneous catalyst evaluation. Through standardized interfaces, these skills integrate template-guided structure assembly, constrained preoptimization, analytical-Hessian-assisted saddle-point refinement, implicit solvation, conformational sampling, ligand-property extraction, and reaction-mode verification. Guided by natural-language instructions, LLM agents invoke these skills for large-scale organocatalyst screening and transition-metal ligand evaluation. The framework was evaluated through two autonomous workflow demonstrations and two complementary applications in homogeneous catalysis. In a screen of 3,838 tertiary amines for the Morita–Baylis–Hillman reaction, constrained preoptimization raises proton-transfer transition-state convergence from 40.54% to 99.17%, and subsequent multistage MLIP and DFT catalytic-cycle refinement identifies 15 candidates with higher predicted turnover frequencies than triethylenediamine (DABCO). In Rh-catalyzed hydroformylation, MLIP-refined conformer ensembles of key reaction states and computed ligand-probe descriptors model experimental regioselectivity across 21 bidentate phosphorus ligands, achieving Q 2 = 0.615, r = 0.791 and MAE = 0.119 kcal·mol −1 under nested leave-one-ligand-out cross-validation.

## Provider details
- **Doi:** 10.26434/chemrxiv.15014565/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
