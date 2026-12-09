---
title: 'PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly
  Detection'
type: arxiv
source: https://arxiv.org/abs/2612.11664
canonical_url: https://arxiv.org/abs/2612.11664
captured_by: auto-scanner
date: '2026-12-09'
captured_at: '2026-12-09T02:15:09+00:00'
last_requested: '2026-12-09T02:15:09+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Jayanth Shreekumar
- Sabine Brunswicker
published: '2026-12-07'
abstract: Sparse, noisy, and unlabeled data make anomaly detection in complex physics
  systems a challenge. Furthermore, black-box time-series models struggle to distinguish
  true anomalies from expected discontinuities arising from changes in system dynamics
  as they do not explicitly capture the causal relationships among system variables
  that govern the underlying nonlinear physical mechanisms. To address this gap, we
  introduce PIC-VAE, a physics-informed causal generative model for real-time anomaly
  detection that combines a variational autoencoder with a state-space structural
  causal model (SCM) that encodes the functional relationship of the system's physics.
  Physical priors constrain latent-state dependencies, while learned nonlinear mechanisms
  capture unknown causal interactions and temporal evolution. A structure-aware gated
  propagation mechanism enables context-only reconstruction for anomaly scoring and
  missing-measurement recovery. \model also supports counterfactual ``what-if'' analyses
  for human-in-the-loop diagnosis. We evaluate PIC-VAE on real-world heavy-lift drone
  telemetry and the DAMADICS industrial actuator benchmark. On the drone data, we
  obtain lower nominal prediction errors than a fine-tuned Moirai transformer baseline.
  Ablations show that gated state propagation helps sustain anomaly detection under
  persistent corruption. On DAMADICS, we adapt the graph and retrain \model to detect
  annotated real-world actuator faults. These results demonstrate that the PIC-VAE
  framework's potential to integrate physical causal knowledge with deep generative
  learning for robust anomaly detection across complex cyber-physical systems.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.11664'
  categories:
  - cs.LG
---

# PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly Detection

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.11664
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Jayanth Shreekumar, Sabine Brunswicker
- **Published:** 2026-12-07

## Summary
Sparse, noisy, and unlabeled data make anomaly detection in complex physics systems a challenge. Furthermore, black-box time-series models struggle to distinguish true anomalies from expected discontinuities arising from changes in system dynamics as they do not explicitly capture the causal relationships among system variables that govern the underlying nonlinear physical mechanisms. To address this gap, we introduce PIC-VAE, a physics-informed causal generative model for real-time anomaly detection that combines a variational autoencoder with a state-space structural causal model (SCM) that encodes the functional relationship of the system's physics. Physical priors constrain latent-state dependencies, while learned nonlinear mechanisms capture unknown causal interactions and temporal evolution. A structure-aware gated propagation mechanism enables context-only reconstruction for anomaly scoring and missing-measurement recovery. \model also supports counterfactual ``what-if'' analyses for human-in-the-loop diagnosis. We evaluate PIC-VAE on real-world heavy-lift drone telemetry and the DAMADICS industrial actuator benchmark. On the drone data, we obtain lower nominal prediction errors than a fine-tuned Moirai transformer baseline. Ablations show that gated state propagation helps sustain anomaly detection under persistent corruption. On DAMADICS, we adapt the graph and retrain \model to detect annotated real-world actuator faults. These results demonstrate that the PIC-VAE framework's potential to integrate physical causal knowledge with deep generative learning for robust anomaly detection across complex cyber-physical systems.

## Provider details
- **Arxiv Id:** 2612.11664
- **Categories:** ["cs.LG"]
