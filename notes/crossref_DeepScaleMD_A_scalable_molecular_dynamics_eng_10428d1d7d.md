---
title: 'DeepScaleMD: A scalable molecular dynamics engine with machine-learned interatomic
  potentials'
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15014096/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15014096/v1
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T15:45:02+00:00'
last_requested: '2026-12-16T15:45:02+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Sangjae Seo
published: '2026-12-16'
abstract: 'Large-scale molecular dynamics (MD) simulations require efficient parallel
  force evaluation, but their scalability is often limited by inter-GPU communication
  and synchronization. Machine-learning interatomic potentials (MLIPs) introduce additional
  challenges arising from model-specific software dependencies, redundant computations
  across domain boundaries, and increasing memory requirements. To address these challenges,
  we developed DeepScaleMD, a parallel MD engine that integrates classical force fields
  and MLIPs within a common simulation framework. DeepScaleMD separates simulation
  control and distributed particle management from force evaluation, enabling hardware-optimized
  CPU and CUDA kernels for classical interactions and GPU-resident LibTorch or PyTorch
  inference for MLIPs. For message-passing MLIPs, two distributed evaluation strategies
  are implemented: extended ghost regions with graph pruning and layer-wise exchange
  of intermediate features and gradients. Numerical validation and performance benchmarks
  were conducted against NAMD, LAMMPS, and GROMACS using up to 128 NVIDIA GH200 GPUs.
  DeepScaleMD exhibited consistent energy conservation, with average potential energies
  in NPT simulations agreeing within 0.15% of those obtained using the reference programs.
  For classical MD, DeepScaleMD achieved 24.9 ns/day for a 9.96-million-atom ApoA1
  system on 128 GPUs. For MLIP-based MD, DeepScaleMD achieved 2.3 times the computational
  throughput of LAMMPS ML-IAP for a 24,000-atom MACE system on a single GPU and 3.3
  times the throughput for a 1.536-million-atom system on 128 GPUs. Although computational
  performance depends on system size, potential architecture, and GPU count, these
  results demonstrate the capability of DeepScaleMD to perform large-scale atomistic
  simulations with both classical and machine-learned interatomic potentials within
  a unified parallel simulation framework.'
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15014096/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# DeepScaleMD: A scalable molecular dynamics engine with machine-learned interatomic potentials

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15014096/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Sangjae Seo
- **Published:** 2026-12-16

## Summary
Large-scale molecular dynamics (MD) simulations require efficient parallel force evaluation, but their scalability is often limited by inter-GPU communication and synchronization. Machine-learning interatomic potentials (MLIPs) introduce additional challenges arising from model-specific software dependencies, redundant computations across domain boundaries, and increasing memory requirements. To address these challenges, we developed DeepScaleMD, a parallel MD engine that integrates classical force fields and MLIPs within a common simulation framework. DeepScaleMD separates simulation control and distributed particle management from force evaluation, enabling hardware-optimized CPU and CUDA kernels for classical interactions and GPU-resident LibTorch or PyTorch inference for MLIPs. For message-passing MLIPs, two distributed evaluation strategies are implemented: extended ghost regions with graph pruning and layer-wise exchange of intermediate features and gradients. Numerical validation and performance benchmarks were conducted against NAMD, LAMMPS, and GROMACS using up to 128 NVIDIA GH200 GPUs. DeepScaleMD exhibited consistent energy conservation, with average potential energies in NPT simulations agreeing within 0.15% of those obtained using the reference programs. For classical MD, DeepScaleMD achieved 24.9 ns/day for a 9.96-million-atom ApoA1 system on 128 GPUs. For MLIP-based MD, DeepScaleMD achieved 2.3 times the computational throughput of LAMMPS ML-IAP for a 24,000-atom MACE system on a single GPU and 3.3 times the throughput for a 1.536-million-atom system on 128 GPUs. Although computational performance depends on system size, potential architecture, and GPU count, these results demonstrate the capability of DeepScaleMD to perform large-scale atomistic simulations with both classical and machine-learned interatomic potentials within a unified parallel simulation framework.

## Provider details
- **Doi:** 10.26434/chemrxiv.15014096/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
