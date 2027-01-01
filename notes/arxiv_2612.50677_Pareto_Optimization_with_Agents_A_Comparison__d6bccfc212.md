---
title: 'Pareto Optimization with Agents: A Comparison of Reward Representations in
  Two Materials Design Tasks'
type: arxiv
source: https://arxiv.org/abs/2612.50677
canonical_url: https://arxiv.org/abs/2612.50677
captured_by: auto-scanner
date: '2027-01-01'
captured_at: '2027-01-01T22:31:06+00:00'
last_requested: '2027-01-01T22:31:06+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Satanu Ghosh
- Collin Holgate
- Neal R. Brodnik
- Doug Downey
- Samantha Daly
- Tresa M. Pollock
- Samuel Carton
published: '2026-12-31'
abstract: 'Large language model (LLM)-based agentic workflows for autonomous scientific
  discovery hold enormous potential for accelerating science, but produce solutions
  that are difficult for scientists to verify or reason over. Multiobjective Pareto
  learning offers a potential solution: an agent that iteratively explores the Pareto
  frontier of a problem can reveal trends, trade-offs, and knowledge gaps in the solution
  space. However, it is unclear what kind of feedback an LLM agent needs to explore
  the Pareto frontier effectively. In this paper we explore the effect of different
  forms of feedback on the performance of a generator-evaluator workflow: a scalarized
  score, multiobjective score vectors, LLM-written textual feedback, or vectors combined
  with text. We test these on two structurally different problems under a budget of
  1,000 oracle calls: BCC/B2 superalloy design with 8 objectives, and multi-objective
  molecular design built on the PMO benchmark with 4-6 objectives. In every setting,
  multiobjective feedback outperforms scalarized feedback; multivariate score vectors
  are the most consistent choice, but which type is best depends on the LLM backbone
  and the task. LLM agents also achieve higher hypervolume than the evolutionary baselines
  NSGA-II, NSGA-III, and KGB-DMOEA in every alloy experiment and in 23 of 24 molecular
  design experiments.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.50677'
  categories:
  - cs.LG
  - cond-mat.mtrl-sci
  - cs.AI
  - cs.CL
---

# Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.50677
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Satanu Ghosh, Collin Holgate, Neal R. Brodnik, Doug Downey, Samantha Daly, Tresa M. Pollock, Samuel Carton
- **Published:** 2026-12-31

## Summary
Large language model (LLM)-based agentic workflows for autonomous scientific discovery hold enormous potential for accelerating science, but produce solutions that are difficult for scientists to verify or reason over. Multiobjective Pareto learning offers a potential solution: an agent that iteratively explores the Pareto frontier of a problem can reveal trends, trade-offs, and knowledge gaps in the solution space. However, it is unclear what kind of feedback an LLM agent needs to explore the Pareto frontier effectively. In this paper we explore the effect of different forms of feedback on the performance of a generator-evaluator workflow: a scalarized score, multiobjective score vectors, LLM-written textual feedback, or vectors combined with text. We test these on two structurally different problems under a budget of 1,000 oracle calls: BCC/B2 superalloy design with 8 objectives, and multi-objective molecular design built on the PMO benchmark with 4-6 objectives. In every setting, multiobjective feedback outperforms scalarized feedback; multivariate score vectors are the most consistent choice, but which type is best depends on the LLM backbone and the task. LLM agents also achieve higher hypervolume than the evolutionary baselines NSGA-II, NSGA-III, and KGB-DMOEA in every alloy experiment and in 23 of 24 molecular design experiments.

## Provider details
- **Arxiv Id:** 2612.50677
- **Categories:** ["cs.LG", "cond-mat.mtrl-sci", "cs.AI", "cs.CL"]
