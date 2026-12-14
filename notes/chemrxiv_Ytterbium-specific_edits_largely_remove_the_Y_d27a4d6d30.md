---
title: Ytterbium-specific edits largely remove the Yb(III) bond-length excess that
  foundation potentials inherit from pseudopotential conventions
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15013887/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15013887/v1
captured_by: auto-scanner
date: '2026-12-14'
captured_at: '2026-12-14T21:56:21+00:00'
last_requested: '2026-12-14T21:56:21+00:00'
issue: scan:mlip-development-chemrxiv
status: to-read
authors:
- Beichen Li
published: '2026-12-14'
abstract: 'Machine-learned interatomic potentials inherit the conventions of the DFT
  calculations they learn from, including conventions that their users do not see.
  For ytterbium, the databases behind foundation potentials differ: MPtrj uses the
  divalent Yb_2 pseudopotential, which leaves two electrons for bonding, and OMat24
  the trivalent Yb_3, which leaves three. In five model pairs, models trained on MPtrj
  labels (one with sAlex added) make Yb(III) bonds about 0.08 Å longer than their
  OMat24-trained partners in 11 Yb(III) lanthanide series, whereas Yb_3-trained models
  make most Yb(II) bonds too short; DFT relaxations with divalent and trivalent Yb
  cores reproduce this difference in six of seven compounds. Each convention is closer
  to experiment for one valence class. Training only ytterbium-specific weights on
  Yb_3 labels largely removes the Yb(III) excess in three models (128-weight Yb embedding
  row of MACE-MP-0: 96 % on average) and leaves Yb-free predictions unchanged; fine-tuning
  fits Yb forces better but alters those predictions. The edits also move Yb(II) compounds:
  the row edit keeps eight of 16 within 0.02 Å; edits of more weights or other models
  that remove most of the excess keep at most three. Datasets and the potentials trained
  on them should state their per-element pseudopotential conventions.'
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15013887/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# Ytterbium-specific edits largely remove the Yb(III) bond-length excess that foundation potentials inherit from pseudopotential conventions

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15013887/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Beichen Li
- **Published:** 2026-12-14

## Summary
Machine-learned interatomic potentials inherit the conventions of the DFT calculations they learn from, including conventions that their users do not see. For ytterbium, the databases behind foundation potentials differ: MPtrj uses the divalent Yb_2 pseudopotential, which leaves two electrons for bonding, and OMat24 the trivalent Yb_3, which leaves three. In five model pairs, models trained on MPtrj labels (one with sAlex added) make Yb(III) bonds about 0.08 Å longer than their OMat24-trained partners in 11 Yb(III) lanthanide series, whereas Yb_3-trained models make most Yb(II) bonds too short; DFT relaxations with divalent and trivalent Yb cores reproduce this difference in six of seven compounds. Each convention is closer to experiment for one valence class. Training only ytterbium-specific weights on Yb_3 labels largely removes the Yb(III) excess in three models (128-weight Yb embedding row of MACE-MP-0: 96 % on average) and leaves Yb-free predictions unchanged; fine-tuning fits Yb forces better but alters those predictions. The edits also move Yb(II) compounds: the row edit keeps eight of 16 within 0.02 Å; edits of more weights or other models that remove most of the excess keep at most three. Datasets and the potentials trained on them should state their per-element pseudopotential conventions.

## Provider details
- **Doi:** 10.26434/chemrxiv.15013887/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
