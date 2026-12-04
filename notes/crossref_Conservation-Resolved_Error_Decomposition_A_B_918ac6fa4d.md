---
title: 'Conservation-Resolved Error Decomposition: A Benchmark Axis for Electronic-Structure
  Methods and Machine-Learned Interatomic Potentials'
type: paper
source: https://doi.org/10.1021/acs.jctc.6c01914
canonical_url: https://doi.org/10.1021/acs.jctc.6c01914
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T23:37:45+00:00'
last_requested: '2026-12-04T23:37:45+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Daqian Bian
- Jinjie Guo
- Yichen Zheng
- Han Li
- Tianyue Zhou
- Yuli Li
- Xu Huang
- Yiping Lu
- Yuzhi Xu
published: '2026-12-04'
abstract: Abstract Molecular benchmarks rank methods by how closely they reproduce
  the energies of single molecules. Thermochemical predictions are made with reaction
  energies, in which part of each molecule’s error cancels and the rest survives,
  so the two kinds of benchmark can rank methods in opposite orders. Conservation-resolved
  error decomposition (CRED) projects each molecular error onto the counts a reaction
  balance conserves, from one energy per molecule and no constructed reaction. A balanced
  reaction cancels the projected part and inherits a combination of the orthogonal
  residuals, whose root-mean-square over the molecules is the conservation-resolved
  surviving error (CRSE). CRSE is independent of the energies assigned to isolated
  atoms, so electronic-structure methods and machine-learned interatomic potentials
  sit on one scale. On 17,915 coupled-cluster atomization energies of small molecules,
  CRSE orders five pairs of 12 methods differently from their molecular errors, two
  of them beyond their bootstrap intervals. B3LYP-D3(BJ) leaves 2.36 kcal/mol against
  2.83 for ωB97X-V, the reverse of their molecular-error order. Measured reaction-energy
  errors on W4-17 and GMTKN55 and in a prospective 11-method test follow CRSE across
  methods, and the ordering moves with chemical space. Four of five checkpoints trained
  on OMol25 reach the accuracy of a range-separated hybrid on organic molecules, including
  those that share no molecular graph with OMol25. Over the full H-to-Cl space, the
  five leave 1.6 to 4.3 times the analytic median. On drug-like molecules, CRSE measured
  from single-molecule energies places each of nine learned potentials on the correct
  side of a hybrid functional for 31 independent reactions. The same learned potential
  can reach hybrid-functional accuracy in one chemical domain and leave reaction-visible
  errors well above the analytic median in another, even within its nominal element
  coverage. CRED reads these differences from a molecular benchmark, so a method can
  be evaluated on a single scale for the chemistry it is meant to describe.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1021/acs.jctc.6c01914
  journal: 'Journal of Chemical Theory

    and Computation'
  publisher: American Chemical Society (ACS)
  type: journal-article
  subjects: []
---

# Conservation-Resolved Error Decomposition: A Benchmark Axis for Electronic-Structure Methods and Machine-Learned Interatomic Potentials

- **Type:** paper
- **Source:** https://doi.org/10.1021/acs.jctc.6c01914
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Daqian Bian, Jinjie Guo, Yichen Zheng, Han Li, Tianyue Zhou, Yuli Li, Xu Huang, Yiping Lu, Yuzhi Xu
- **Published:** 2026-12-04

## Summary
Abstract Molecular benchmarks rank methods by how closely they reproduce the energies of single molecules. Thermochemical predictions are made with reaction energies, in which part of each molecule’s error cancels and the rest survives, so the two kinds of benchmark can rank methods in opposite orders. Conservation-resolved error decomposition (CRED) projects each molecular error onto the counts a reaction balance conserves, from one energy per molecule and no constructed reaction. A balanced reaction cancels the projected part and inherits a combination of the orthogonal residuals, whose root-mean-square over the molecules is the conservation-resolved surviving error (CRSE). CRSE is independent of the energies assigned to isolated atoms, so electronic-structure methods and machine-learned interatomic potentials sit on one scale. On 17,915 coupled-cluster atomization energies of small molecules, CRSE orders five pairs of 12 methods differently from their molecular errors, two of them beyond their bootstrap intervals. B3LYP-D3(BJ) leaves 2.36 kcal/mol against 2.83 for ωB97X-V, the reverse of their molecular-error order. Measured reaction-energy errors on W4-17 and GMTKN55 and in a prospective 11-method test follow CRSE across methods, and the ordering moves with chemical space. Four of five checkpoints trained on OMol25 reach the accuracy of a range-separated hybrid on organic molecules, including those that share no molecular graph with OMol25. Over the full H-to-Cl space, the five leave 1.6 to 4.3 times the analytic median. On drug-like molecules, CRSE measured from single-molecule energies places each of nine learned potentials on the correct side of a hybrid functional for 31 independent reactions. The same learned potential can reach hybrid-functional accuracy in one chemical domain and leave reaction-visible errors well above the analytic median in another, even within its nominal element coverage. CRED reads these differences from a molecular benchmark, so a method can be evaluated on a single scale for the chemistry it is meant to describe.

## Provider details
- **Doi:** 10.1021/acs.jctc.6c01914
- **Journal:** Journal of Chemical Theory
and Computation
- **Publisher:** American Chemical Society (ACS)
- **Type:** journal-article
