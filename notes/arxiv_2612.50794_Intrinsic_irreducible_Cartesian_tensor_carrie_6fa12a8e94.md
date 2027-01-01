---
title: Intrinsic irreducible Cartesian tensor carriers for efficient equivariant machine-learning
  interatomic potentials
type: arxiv
source: https://arxiv.org/abs/2612.50794
canonical_url: https://arxiv.org/abs/2612.50794
captured_by: auto-scanner
date: '2027-01-01'
captured_at: '2027-01-01T22:31:06+00:00'
last_requested: '2027-01-01T22:31:06+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Ruixiang Lin
- Bojun Xiao
- Guang-Jie Xia
published: '2026-12-31'
abstract: Equivariant machine-learning interatomic potentials (MLIPs) are usually
  more accurate and transferable but slower than invariant MLIPs. One key reason for
  their lower efficiency is that redundant entries in full Cartesian arrays of size
  $3^\ell$ increase runtime and GPU memory use, while spherical models retain costly
  Clebsch--Gordan tensor products. Here, we introduce intrinsic irreducible Cartesian
  tensor carriers (ICTC), which store rank-$\ell$ irreducible Cartesian tensors in
  $2\ell+1$ components instead of $3^\ell$, retaining all symmetry-allowed couplings,
  including pseudotensor couplings. The construction also extends to planar $O(2)$
  and spin-coupled $SU(2)\times C_2$ carriers. An exact basis change converts MACE
  models to ICTC, preserving energies and forces. For efficient training and inference,
  we develop High Performance Extreme (HPX), which combines joint mixed adjoints with
  differentiable radial tables for training from scratch and fine-tuning. HPX can
  export fine-tuned models as native MACE checkpoints. On one $40$ GB A100 GPU, HPX
  achieves median speedups of $5.17\times$ for inference and $2.80\times$ for training
  over cuEquivariance-accelerated MACE, with over 90% lower median peak memory. In
  matched fine-tuning steps, HPX processes around $2\times$ as many configurations
  per second. On four $40$ GB A100 GPUs, HPX simulates lithium transport in $1.16$-million-atom
  Li$_7$P$_3$S$_{11}$ for $100$ ps and completes timesteps for $275$ million atoms
  using host-assisted paging.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.50794'
  categories:
  - cond-mat.mtrl-sci
---

# Intrinsic irreducible Cartesian tensor carriers for efficient equivariant machine-learning interatomic potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.50794
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Ruixiang Lin, Bojun Xiao, Guang-Jie Xia
- **Published:** 2026-12-31

## Summary
Equivariant machine-learning interatomic potentials (MLIPs) are usually more accurate and transferable but slower than invariant MLIPs. One key reason for their lower efficiency is that redundant entries in full Cartesian arrays of size $3^\ell$ increase runtime and GPU memory use, while spherical models retain costly Clebsch--Gordan tensor products. Here, we introduce intrinsic irreducible Cartesian tensor carriers (ICTC), which store rank-$\ell$ irreducible Cartesian tensors in $2\ell+1$ components instead of $3^\ell$, retaining all symmetry-allowed couplings, including pseudotensor couplings. The construction also extends to planar $O(2)$ and spin-coupled $SU(2)\times C_2$ carriers. An exact basis change converts MACE models to ICTC, preserving energies and forces. For efficient training and inference, we develop High Performance Extreme (HPX), which combines joint mixed adjoints with differentiable radial tables for training from scratch and fine-tuning. HPX can export fine-tuned models as native MACE checkpoints. On one $40$ GB A100 GPU, HPX achieves median speedups of $5.17\times$ for inference and $2.80\times$ for training over cuEquivariance-accelerated MACE, with over 90% lower median peak memory. In matched fine-tuning steps, HPX processes around $2\times$ as many configurations per second. On four $40$ GB A100 GPUs, HPX simulates lithium transport in $1.16$-million-atom Li$_7$P$_3$S$_{11}$ for $100$ ps and completes timesteps for $275$ million atoms using host-assisted paging.

## Provider details
- **Arxiv Id:** 2612.50794
- **Categories:** ["cond-mat.mtrl-sci"]
