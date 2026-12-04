---
title: 'RECAST: Approaching experimental accuracy in theoretical calculations of crystal
  structures'
type: arxiv
source: https://arxiv.org/abs/2611.39971
canonical_url: https://arxiv.org/abs/2611.39971
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Utkarsh Singh
- Pamela Costa Carvalho
- Erna K. Delczeg-Czirjak
- Olle Eriksson
- Sergei I. Simak
published: '2026-11-29'
abstract: Many physical properties of materials are highly sensitive to their crystal
  structures. However, density-functional theory (DFT) yields systematic errors in
  cell volumes, shapes and atomic positions - a trait that is inherited by machine-learned
  interatomic potentials (MLIPs) trained on DFT data. Here we introduce RECAST (refinement
  of calculated structures), an equivariant method that learns to transform calculated
  structures towards their experimental counterparts. Trained on 18,056 calculated-experimental
  structure pairs, it predicts how each interatomic distance should change. A global
  structural fit incorporates these corrections as an effective energy contribution
  balanced against crystal stiffness, concentrating deformation in softer modes. RECAST
  lowers the held-out mean volume error from 4.12% to 0.85% and removes a third of
  the cell-shape and half of the bond-length error. Training it on universal-MLIP
  relaxations yields comparable gains, enabling their structures to be corrected towards
  experiment on the fly. Calculated structures can thus approach experimental accuracy
  without measurement.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2611.39971'
  categories:
  - cond-mat.mtrl-sci
  - physics.comp-ph
---

# RECAST: Approaching experimental accuracy in theoretical calculations of crystal structures

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2611.39971
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Utkarsh Singh, Pamela Costa Carvalho, Erna K. Delczeg-Czirjak, Olle Eriksson, Sergei I. Simak
- **Published:** 2026-11-29

## Summary
Many physical properties of materials are highly sensitive to their crystal structures. However, density-functional theory (DFT) yields systematic errors in cell volumes, shapes and atomic positions - a trait that is inherited by machine-learned interatomic potentials (MLIPs) trained on DFT data. Here we introduce RECAST (refinement of calculated structures), an equivariant method that learns to transform calculated structures towards their experimental counterparts. Trained on 18,056 calculated-experimental structure pairs, it predicts how each interatomic distance should change. A global structural fit incorporates these corrections as an effective energy contribution balanced against crystal stiffness, concentrating deformation in softer modes. RECAST lowers the held-out mean volume error from 4.12% to 0.85% and removes a third of the cell-shape and half of the bond-length error. Training it on universal-MLIP relaxations yields comparable gains, enabling their structures to be corrected towards experiment on the fly. Calculated structures can thus approach experimental accuracy without measurement.

## Provider details
- **Arxiv Id:** 2611.39971
- **Categories:** ["cond-mat.mtrl-sci", "physics.comp-ph"]
