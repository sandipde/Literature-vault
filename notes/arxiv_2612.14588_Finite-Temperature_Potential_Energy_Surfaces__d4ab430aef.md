---
title: Finite-Temperature Potential Energy Surfaces for Universal Machine Learning
  Interatomic Potentials
type: arxiv
source: https://arxiv.org/abs/2612.14588
canonical_url: https://arxiv.org/abs/2612.14588
captured_by: auto-scanner
date: '2026-12-10'
captured_at: '2026-12-10T20:31:46+00:00'
last_requested: '2026-12-10T20:31:46+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Abhishek Ojha
- Hafijullah Rajaullah Khan
- Shubham Sharma
- Michael Wolloch
- Ferenc Karsai
- Martijn Marsman
- Georg Kresse
- Martin Schlipf
- Sudarshan Vijay
published: '2026-12-09'
abstract: Universal machine learning interatomic potentials (uMLIPs) are trained on
  large databases of density functional theory (DFT) calculations, which are dominated
  by relaxed structures. uMLIPs trained on such data underestimate the forces on atoms
  away from equilibrium, an effect known as potential softening. Finite-temperature
  configurations reduce this softening and are obtained either by rattling the atoms
  at random or by selecting snapshots from millions of molecular dynamics (MD) steps.
  In this work, we show that MD sampling can be replaced by a single configuration
  per material, which we generate with the one-shot frozen-phonon method. The atoms
  of each material are displaced along all phonon modes at once, at a temperature
  set from its own phonon spectrum. Using this method, we construct the FiTPES dataset
  and train a MACE model on it from scratch. To illustrate its use in materials discovery,
  we test the model on unrelaxed structures from the generative model MatterGen and
  compare it with the MatPES model, a model fine-tuned on MD-sampled configurations.
  We find that both models are of comparable accuracy for energies, forces and stresses,
  relax most structures to the DFT minimum and reproduce DFT vibrational frequencies.
  The FiTPES model reaches this accuracy after training from scratch on a single configuration
  per material, which enables the fast generation of training data for uMLIPs.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.14588'
  categories:
  - cond-mat.mtrl-sci
  - physics.comp-ph
---

# Finite-Temperature Potential Energy Surfaces for Universal Machine Learning Interatomic Potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.14588
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Abhishek Ojha, Hafijullah Rajaullah Khan, Shubham Sharma, Michael Wolloch, Ferenc Karsai, Martijn Marsman, Georg Kresse, Martin Schlipf, Sudarshan Vijay
- **Published:** 2026-12-09

## Summary
Universal machine learning interatomic potentials (uMLIPs) are trained on large databases of density functional theory (DFT) calculations, which are dominated by relaxed structures. uMLIPs trained on such data underestimate the forces on atoms away from equilibrium, an effect known as potential softening. Finite-temperature configurations reduce this softening and are obtained either by rattling the atoms at random or by selecting snapshots from millions of molecular dynamics (MD) steps. In this work, we show that MD sampling can be replaced by a single configuration per material, which we generate with the one-shot frozen-phonon method. The atoms of each material are displaced along all phonon modes at once, at a temperature set from its own phonon spectrum. Using this method, we construct the FiTPES dataset and train a MACE model on it from scratch. To illustrate its use in materials discovery, we test the model on unrelaxed structures from the generative model MatterGen and compare it with the MatPES model, a model fine-tuned on MD-sampled configurations. We find that both models are of comparable accuracy for energies, forces and stresses, relax most structures to the DFT minimum and reproduce DFT vibrational frequencies. The FiTPES model reaches this accuracy after training from scratch on a single configuration per material, which enables the fast generation of training data for uMLIPs.

## Provider details
- **Arxiv Id:** 2612.14588
- **Categories:** ["cond-mat.mtrl-sci", "physics.comp-ph"]
