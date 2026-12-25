---
title: When does a Cu-Zr glass start to remember its cooling rate? A temperature-resolved
  machine-learning test
type: arxiv
source: https://arxiv.org/abs/2612.40197
canonical_url: https://arxiv.org/abs/2612.40197
captured_by: auto-scanner
date: '2026-12-25'
captured_at: '2026-12-25T21:47:43+00:00'
last_requested: '2026-12-25T21:47:43+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Prashil S. Joshi
published: '2026-12-24'
abstract: Molecular-dynamics (MD) glasses retain structural signatures of their cooling
  histories, yet structure-based machine-learning models often treat atomic configurations
  primarily as representations of temperature. This study investigates when Cu-Zr
  local structures begin to encode cooling-rate information during cooling and identifies
  the structural motifs associated with this memory. Using a public dataset of Voronoi-motif
  populations from 21 MD trajectories spanning compositions from Cu20Zr80 to Cu80Zr20
  and cooling rates from 10^9 to 10^12 K/s, CPU-based classifiers distinguish adjacent
  cooling rates from individual snapshots within 50-K temperature windows using temperature-blocked
  cross-validation and permutation testing. Above 1000 K, cooling-rate information
  is not detectable (mean balanced accuracy = 0.48), whereas structural memory emerges
  sharply between approximately 680 and 860 K. For Cu contents below 36 at.%, memory
  onset occurs within 40 K of the coverage kink of the faster-cooled trajectory (approximately
  65 K under buffered cross-validation). In contrast, for Cu64Zr36, the onset occurs
  138-179 K above the coverage kink; a classifier-independent comparison confirms
  that coverage itself diverges between cooling rates approximately 166 K above this
  kink. Five-fold-rich motifs exhibit the earliest divergence across all compositions,
  while full icosahedra carry the strongest memory signal in Cu-rich glasses. Three-rate
  comparisons further reveal systematic cooling-rate ordering in Cu64Zr36 and Cu80Zr20
  but not in Zr-rich glasses. The onset trends remain robust to buffered cross-validation
  and false-discovery-rate correction, while run- and composition-level holdout substantially
  increases temperature-regression errors compared with snapshot-level splitting.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.40197'
  categories:
  - cond-mat.mtrl-sci
---

# When does a Cu-Zr glass start to remember its cooling rate? A temperature-resolved machine-learning test

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.40197
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Prashil S. Joshi
- **Published:** 2026-12-24

## Summary
Molecular-dynamics (MD) glasses retain structural signatures of their cooling histories, yet structure-based machine-learning models often treat atomic configurations primarily as representations of temperature. This study investigates when Cu-Zr local structures begin to encode cooling-rate information during cooling and identifies the structural motifs associated with this memory. Using a public dataset of Voronoi-motif populations from 21 MD trajectories spanning compositions from Cu20Zr80 to Cu80Zr20 and cooling rates from 10^9 to 10^12 K/s, CPU-based classifiers distinguish adjacent cooling rates from individual snapshots within 50-K temperature windows using temperature-blocked cross-validation and permutation testing. Above 1000 K, cooling-rate information is not detectable (mean balanced accuracy = 0.48), whereas structural memory emerges sharply between approximately 680 and 860 K. For Cu contents below 36 at.%, memory onset occurs within 40 K of the coverage kink of the faster-cooled trajectory (approximately 65 K under buffered cross-validation). In contrast, for Cu64Zr36, the onset occurs 138-179 K above the coverage kink; a classifier-independent comparison confirms that coverage itself diverges between cooling rates approximately 166 K above this kink. Five-fold-rich motifs exhibit the earliest divergence across all compositions, while full icosahedra carry the strongest memory signal in Cu-rich glasses. Three-rate comparisons further reveal systematic cooling-rate ordering in Cu64Zr36 and Cu80Zr20 but not in Zr-rich glasses. The onset trends remain robust to buffered cross-validation and false-discovery-rate correction, while run- and composition-level holdout substantially increases temperature-regression errors compared with snapshot-level splitting.

## Provider details
- **Arxiv Id:** 2612.40197
- **Categories:** ["cond-mat.mtrl-sci"]
