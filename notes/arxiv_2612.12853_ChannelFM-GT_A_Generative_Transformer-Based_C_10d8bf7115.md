---
title: 'ChannelFM-GT: A Generative Transformer-Based Channel Foundation Model for
  Full-Dimensional Channel Prediction from Digital Twin Environments'
type: arxiv
source: https://arxiv.org/abs/2612.12853
canonical_url: https://arxiv.org/abs/2612.12853
captured_by: auto-scanner
date: '2026-12-09'
captured_at: '2026-12-09T18:39:52+00:00'
last_requested: '2026-12-09T18:39:52+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Zhen Zhang
- Jianhua Zhang
- Silu Xing
- Yuxiang Zhang
- Li Yu
- Yichen Cai
- Nan Cheng
- Guangjin Pan
- Yaru Fu
published: '2026-12-08'
abstract: Open and intelligent 6G radio access networks (RANs) require channel intelligence
  that is independent of vendor-specific implementations and reusable across heterogeneous
  network functions. However, existing channel predictions lack a unified learning
  foundation for capturing the mapping from physical environments to wireless channels,
  making them difficult to transfer and reuse in open and disaggregated RAN architectures.
  In this paper, we propose ChannelFM-GT, a digital twin (DT)-enabled channel foundation
  model with generative Transformers that establishes an end-to-end environment-to-channel
  learning capability. Coordinate radiation maps and material-aware point clouds are
  constructed to encode transmitter (Tx)/receiver (Rx) locations, scene geometry,
  and electromagnetic material properties. Based on this unified DT representation,
  a generative Transformer predicts structured multipath characteristics at the Tx
  and Rx sides using power, delay, and mask matrices, accommodating the variable number
  and unordered nature of multipath components. A statistically calibrated Hungarian
  matching scheme aligns the two predicted path sets and reconstructs the wideband
  channel. For Open RAN integration, ChannelFM-GT separates model management and training/update
  orchestration from near-real-time inference, in which a proposed service exposes
  reusable, environment-aware, structured channel knowledge to downstream applications.
  Simulation results show that ChannelFM-GT achieves accurate multipath prediction,
  reliable channel reconstruction, and robust generalization to previously unseen
  scenes.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.12853'
  categories:
  - eess.SP
---

# ChannelFM-GT: A Generative Transformer-Based Channel Foundation Model for Full-Dimensional Channel Prediction from Digital Twin Environments

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.12853
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Zhen Zhang, Jianhua Zhang, Silu Xing, Yuxiang Zhang, Li Yu, Yichen Cai, Nan Cheng, Guangjin Pan, Yaru Fu
- **Published:** 2026-12-08

## Summary
Open and intelligent 6G radio access networks (RANs) require channel intelligence that is independent of vendor-specific implementations and reusable across heterogeneous network functions. However, existing channel predictions lack a unified learning foundation for capturing the mapping from physical environments to wireless channels, making them difficult to transfer and reuse in open and disaggregated RAN architectures. In this paper, we propose ChannelFM-GT, a digital twin (DT)-enabled channel foundation model with generative Transformers that establishes an end-to-end environment-to-channel learning capability. Coordinate radiation maps and material-aware point clouds are constructed to encode transmitter (Tx)/receiver (Rx) locations, scene geometry, and electromagnetic material properties. Based on this unified DT representation, a generative Transformer predicts structured multipath characteristics at the Tx and Rx sides using power, delay, and mask matrices, accommodating the variable number and unordered nature of multipath components. A statistically calibrated Hungarian matching scheme aligns the two predicted path sets and reconstructs the wideband channel. For Open RAN integration, ChannelFM-GT separates model management and training/update orchestration from near-real-time inference, in which a proposed service exposes reusable, environment-aware, structured channel knowledge to downstream applications. Simulation results show that ChannelFM-GT achieves accurate multipath prediction, reliable channel reconstruction, and robust generalization to previously unseen scenes.

## Provider details
- **Arxiv Id:** 2612.12853
- **Categories:** ["eess.SP"]
