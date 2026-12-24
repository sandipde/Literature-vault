---
title: Discovering Hidden Nanoscale Features with Agent-Reviewed Active Learning Across
  Heterogeneous Parameter Spaces in Autonomous Microscopy
type: arxiv
source: https://arxiv.org/abs/2612.38313
canonical_url: https://arxiv.org/abs/2612.38313
captured_by: auto-scanner
date: '2026-12-24'
captured_at: '2026-12-24T12:04:48+00:00'
last_requested: '2026-12-24T12:04:48+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Jiawei Gong
- Mallory Pierce
- Luke Schneider
- Rama Vasudevan
- Yongtao Liu
published: '2026-12-23'
abstract: 'Active learning in autonomous experiments usually relies on a fixed parameter
  space and model, limiting discovery when important factors lie outside that space.
  In particular, it is often difficult to incorporate different parameters into a
  single space or to fuse heterogeneous parameter spaces. To address this limitation,
  we develop a multimodal learning framework that incorporates multiple heterogeneous
  parameter spaces into one active-learning loop, in which an LLM reviewer, with optional
  human input, identifies which parameter space is most informative and changes the
  model in use accordingly. In an autonomous conductive atomic force microscopy experiment,
  we integrate structure-based deep kernel learning with coordinate-based Gaussian
  process regression in the presence of a controlled hidden feature that alters the
  spectroscopic response without appearing in the structural image. The two models
  have complementary strengths: structure-based learning captures variations that
  correlate with surface structure, whereas coordinate-based learning is better at
  identifying the spatially localized hidden feature, which is unrelated to surface
  structure. Our results indicate that LLM-reviewed active learning combines these
  strengths in real time, sampling the hidden feature as well as the structure-relevant
  regions. The LLM reviewer switches between models as evidence accumulates, shifting
  toward the model that can discover more, and it records a hypothesis with every
  decision, so its reasoning can be inspected after the experiment, which is important
  for mechanistic understanding in self-driving laboratories. By hosting multiple
  models over different parameter spaces, with an LLM reviewer and human experts steering
  the strategy, this framework offers a general route to autonomous experiments that
  are not limited by the parameter space and model chosen at the outset.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.38313'
  categories:
  - cs.LG
  - cond-mat.mtrl-sci
---

# Discovering Hidden Nanoscale Features with Agent-Reviewed Active Learning Across Heterogeneous Parameter Spaces in Autonomous Microscopy

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.38313
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jiawei Gong, Mallory Pierce, Luke Schneider, Rama Vasudevan, Yongtao Liu
- **Published:** 2026-12-23

## Summary
Active learning in autonomous experiments usually relies on a fixed parameter space and model, limiting discovery when important factors lie outside that space. In particular, it is often difficult to incorporate different parameters into a single space or to fuse heterogeneous parameter spaces. To address this limitation, we develop a multimodal learning framework that incorporates multiple heterogeneous parameter spaces into one active-learning loop, in which an LLM reviewer, with optional human input, identifies which parameter space is most informative and changes the model in use accordingly. In an autonomous conductive atomic force microscopy experiment, we integrate structure-based deep kernel learning with coordinate-based Gaussian process regression in the presence of a controlled hidden feature that alters the spectroscopic response without appearing in the structural image. The two models have complementary strengths: structure-based learning captures variations that correlate with surface structure, whereas coordinate-based learning is better at identifying the spatially localized hidden feature, which is unrelated to surface structure. Our results indicate that LLM-reviewed active learning combines these strengths in real time, sampling the hidden feature as well as the structure-relevant regions. The LLM reviewer switches between models as evidence accumulates, shifting toward the model that can discover more, and it records a hypothesis with every decision, so its reasoning can be inspected after the experiment, which is important for mechanistic understanding in self-driving laboratories. By hosting multiple models over different parameter spaces, with an LLM reviewer and human experts steering the strategy, this framework offers a general route to autonomous experiments that are not limited by the parameter space and model chosen at the outset.

## Provider details
- **Arxiv Id:** 2612.38313
- **Categories:** ["cs.LG", "cond-mat.mtrl-sci"]
