---
title: 'Toward crystal structure prediction with on-the-fly machine-learned potentials:
  proton-disordered ice VII at 30 GPa'
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15012988/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15012988/v1
captured_by: auto-scanner
date: '2026-11-30'
captured_at: '2026-11-30T16:29:58+00:00'
last_requested: '2026-11-30T16:29:58+00:00'
issue: scan:mlip-development-chemrxiv
status: to-read
authors:
- Brian Ku
- Ran Mo
- Priyamvada Jadaun
- Zhishuo Huang
- Liviu Ungur
published: '2026-11-30'
abstract: Active learning can build potentials for crystal structure prediction from
  random starts. It is unknown whether the training recipe or the random start sets
  their quality, and furthermore, fitting errors do not predict stability in simulation.
  As a first step, we trained five potentials on-the-fly, initialized from randomly
  oriented water molecules on a fixed oxygen lattice. The potentials were validated
  using geometry optimization at 30 GPa using structural metricsincluding Bernal–Fowler
  ice rules—of the proton-disordered ice VII, with MACE-MP-0b2 and TIP4P/2005f as
  references. Refitting each run’s existing data at an increased regularization strength
  (10−3), although increased fitting errors, prevented cell collapse to low densities
  observed at the default regularization. On one 3072-atom cell, every potential reaches
  0.3–1.1% below the DFT density after 15 ps of NPT dynamics at 30 GPa. We show that
  active learning with targetted validation close to intended application yields stable
  potentials independent of random initialization. We envision this approach to maximize
  utility of existing datasets and lead to stable, data-efficient learned potentials.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15012988/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# Toward crystal structure prediction with on-the-fly machine-learned potentials: proton-disordered ice VII at 30 GPa

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15012988/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Brian Ku, Ran Mo, Priyamvada Jadaun, Zhishuo Huang, Liviu Ungur
- **Published:** 2026-11-30

## Summary
Active learning can build potentials for crystal structure prediction from random starts. It is unknown whether the training recipe or the random start sets their quality, and furthermore, fitting errors do not predict stability in simulation. As a first step, we trained five potentials on-the-fly, initialized from randomly oriented water molecules on a fixed oxygen lattice. The potentials were validated using geometry optimization at 30 GPa using structural metricsincluding Bernal–Fowler ice rules—of the proton-disordered ice VII, with MACE-MP-0b2 and TIP4P/2005f as references. Refitting each run’s existing data at an increased regularization strength (10−3), although increased fitting errors, prevented cell collapse to low densities observed at the default regularization. On one 3072-atom cell, every potential reaches 0.3–1.1% below the DFT density after 15 ps of NPT dynamics at 30 GPa. We show that active learning with targetted validation close to intended application yields stable potentials independent of random initialization. We envision this approach to maximize utility of existing datasets and lead to stable, data-efficient learned potentials.

## Provider details
- **Doi:** 10.26434/chemrxiv.15012988/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
