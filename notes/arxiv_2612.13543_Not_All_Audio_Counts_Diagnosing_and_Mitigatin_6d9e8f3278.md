---
title: 'Not All Audio Counts: Diagnosing and Mitigating the Speech-Nonspeech Gap in
  Large Audio-Language Models'
type: arxiv
source: https://arxiv.org/abs/2612.13543
canonical_url: https://arxiv.org/abs/2612.13543
captured_by: auto-scanner
date: '2026-12-09'
captured_at: '2026-12-09T18:39:52+00:00'
last_requested: '2026-12-09T18:39:52+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Ziqi Wang
- Boyan Han
- Yiwei Wang
- Junsong Yuan
- Yujun Cai
published: '2026-12-08'
abstract: 'This paper investigates the uneven utilization of speech and nonspeech
  (sound and music) audio in large audio-language models (LALMs). Existing studies
  primarily evaluate audio understanding through task accuracy or examine audio-text
  reliance at an aggregate level, leaving audio-type-specific utilization mechanisms
  largely unexplored. However, high accuracy on nonspeech tasks may reflect reliance
  on textual priors rather than audio evidence, potentially overstating audio utilization.
  In this work, we investigate the speech-nonspeech utilization gap by tracing audio
  information from encoding to final predictions through representation probing and
  causal information-flow analysis in LALMs. We find that nonspeech information remains
  decodable after audio encoding but encounters distinct bottlenecks during language-model
  processing: insufficient audio-to-text integration for music and ineffective answer
  readout for sound. Based on these findings, we propose bottleneck-targeted adaptation
  (BTA), which jointly adapts early and late language-model layers using LoRA and
  diagnosis-guided training objectives to address the corresponding bottlenecks. Experiments
  across three LALMs show that BTA improves average in-distribution nonspeech accuracy
  and audio contribution on MMAU-Pro and MMAR by 7.0 and 3.9 percentage points, while
  also achieving out-of-distribution accuracy gains on AIR-Bench and largely preserving
  speech performance with only 43-55% of the trainable parameters required by conventional
  LoRA. The code is available at: https://github.com/ziqiwang0908/Not-All-Audio-Counts.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.13543'
  categories:
  - cs.SD
  - cs.AI
  - cs.CL
---

# Not All Audio Counts: Diagnosing and Mitigating the Speech-Nonspeech Gap in Large Audio-Language Models

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.13543
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Ziqi Wang, Boyan Han, Yiwei Wang, Junsong Yuan, Yujun Cai
- **Published:** 2026-12-08

## Summary
This paper investigates the uneven utilization of speech and nonspeech (sound and music) audio in large audio-language models (LALMs). Existing studies primarily evaluate audio understanding through task accuracy or examine audio-text reliance at an aggregate level, leaving audio-type-specific utilization mechanisms largely unexplored. However, high accuracy on nonspeech tasks may reflect reliance on textual priors rather than audio evidence, potentially overstating audio utilization. In this work, we investigate the speech-nonspeech utilization gap by tracing audio information from encoding to final predictions through representation probing and causal information-flow analysis in LALMs. We find that nonspeech information remains decodable after audio encoding but encounters distinct bottlenecks during language-model processing: insufficient audio-to-text integration for music and ineffective answer readout for sound. Based on these findings, we propose bottleneck-targeted adaptation (BTA), which jointly adapts early and late language-model layers using LoRA and diagnosis-guided training objectives to address the corresponding bottlenecks. Experiments across three LALMs show that BTA improves average in-distribution nonspeech accuracy and audio contribution on MMAU-Pro and MMAR by 7.0 and 3.9 percentage points, while also achieving out-of-distribution accuracy gains on AIR-Bench and largely preserving speech performance with only 43-55% of the trainable parameters required by conventional LoRA. The code is available at: https://github.com/ziqiwang0908/Not-All-Audio-Counts.

## Provider details
- **Arxiv Id:** 2612.13543
- **Categories:** ["cs.SD", "cs.AI", "cs.CL"]
