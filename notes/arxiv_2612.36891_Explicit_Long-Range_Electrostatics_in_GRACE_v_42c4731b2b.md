---
title: Explicit Long-Range Electrostatics in GRACE via Learned Born Effective Charges
type: arxiv
source: https://arxiv.org/abs/2612.36891
canonical_url: https://arxiv.org/abs/2612.36891
captured_by: auto-scanner
date: '2026-12-23'
captured_at: '2026-12-23T11:57:59+00:00'
last_requested: '2026-12-23T11:57:59+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Angela Rittsteuer
- Anton Bochkarev
- Tobias Hilpert
- Bernhard Schmiedmayer
- Ralf Drautz
- Georg Kresse
published: '2026-12-22'
abstract: Accurately capturing long-range electrostatic interactions remains a persistent
  challenge for machine-learned interatomic potentials (MLIPs). We address this by
  augmenting the Graph Atomic Cluster Expansion (GRACE) architecture with an explicit
  long-range electrostatic contribution motivated by the connection between Born effective
  charges, dielectric screening, and the dipolar response of polar materials. The
  model represents the polarization through learned atom-centered contributions, from
  which Born effective charges are obtained by automatic differentiation and used
  as explicit training targets. The same learned quantities enter a reciprocal-space
  Ewald expression for the long-range energy. We evaluate the approach for solid and
  liquid NaCl, ZrO$_2$, H$_2$O, and the halide perovskite MAPbI$_3$. The explicit
  long-range model shows improved transferability to supercells substantially larger
  than those used for training, while short-range models exhibit a stronger degradation
  in accuracy. Including ab initio Born effective charges in the training data yields
  substantially more accurate Born effective charges than training the same long-range
  model on energies and forces alone. Finally, phonon calculations show that the increased
  effective range of a 2-layer GRACE model is insufficient to reproduce the nonanalytic
  longitudinal-optical and transverse-optical (LO-TO) splitting characteristic of
  polar materials near the Brillouin-zone center, whereas the explicit long-range
  model recovers this behavior. Phonons in polar materials, therefore, form an excellent
  test for long-range force fields.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.36891'
  categories:
  - physics.chem-ph
  - cond-mat.mtrl-sci
---

# Explicit Long-Range Electrostatics in GRACE via Learned Born Effective Charges

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.36891
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Angela Rittsteuer, Anton Bochkarev, Tobias Hilpert, Bernhard Schmiedmayer, Ralf Drautz, Georg Kresse
- **Published:** 2026-12-22

## Summary
Accurately capturing long-range electrostatic interactions remains a persistent challenge for machine-learned interatomic potentials (MLIPs). We address this by augmenting the Graph Atomic Cluster Expansion (GRACE) architecture with an explicit long-range electrostatic contribution motivated by the connection between Born effective charges, dielectric screening, and the dipolar response of polar materials. The model represents the polarization through learned atom-centered contributions, from which Born effective charges are obtained by automatic differentiation and used as explicit training targets. The same learned quantities enter a reciprocal-space Ewald expression for the long-range energy. We evaluate the approach for solid and liquid NaCl, ZrO$_2$, H$_2$O, and the halide perovskite MAPbI$_3$. The explicit long-range model shows improved transferability to supercells substantially larger than those used for training, while short-range models exhibit a stronger degradation in accuracy. Including ab initio Born effective charges in the training data yields substantially more accurate Born effective charges than training the same long-range model on energies and forces alone. Finally, phonon calculations show that the increased effective range of a 2-layer GRACE model is insufficient to reproduce the nonanalytic longitudinal-optical and transverse-optical (LO-TO) splitting characteristic of polar materials near the Brillouin-zone center, whereas the explicit long-range model recovers this behavior. Phonons in polar materials, therefore, form an excellent test for long-range force fields.

## Provider details
- **Arxiv Id:** 2612.36891
- **Categories:** ["physics.chem-ph", "cond-mat.mtrl-sci"]
