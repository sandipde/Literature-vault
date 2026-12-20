---
title: Assessing Universal Machine-Learned Interatomic Potentials for Carbon Capture
  Simulations
type: paper
source: https://doi.org/10.1021/acs.chemmater.6c02411
canonical_url: https://doi.org/10.1021/acs.chemmater.6c02411
captured_by: auto-scanner
date: '2026-12-20'
captured_at: '2026-12-20T20:24:47+00:00'
last_requested: '2026-12-20T20:24:47+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Thiago Reschützegger
- Guillaume Maurin
- Cíntia Soares
- Natan Padoin
- Felipe Lopes Oliveira
published: '2026-12-20'
abstract: Abstract Nanoporous materials offer a tunable platform for selective carbon
  capture through adsorption, and identifying the best candidates requires computational
  screening built on accurate and transferable models of host−guest interactions.
  Classical force fields (FFs) have enabled rapid large-scale screening but fail to
  accurately describe such interactions for challenging systems, and while universal
  machine-learned interatomic potentials (u-MLIPs) promise to bridge this gap, their
  ability to predict macroscopic adsorption observables across chemically diverse
  frameworks remains largely underexplored. Here we benchmark 25 u-MLIPs against experimental
  CO2 adsorption data for nine metal−organic frameworks (MOFs) spanning rigid open-pore,
  open-metal-site, and confined small-pore classes, and find that quantitative isotherm
  prediction remains out of reach for most evaluated general-purpose models. We show
  that failures trace to two distinct error sources, the MOF−CO2 and the CO2−CO2 interactions,
  whose relative contribution shifts with framework chemistry, so that isotherm accuracy
  cannot be inferred from any single energy metric. In rigid open-pore and confined
  small-pore MOFs, the MOF−CO2 error dominates, while in strongly interacting frameworks
  with open metal site (OMS) both MOF−CO2 and CO2−CO2 descriptions become controlling
  factors, and error cancellation between the two sources can produce simulated accurate
  isotherms for physically incorrect reasons. Dataset composition, rather than architecture
  alone, determines whether a model reaches quantitative accuracy, and models trained
  on explicit MOF−CO2 and multi-molecule CO2 configurations perform most consistently.
  The evaluation protocol introduced here separates the two error sources and defines
  concrete paths for advancing u-MLIPs toward reliable computational screening for
  carbon capture.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1021/acs.chemmater.6c02411
  journal: Chemistry of Materials
  publisher: American Chemical Society (ACS)
  type: journal-article
  subjects: []
---

# Assessing Universal Machine-Learned Interatomic Potentials for Carbon Capture Simulations

- **Type:** paper
- **Source:** https://doi.org/10.1021/acs.chemmater.6c02411
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Thiago Reschützegger, Guillaume Maurin, Cíntia Soares, Natan Padoin, Felipe Lopes Oliveira
- **Published:** 2026-12-20

## Summary
Abstract Nanoporous materials offer a tunable platform for selective carbon capture through adsorption, and identifying the best candidates requires computational screening built on accurate and transferable models of host−guest interactions. Classical force fields (FFs) have enabled rapid large-scale screening but fail to accurately describe such interactions for challenging systems, and while universal machine-learned interatomic potentials (u-MLIPs) promise to bridge this gap, their ability to predict macroscopic adsorption observables across chemically diverse frameworks remains largely underexplored. Here we benchmark 25 u-MLIPs against experimental CO2 adsorption data for nine metal−organic frameworks (MOFs) spanning rigid open-pore, open-metal-site, and confined small-pore classes, and find that quantitative isotherm prediction remains out of reach for most evaluated general-purpose models. We show that failures trace to two distinct error sources, the MOF−CO2 and the CO2−CO2 interactions, whose relative contribution shifts with framework chemistry, so that isotherm accuracy cannot be inferred from any single energy metric. In rigid open-pore and confined small-pore MOFs, the MOF−CO2 error dominates, while in strongly interacting frameworks with open metal site (OMS) both MOF−CO2 and CO2−CO2 descriptions become controlling factors, and error cancellation between the two sources can produce simulated accurate isotherms for physically incorrect reasons. Dataset composition, rather than architecture alone, determines whether a model reaches quantitative accuracy, and models trained on explicit MOF−CO2 and multi-molecule CO2 configurations perform most consistently. The evaluation protocol introduced here separates the two error sources and defines concrete paths for advancing u-MLIPs toward reliable computational screening for carbon capture.

## Provider details
- **Doi:** 10.1021/acs.chemmater.6c02411
- **Journal:** Chemistry of Materials
- **Publisher:** American Chemical Society (ACS)
- **Type:** journal-article
