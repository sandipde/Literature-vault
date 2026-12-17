---
title: 'phono3py-gpu: GPU-accelerated phonon thermal transport for materials screening
  and complex crystals'
type: arxiv
source: https://arxiv.org/abs/2612.25708
canonical_url: https://arxiv.org/abs/2612.25708
captured_by: auto-scanner
date: '2026-12-17'
captured_at: '2026-12-17T11:25:14+00:00'
last_requested: '2026-12-17T11:25:14+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Denan Li
- Shi Liu
published: '2026-12-16'
abstract: Predictive modeling of lattice thermal conductivity is important for advancing
  energy-conversion technologies, electronics cooling, and thermal insulation. As
  machine-learning interatomic potentials have drastically accelerated the evaluation
  of interatomic force constants, the primary computational bottleneck has shifted
  to solving the phonon transport equations. Here, we present $\texttt{phono3py-gpu}$,
  a drop-in GPU plugin for $\texttt{phono3py}$ that accelerates Boltzmann and Wigner
  thermal transport. Its adaptive execution engine combines wave-vector-triplet batching
  to maximize utilization on small unit cells, phonon-branch blocking to bound device
  memory on large cells, and dynamic multi-GPU $\mathbf{q}$-point scheduling. Benchmarks
  across over 100 materials demonstrate order-of-magnitude speedups over multi-core
  CPUs while preserving high numerical fidelity. To demonstrate its capability on
  complex crystals, we accelerate Wigner transport calculations for oligoacene molecular
  crystals up to 72 atoms by more than 12$\times$ over a 64-core CPU. For 160-atom
  chemically disordered Pb(Zr$_{1-x}$Ti$_x$)O$_3$ supercells, explicit configuration-
  and temperature-resolved calculations complete in under 35~min per structure. WTE
  calculations on 320-atom supercells, which would otherwise be prohibitive on CPUs,
  become cost-effective on a single GPU. Our configuration-averaged thermal conductivities
  reproduce experimental compositional trends and reveal a crossover from crystalline,
  population-dominated transport in PbTiO$_3$ to coherence-dominated, nearly temperature-independent
  heat conduction across $x \le 0.75$, governed by the propagation-tunneling-invariant
  mechanism. By integrating memory-efficient GPU acceleration into the standard $\texttt{phono3py}$
  workflow, this plugin makes both large-scale thermal-conductivity screening and
  transport calculations for complex crystals routine.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.25708'
  categories:
  - cond-mat.mtrl-sci
---

# phono3py-gpu: GPU-accelerated phonon thermal transport for materials screening and complex crystals

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.25708
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Denan Li, Shi Liu
- **Published:** 2026-12-16

## Summary
Predictive modeling of lattice thermal conductivity is important for advancing energy-conversion technologies, electronics cooling, and thermal insulation. As machine-learning interatomic potentials have drastically accelerated the evaluation of interatomic force constants, the primary computational bottleneck has shifted to solving the phonon transport equations. Here, we present $\texttt{phono3py-gpu}$, a drop-in GPU plugin for $\texttt{phono3py}$ that accelerates Boltzmann and Wigner thermal transport. Its adaptive execution engine combines wave-vector-triplet batching to maximize utilization on small unit cells, phonon-branch blocking to bound device memory on large cells, and dynamic multi-GPU $\mathbf{q}$-point scheduling. Benchmarks across over 100 materials demonstrate order-of-magnitude speedups over multi-core CPUs while preserving high numerical fidelity. To demonstrate its capability on complex crystals, we accelerate Wigner transport calculations for oligoacene molecular crystals up to 72 atoms by more than 12$\times$ over a 64-core CPU. For 160-atom chemically disordered Pb(Zr$_{1-x}$Ti$_x$)O$_3$ supercells, explicit configuration- and temperature-resolved calculations complete in under 35~min per structure. WTE calculations on 320-atom supercells, which would otherwise be prohibitive on CPUs, become cost-effective on a single GPU. Our configuration-averaged thermal conductivities reproduce experimental compositional trends and reveal a crossover from crystalline, population-dominated transport in PbTiO$_3$ to coherence-dominated, nearly temperature-independent heat conduction across $x \le 0.75$, governed by the propagation-tunneling-invariant mechanism. By integrating memory-efficient GPU acceleration into the standard $\texttt{phono3py}$ workflow, this plugin makes both large-scale thermal-conductivity screening and transport calculations for complex crystals routine.

## Provider details
- **Arxiv Id:** 2612.25708
- **Categories:** ["cond-mat.mtrl-sci"]
