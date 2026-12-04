---
title: 'From Disorder to Crystal: Goal-Conditioned Reinforcement Learning for Inverse
  Design of Binary Colloidal Structures'
type: arxiv
source: https://arxiv.org/abs/2612.00425
canonical_url: https://arxiv.org/abs/2612.00425
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Harry Papargyriou
- Ryan Soucek
- Beth Hsiao-Yen Wei
- Jeetain Mittal
- Ali Mesbah
published: '2026-11-30'
abstract: 'Colloidal self-assembly offers a scalable route to materials whose properties
  emerge from their structure. Yet, designing pair potentials that reliably assemble
  a target crystal remains challenging. The mapping from interaction parameters to
  assembled structure is highly nonlinear, and the outcome depends on both thermodynamic
  stability and kinetic accessibility. Here, we introduce a goal-conditioned reinforcement
  learning (GCRL) framework in which an agent designs modified Lennard-Jones pair
  potentials, inspired by DNA-functionalized particle interactions. The agent receives
  a sparse, binary reward based only on whether the target structure assembles. It
  uses hindsight experience replay to also learn from runs that yield a non-target
  crystal, by relabeling them as successful examples of the crystal they did produce.
  We validate the framework on seven binary colloidal crystals spanning two and three
  dimensions: square single stripe, binary triangular kagome, square, open honeycomb,
  simple cubic, cubic diamond, and body-centered cubic. GCRL converges in all independent
  training runs for every target structure, and the designed potentials realize the
  structures in larger validation simulations for number densities from 1/4 to 4 times
  the training density. Without a physics-based initial guess, GCRL converges for
  cubic diamond and square single stripe, whereas relative-entropy minimization reaches
  neither target and the neuroevolution of augmenting topologies method converges
  for neither. For most targets, the designed like-particle range matches the like-neighbor
  distance of the lattice, as in earlier relative-entropy designs. By discovering
  simple, experimentally motivated pair potentials for diverse binary crystals, GCRL
  brings inverse design a step closer to the laboratory synthesis of colloidal superlattices.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.00425'
  categories:
  - cond-mat.soft
  - cond-mat.mtrl-sci
  - cs.LG
---

# From Disorder to Crystal: Goal-Conditioned Reinforcement Learning for Inverse Design of Binary Colloidal Structures

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.00425
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Harry Papargyriou, Ryan Soucek, Beth Hsiao-Yen Wei, Jeetain Mittal, Ali Mesbah
- **Published:** 2026-11-30

## Summary
Colloidal self-assembly offers a scalable route to materials whose properties emerge from their structure. Yet, designing pair potentials that reliably assemble a target crystal remains challenging. The mapping from interaction parameters to assembled structure is highly nonlinear, and the outcome depends on both thermodynamic stability and kinetic accessibility. Here, we introduce a goal-conditioned reinforcement learning (GCRL) framework in which an agent designs modified Lennard-Jones pair potentials, inspired by DNA-functionalized particle interactions. The agent receives a sparse, binary reward based only on whether the target structure assembles. It uses hindsight experience replay to also learn from runs that yield a non-target crystal, by relabeling them as successful examples of the crystal they did produce. We validate the framework on seven binary colloidal crystals spanning two and three dimensions: square single stripe, binary triangular kagome, square, open honeycomb, simple cubic, cubic diamond, and body-centered cubic. GCRL converges in all independent training runs for every target structure, and the designed potentials realize the structures in larger validation simulations for number densities from 1/4 to 4 times the training density. Without a physics-based initial guess, GCRL converges for cubic diamond and square single stripe, whereas relative-entropy minimization reaches neither target and the neuroevolution of augmenting topologies method converges for neither. For most targets, the designed like-particle range matches the like-neighbor distance of the lattice, as in earlier relative-entropy designs. By discovering simple, experimentally motivated pair potentials for diverse binary crystals, GCRL brings inverse design a step closer to the laboratory synthesis of colloidal superlattices.

## Provider details
- **Arxiv Id:** 2612.00425
- **Categories:** ["cond-mat.soft", "cond-mat.mtrl-sci", "cs.LG"]
