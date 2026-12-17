---
title: Chemistry and System Size Determine the Deployment of Fine-Tuned NEP89 and
  MatterSim Potentials
type: arxiv
source: https://arxiv.org/abs/2612.26398
canonical_url: https://arxiv.org/abs/2612.26398
captured_by: auto-scanner
date: '2026-12-17'
captured_at: '2026-12-17T11:25:14+00:00'
last_requested: '2026-12-17T11:25:14+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Jiayu Tang
- Rong Sun
- Jibao Lu
published: '2026-12-16'
abstract: Fine-tuned universal interatomic potentials are routinely validated by fixed-configuration
  errors, yet how native fine-tuning affects relaxed structures, starting-point consistency,
  localized chemical errors, and computational cost is rarely assessed jointly. We
  benchmark base NEP89 and MatterSim on 9,989 OQMD crystals and compare base and fine-tuned
  models across five target systems. Each base model reaches equivalent endpoints
  from unrelaxed and DFT-relaxed starts (~95%), sharing 200 non-equivalent structures
  (~10x above random chance). Fine-tuning lowers static errors by 7.1-98.6%, yet increases
  post-relaxation RMSD and volume error for both in lithium-battery materials (mainly
  transition-metal Li-O) and halide perovskites (notably F-containing) while reducing
  both in Nb-Ta-Ti-Hf alloys. MatterSim yields lower static errors (OQMD force MAE
  0.042 vs. 0.094 eV/A; all 14 fine-tuned comparisons) and runs faster up to 8,192
  atoms, whereas NEP89 is faster beyond 8,192 atoms and scales to 54,000 atoms in
  ~2 GiB (past MatterSim's 21,296-atom limit), guiding deployment by chemistry, task,
  and size.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.26398'
  categories:
  - cond-mat.mtrl-sci
---

# Chemistry and System Size Determine the Deployment of Fine-Tuned NEP89 and MatterSim Potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.26398
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jiayu Tang, Rong Sun, Jibao Lu
- **Published:** 2026-12-16

## Summary
Fine-tuned universal interatomic potentials are routinely validated by fixed-configuration errors, yet how native fine-tuning affects relaxed structures, starting-point consistency, localized chemical errors, and computational cost is rarely assessed jointly. We benchmark base NEP89 and MatterSim on 9,989 OQMD crystals and compare base and fine-tuned models across five target systems. Each base model reaches equivalent endpoints from unrelaxed and DFT-relaxed starts (~95%), sharing 200 non-equivalent structures (~10x above random chance). Fine-tuning lowers static errors by 7.1-98.6%, yet increases post-relaxation RMSD and volume error for both in lithium-battery materials (mainly transition-metal Li-O) and halide perovskites (notably F-containing) while reducing both in Nb-Ta-Ti-Hf alloys. MatterSim yields lower static errors (OQMD force MAE 0.042 vs. 0.094 eV/A; all 14 fine-tuned comparisons) and runs faster up to 8,192 atoms, whereas NEP89 is faster beyond 8,192 atoms and scales to 54,000 atoms in ~2 GiB (past MatterSim's 21,296-atom limit), guiding deployment by chemistry, task, and size.

## Provider details
- **Arxiv Id:** 2612.26398
- **Categories:** ["cond-mat.mtrl-sci"]
