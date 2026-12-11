---
title: 'ReForge: LLM-Guided Redesign of High-Strength Steels for Lower Raw-Material
  Cost'
type: arxiv
source: https://arxiv.org/abs/2612.15802
canonical_url: https://arxiv.org/abs/2612.15802
captured_by: auto-scanner
date: '2026-12-11'
captured_at: '2026-12-11T21:40:07+00:00'
last_requested: '2026-12-11T21:40:07+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Chijung Park
- Achuth Chandrasekhar
- Amir Barati Farimani
published: '2026-12-09'
abstract: Ultra-high-strength steels are essential for defense and aerospace applications,
  but their high material costs limit broader use. Redesigning existing alloys for
  lower cost while retaining mechanical performance typically requires iterative experimentation
  and costly simulations. Machine learning has increasingly been applied to property
  prediction, inverse design, and agentic workflows, but these capabilities are largely
  developed separately, with predictors and optimizers confined to predefined data
  and search spaces and their combined reliability under-examined. We therefore present
  ReForge, a framework that couples these capabilities to redesign an existing steel
  for lower raw-material cost while retaining its mechanical properties. ReForge uses
  a large language model to define composition and processing search regions, within
  which a multi-objective optimizer finds candidates evaluated by a learned property
  predictor. To account for predictive uncertainty, the framework optimizes CV+-based
  lower bounds and applies a support-distance gate, keeping designs conservative.
  The predictor, pretrained on patent data and fine-tuned on curated ultra-high-strength
  steel data, achieves a lower mean absolute error than baseline models under source-grouped
  cross-validation, and LLM-proposed search regions yield a higher feasible hypervolume
  than both local search and randomly placed regions of equal size. We cast one redesign
  for each of four selected high-strength steels, with three retaining 86-95% of their
  anchor's estimated tensile strength at 37-74% lower raw-material cost. Together,
  these results demonstrate that coupling language-model guidance with uncertainty-aware
  prediction and multi-objective search yields viable lower-cost redesigns of existing
  steels.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.15802'
  categories:
  - cs.LG
  - cond-mat.mtrl-sci
---

# ReForge: LLM-Guided Redesign of High-Strength Steels for Lower Raw-Material Cost

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.15802
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Chijung Park, Achuth Chandrasekhar, Amir Barati Farimani
- **Published:** 2026-12-09

## Summary
Ultra-high-strength steels are essential for defense and aerospace applications, but their high material costs limit broader use. Redesigning existing alloys for lower cost while retaining mechanical performance typically requires iterative experimentation and costly simulations. Machine learning has increasingly been applied to property prediction, inverse design, and agentic workflows, but these capabilities are largely developed separately, with predictors and optimizers confined to predefined data and search spaces and their combined reliability under-examined. We therefore present ReForge, a framework that couples these capabilities to redesign an existing steel for lower raw-material cost while retaining its mechanical properties. ReForge uses a large language model to define composition and processing search regions, within which a multi-objective optimizer finds candidates evaluated by a learned property predictor. To account for predictive uncertainty, the framework optimizes CV+-based lower bounds and applies a support-distance gate, keeping designs conservative. The predictor, pretrained on patent data and fine-tuned on curated ultra-high-strength steel data, achieves a lower mean absolute error than baseline models under source-grouped cross-validation, and LLM-proposed search regions yield a higher feasible hypervolume than both local search and randomly placed regions of equal size. We cast one redesign for each of four selected high-strength steels, with three retaining 86-95% of their anchor's estimated tensile strength at 37-74% lower raw-material cost. Together, these results demonstrate that coupling language-model guidance with uncertainty-aware prediction and multi-objective search yields viable lower-cost redesigns of existing steels.

## Provider details
- **Arxiv Id:** 2612.15802
- **Categories:** ["cs.LG", "cond-mat.mtrl-sci"]
