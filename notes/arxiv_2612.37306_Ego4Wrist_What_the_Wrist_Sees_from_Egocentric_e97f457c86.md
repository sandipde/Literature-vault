---
title: 'Ego4Wrist: What the Wrist Sees from Egocentric Videos'
type: arxiv
source: https://arxiv.org/abs/2612.37306
canonical_url: https://arxiv.org/abs/2612.37306
captured_by: auto-scanner
date: '2026-12-23'
captured_at: '2026-12-23T11:57:59+00:00'
last_requested: '2026-12-23T11:57:59+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Tomoya Kaichi
- Daichi Yashima
- Ryosuke Watanabe
- Koki Seno
- Komei Sugiura
- Jeffrey Ichnowski
published: '2026-12-22'
abstract: Wrist-mounted observations provide detailed visual information about hand-object
  interactions and are widely used in robot manipulation policies. However, despite
  the growing availability of human egocentric videos for manipulation learning, most
  are captured from head-mounted cameras, leaving wrist-view videos comparatively
  scarce. To address this gap, we propose Ego4Wrist, a framework that leverages head-mounted
  egocentric recordings for human wrist-view video synthesis, enabling existing datasets
  to serve as an additional source of wrist-view training data for robot learning.
  Ego4Wrist adapts a pretrained video diffusion model by jointly conditioning generation
  on the input egocentric video, reconstructed scene geometry rendered from the target
  wrist viewpoint, and hand-object interaction cues. To handle the substantial viewpoint
  change, we introduce a geometry-aware 4D rotary position embedding that incorporates
  spatial correspondences between the egocentric and wrist views. Experiments demonstrate
  that Ego4Wrist generates high-fidelity wrist-view videos that preserve fine-grained
  hand-object interactions. Furthermore, we find that augmenting robot policy training
  with the generated videos improves action prediction accuracy and downstream task
  success, highlighting the potential of leveraging large-scale egocentric video datasets
  for wrist-view supervision.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.37306'
  categories:
  - cs.CV
  - cs.RO
---

# Ego4Wrist: What the Wrist Sees from Egocentric Videos

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.37306
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Tomoya Kaichi, Daichi Yashima, Ryosuke Watanabe, Koki Seno, Komei Sugiura, Jeffrey Ichnowski
- **Published:** 2026-12-22

## Summary
Wrist-mounted observations provide detailed visual information about hand-object interactions and are widely used in robot manipulation policies. However, despite the growing availability of human egocentric videos for manipulation learning, most are captured from head-mounted cameras, leaving wrist-view videos comparatively scarce. To address this gap, we propose Ego4Wrist, a framework that leverages head-mounted egocentric recordings for human wrist-view video synthesis, enabling existing datasets to serve as an additional source of wrist-view training data for robot learning. Ego4Wrist adapts a pretrained video diffusion model by jointly conditioning generation on the input egocentric video, reconstructed scene geometry rendered from the target wrist viewpoint, and hand-object interaction cues. To handle the substantial viewpoint change, we introduce a geometry-aware 4D rotary position embedding that incorporates spatial correspondences between the egocentric and wrist views. Experiments demonstrate that Ego4Wrist generates high-fidelity wrist-view videos that preserve fine-grained hand-object interactions. Furthermore, we find that augmenting robot policy training with the generated videos improves action prediction accuracy and downstream task success, highlighting the potential of leveraging large-scale egocentric video datasets for wrist-view supervision.

## Provider details
- **Arxiv Id:** 2612.37306
- **Categories:** ["cs.CV", "cs.RO"]
