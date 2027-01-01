---
title: A Distant Molecule Exposes Errors in the Reactivity Trends of Machine-Learned
  Interatomic Potentials
type: arxiv
source: https://arxiv.org/abs/2612.49426
canonical_url: https://arxiv.org/abs/2612.49426
captured_by: auto-scanner
date: '2027-01-01'
captured_at: '2027-01-01T22:31:06+00:00'
last_requested: '2027-01-01T22:31:06+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Hossein Batebi
published: '2026-12-30'
abstract: Chemists adjust the rate of a reaction by changing substituents, even far
  from the bonds that form or break. Potentials learned from quantum chemical data
  predict such effects at low cost, but not necessarily for the right reason. Many
  potentials adjust atomic charges over the entire system, which is known to let charge
  pass between distant molecules. Here we show that this artifact is related to errors
  in predicted reactivity trends and that a local charge adjustment suppresses it.
  As a test, we placed nitrobenzene or N,N-dimethylaniline 100 Angstrom away from
  a reaction, where exchanging them has no influence. In 18 of 24 released models,
  the exchange changed the barrier of ester hydrolysis or a Diels-Alder reaction,
  by up to 1.9 kcal/mol, whereas genuine remote effects are about 1 kcal/mol. This
  false effect tracked the direction of errors for bonded substituents, and five models
  with a large false effect contradicted published rate constants. We then trained
  twelve models further with a global or local charge adjustment. Both versions reached
  a mean error of 0.22 kcal/mol for new esters, but their errors for the Diels-Alder
  reaction, which was absent from training, were 0.74 and 0.39 kcal/mol. The local
  version repaired the trends on average, but not the absolute barriers. The test
  does not detect models that transmit too little of an effect and was not informative
  for aldehyde hydration. The test is provided as a program, requires no reference
  data and reveals whether a model responds to a molecule that cannot matter.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.49426'
  categories:
  - physics.chem-ph
---

# A Distant Molecule Exposes Errors in the Reactivity Trends of Machine-Learned Interatomic Potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.49426
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Hossein Batebi
- **Published:** 2026-12-30

## Summary
Chemists adjust the rate of a reaction by changing substituents, even far from the bonds that form or break. Potentials learned from quantum chemical data predict such effects at low cost, but not necessarily for the right reason. Many potentials adjust atomic charges over the entire system, which is known to let charge pass between distant molecules. Here we show that this artifact is related to errors in predicted reactivity trends and that a local charge adjustment suppresses it. As a test, we placed nitrobenzene or N,N-dimethylaniline 100 Angstrom away from a reaction, where exchanging them has no influence. In 18 of 24 released models, the exchange changed the barrier of ester hydrolysis or a Diels-Alder reaction, by up to 1.9 kcal/mol, whereas genuine remote effects are about 1 kcal/mol. This false effect tracked the direction of errors for bonded substituents, and five models with a large false effect contradicted published rate constants. We then trained twelve models further with a global or local charge adjustment. Both versions reached a mean error of 0.22 kcal/mol for new esters, but their errors for the Diels-Alder reaction, which was absent from training, were 0.74 and 0.39 kcal/mol. The local version repaired the trends on average, but not the absolute barriers. The test does not detect models that transmit too little of an effect and was not informative for aldehyde hydration. The test is provided as a program, requires no reference data and reveals whether a model responds to a molecule that cannot matter.

## Provider details
- **Arxiv Id:** 2612.49426
- **Categories:** ["physics.chem-ph"]
