---
title: 'Decoupling Solute Alignment from Internal Sampling: Relative Solvation Free
  Energies with Empirical and Machine-Learned Potentials'
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15013453/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15013453/v1
captured_by: auto-scanner
date: '2026-12-07'
captured_at: '2026-12-07T16:36:40+00:00'
last_requested: '2026-12-07T16:36:40+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Anna Katharina Picha
- Stefan Boresch
published: '2026-12-07'
abstract: In this work, we present a general approach for performing relative solvation
  free energy (RSFE) calculations using a dual-coordinate (DC) scheme with explicit
  solvent for both empirical force fields (FFs) and machine-learned interatomic potentials
  (MLIPs). In the DC paradigm, two solutes or ligands are present in the simulation
  system simultaneously and represented independently. While the first solute S1 is
  gradually decoupled from the solvent, the second solute S2 is coupled to the solvent.
  To keep the two solutes aligned throughout the simulations, we introduce a set of
  six restraints defined with respect to three artificial, non-interacting helper
  atoms. The choice of the helper atoms and the restraints ensures that the internal
  conformational sampling of the solutes and solvent remains unperturbed, allowing
  the restraint contribution to the partition function to decouple cleanly from the
  physical end states. Our approach is independent of the underlying potential used
  for sampling. We provide a general procedure for constructing suitable initial superimposed
  coordinates, setting up the required restraints that do not alter the sampling of
  the solutes or solvent, and performing simultaneous coupling and decoupling. We
  demonstrate the approach for both classical FFs (CHARMM) and MLIPs (MACE-OFF23).
  We validate the approach against previously reported calculations that used only
  a single positional restraint, confirming accuracy and consistency via thermodynamic
  cycle closure. Finally, we demonstrate the generality and scalability of the method
  by computing RSFEs for blocked amino acids as well as for three drug-like TYK2 inhibitors.
  In the TYK2 FF calculations, a confine-and-release strategy was needed to overcome
  the slow conformational sampling of intramolecular degrees of freedom.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15013453/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# Decoupling Solute Alignment from Internal Sampling: Relative Solvation Free Energies with Empirical and Machine-Learned Potentials

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15013453/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Anna Katharina Picha, Stefan Boresch
- **Published:** 2026-12-07

## Summary
In this work, we present a general approach for performing relative solvation free energy (RSFE) calculations using a dual-coordinate (DC) scheme with explicit solvent for both empirical force fields (FFs) and machine-learned interatomic potentials (MLIPs). In the DC paradigm, two solutes or ligands are present in the simulation system simultaneously and represented independently. While the first solute S1 is gradually decoupled from the solvent, the second solute S2 is coupled to the solvent. To keep the two solutes aligned throughout the simulations, we introduce a set of six restraints defined with respect to three artificial, non-interacting helper atoms. The choice of the helper atoms and the restraints ensures that the internal conformational sampling of the solutes and solvent remains unperturbed, allowing the restraint contribution to the partition function to decouple cleanly from the physical end states. Our approach is independent of the underlying potential used for sampling. We provide a general procedure for constructing suitable initial superimposed coordinates, setting up the required restraints that do not alter the sampling of the solutes or solvent, and performing simultaneous coupling and decoupling. We demonstrate the approach for both classical FFs (CHARMM) and MLIPs (MACE-OFF23). We validate the approach against previously reported calculations that used only a single positional restraint, confirming accuracy and consistency via thermodynamic cycle closure. Finally, we demonstrate the generality and scalability of the method by computing RSFEs for blocked amino acids as well as for three drug-like TYK2 inhibitors. In the TYK2 FF calculations, a confine-and-release strategy was needed to overcome the slow conformational sampling of intramolecular degrees of freedom.

## Provider details
- **Doi:** 10.26434/chemrxiv.15013453/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
