---
title: 'Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts'
type: arxiv
source: https://arxiv.org/abs/2612.48925
canonical_url: https://arxiv.org/abs/2612.48925
captured_by: auto-scanner
date: '2026-12-31'
captured_at: '2026-12-31T12:50:57+00:00'
last_requested: '2026-12-31T12:50:57+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- William Watson
- Nicole Cho
published: '2026-12-30'
abstract: 'Long-horizon LLM agents continually accumulate interaction history, but
  active context is finite: to continue operating, agents must decide what information
  to retain as context is compacted, before knowing what future tasks will need. We
  study this decision as bounded online semantic retention, in which each arriving
  memory must be rejected or admitted by evicting an incumbent under a fixed budget
  B. We introduce SAVOR, a Slate-Aware Valuation for Online Retention policy that
  jointly scores all B+1 potential removals. After a conversation trajectory ends,
  one-step hindsight judges each removal by how many future tasks the remaining memory
  can still support, yielding pairwise supervision while keeping inference causal.
  Across LoCoMo, PersonaMem-v2, and PerLTQA, the best fixed heuristic changes with
  the stream, and no fixed rule is reliable across all three. Trained jointly, SAVOR
  closes 37.8%, 39.3%, and 59.4% of the random-to-oracle gap on test trajectories,
  respectively, outperforming the best heuristic by 19.3, 1.6, and 23.2 points and
  the best Gemini rater by 14.1, 2.9, and 79.6 points. SAVOR gatekeeps when most arrivals
  are noise and curates when nearly every memory is evidence, while deciding in 8-12
  ms on CPU.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.48925'
  categories:
  - cs.CL
  - cs.AI
  - cs.IR
---

# Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.48925
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** William Watson, Nicole Cho
- **Published:** 2026-12-30

## Summary
Long-horizon LLM agents continually accumulate interaction history, but active context is finite: to continue operating, agents must decide what information to retain as context is compacted, before knowing what future tasks will need. We study this decision as bounded online semantic retention, in which each arriving memory must be rejected or admitted by evicting an incumbent under a fixed budget B. We introduce SAVOR, a Slate-Aware Valuation for Online Retention policy that jointly scores all B+1 potential removals. After a conversation trajectory ends, one-step hindsight judges each removal by how many future tasks the remaining memory can still support, yielding pairwise supervision while keeping inference causal. Across LoCoMo, PersonaMem-v2, and PerLTQA, the best fixed heuristic changes with the stream, and no fixed rule is reliable across all three. Trained jointly, SAVOR closes 37.8%, 39.3%, and 59.4% of the random-to-oracle gap on test trajectories, respectively, outperforming the best heuristic by 19.3, 1.6, and 23.2 points and the best Gemini rater by 14.1, 2.9, and 79.6 points. SAVOR gatekeeps when most arrivals are noise and curates when nearly every memory is evidence, while deciding in 8-12 ms on CPU.

## Provider details
- **Arxiv Id:** 2612.48925
- **Categories:** ["cs.CL", "cs.AI", "cs.IR"]
