---
title: 'Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure
  for Embodied Agents'
type: arxiv
source: https://arxiv.org/abs/2612.35350
canonical_url: https://arxiv.org/abs/2612.35350
captured_by: auto-scanner
date: '2026-12-22'
captured_at: '2026-12-22T12:22:54+00:00'
last_requested: '2026-12-22T12:22:54+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Congsheng Xu
- Mingzhe Ye
- Xiaoqian Wu
- Zhihong Liu
- Xiangcheng Liu
- Chengrui Wu
- Jianbo Zhou
- Yaping Li
- Yiqing Wang
- Haotian He
- Yi Yang
- Yiyang Chen
- Shuai Chen
- Ziheng Xi
- Jiacheng Li
- Wei Xiao
- Yiming Chen
- Jiachun Jin
- Zetong Zhou
- Yifan Han
- Zhe Shuai
- Yitian Liu
- Zhaohui Yang
- Xinyan Le
- Yanming Shao
- Junting Chen
- Zhongxi Chen
- Zhixuan Liang
- Qixuan Zhang
- Jiawei Wang
- Yihong Dong
- Haonan Wang
- Qi Zhang
- Zhisheng Zheng
- Wenchao Yue
- Yao Mu
- Zhijie Deng
- Xiaokang Yang
published: '2026-12-21'
abstract: Advances in foundation models show that embodied agents can move beyond
  tabletop manipulation to reason and act as a scene-level intelligence. Realizing
  this potential requires infrastructure that supports large-scale interaction with
  diverse environments and consistent evaluation across them. We present MoMaInf,
  a platform for building and running standardized simulation sandboxes for embodied
  agents. MoMaInf generates interactive scenes, transfers demonstrated skills across
  layouts, and automatically builds benchmarks from the interactions each scene supports.
  To increase throughput, sandboxes run independent physics simulations in parallel
  while sharing rendering resources. Shared specifications define what agents can
  observe, how they can act, and which physical events mark progress and success.
  We use these same events to annotate demonstrations, assign rewards, and evaluate
  policies. Two nested feedback loops connect policy learning with environment design.
  The inner loop supports agent-level self- improvement by alternating between autonomous
  interaction and reinforcement learning updates under fixed task definitions. For
  system-level self-improvement, we propose an outer loop that holds the policy fixed
  and uses a shared rubric to identify capability gaps during rollouts on different
  tasks and scenes. The system would generate scenes and tasks that target these gaps,
  then refine the agent and the system in the next round. With these effort, we building
  MoaMaInf aims to find possible route for embodied self-evolution and recursive self-improvement.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.35350'
  categories:
  - cs.RO
---

# Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure for Embodied Agents

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.35350
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Congsheng Xu, Mingzhe Ye, Xiaoqian Wu, Zhihong Liu, Xiangcheng Liu, Chengrui Wu, Jianbo Zhou, Yaping Li, Yiqing Wang, Haotian He, Yi Yang, Yiyang Chen, Shuai Chen, Ziheng Xi, Jiacheng Li, Wei Xiao, Yiming Chen, Jiachun Jin, Zetong Zhou, Yifan Han, Zhe Shuai, Yitian Liu, Zhaohui Yang, Xinyan Le, Yanming Shao, Junting Chen, Zhongxi Chen, Zhixuan Liang, Qixuan Zhang, Jiawei Wang, Yihong Dong, Haonan Wang, Qi Zhang, Zhisheng Zheng, Wenchao Yue, Yao Mu, Zhijie Deng, Xiaokang Yang
- **Published:** 2026-12-21

## Summary
Advances in foundation models show that embodied agents can move beyond tabletop manipulation to reason and act as a scene-level intelligence. Realizing this potential requires infrastructure that supports large-scale interaction with diverse environments and consistent evaluation across them. We present MoMaInf, a platform for building and running standardized simulation sandboxes for embodied agents. MoMaInf generates interactive scenes, transfers demonstrated skills across layouts, and automatically builds benchmarks from the interactions each scene supports. To increase throughput, sandboxes run independent physics simulations in parallel while sharing rendering resources. Shared specifications define what agents can observe, how they can act, and which physical events mark progress and success. We use these same events to annotate demonstrations, assign rewards, and evaluate policies. Two nested feedback loops connect policy learning with environment design. The inner loop supports agent-level self- improvement by alternating between autonomous interaction and reinforcement learning updates under fixed task definitions. For system-level self-improvement, we propose an outer loop that holds the policy fixed and uses a shared rubric to identify capability gaps during rollouts on different tasks and scenes. The system would generate scenes and tasks that target these gaps, then refine the agent and the system in the next round. With these effort, we building MoaMaInf aims to find possible route for embodied self-evolution and recursive self-improvement.

## Provider details
- **Arxiv Id:** 2612.35350
- **Categories:** ["cs.RO"]
