---
title: 'FieldForge: A Pretraining and Post-Training Framework for Flow-Based Crystal
  Generation'
type: arxiv
source: https://arxiv.org/abs/2612.26436
canonical_url: https://arxiv.org/abs/2612.26436
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T20:55:19+00:00'
last_requested: '2026-12-18T20:55:19+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Jiahao Pi
- Yijun Li
- Shiqian Tan
- Caiyuan Ye
- Canhui Li
- Hanyu Gao
- Quansheng Wu
- Chenlin Chai
published: '2026-12-16'
abstract: Generating thermodynamically competitive crystals while retaining novelty
  remains a central challenge in materials discovery. To address this challenge, we
  present FieldForge, a flow-based training framework that unifies pretraining (PT),
  supervised fine-tuning (SFT), and reinforcement learning (RL) within a single crystal
  generator. Pretraining combines a Transformer supporting variable atom counts with
  flow matching, while respecting crystal geometry throughout the generative process.
  SFT then adapts the pretrained generative distribution through controlled data selection,
  preparing the generator for RL without introducing additional training structures.
  RL uses a GRPO-inspired critic-free policy update to refine the same velocity field
  using stability, novelty, and diversity rewards, with stability estimates provided
  by an interatomic potential. On the MP-20 track of LeMat-GenBench, the pretrained
  FieldForge model achieves state-of-the-art stable-unique-novel (SUN) and metastable-unique-novel
  (MSUN) rates, combining thermodynamic quality with uniqueness and novelty. SFT followed
  by RL further improves generation performance on both MP-20 and Alex-MP-20, demonstrating
  the effectiveness of the complete training framework. Generated crystals match 55
  ICSD-linked Materials Project entries absent from MP-20. Property calculations identify
  three candidates with promising mechanical, dielectric, or electronic transport
  properties.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.26436'
  categories:
  - cond-mat.mtrl-sci
  - cs.AI
  - cs.LG
---

# FieldForge: A Pretraining and Post-Training Framework for Flow-Based Crystal Generation

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.26436
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jiahao Pi, Yijun Li, Shiqian Tan, Caiyuan Ye, Canhui Li, Hanyu Gao, Quansheng Wu, Chenlin Chai
- **Published:** 2026-12-16

## Summary
Generating thermodynamically competitive crystals while retaining novelty remains a central challenge in materials discovery. To address this challenge, we present FieldForge, a flow-based training framework that unifies pretraining (PT), supervised fine-tuning (SFT), and reinforcement learning (RL) within a single crystal generator. Pretraining combines a Transformer supporting variable atom counts with flow matching, while respecting crystal geometry throughout the generative process. SFT then adapts the pretrained generative distribution through controlled data selection, preparing the generator for RL without introducing additional training structures. RL uses a GRPO-inspired critic-free policy update to refine the same velocity field using stability, novelty, and diversity rewards, with stability estimates provided by an interatomic potential. On the MP-20 track of LeMat-GenBench, the pretrained FieldForge model achieves state-of-the-art stable-unique-novel (SUN) and metastable-unique-novel (MSUN) rates, combining thermodynamic quality with uniqueness and novelty. SFT followed by RL further improves generation performance on both MP-20 and Alex-MP-20, demonstrating the effectiveness of the complete training framework. Generated crystals match 55 ICSD-linked Materials Project entries absent from MP-20. Property calculations identify three candidates with promising mechanical, dielectric, or electronic transport properties.

## Provider details
- **Arxiv Id:** 2612.26436
- **Categories:** ["cond-mat.mtrl-sci", "cs.AI", "cs.LG"]
