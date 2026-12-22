---
title: Machine-Learned Interatomic Forces as Inference-Time Physical Guidance for
  All-Atom Diffusion Peptide Design
type: paper
source: https://doi.org/10.1021/acs.jctc.6c01990
canonical_url: https://doi.org/10.1021/acs.jctc.6c01990
captured_by: auto-scanner
date: '2026-12-22'
captured_at: '2026-12-22T21:48:00+00:00'
last_requested: '2026-12-22T21:48:00+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Biao Zeng
- Youyi Song
- Jinfeng Liu
published: '2026-12-22'
abstract: Abstract Diffusion-based biomolecular generative models can efficiently
  explore peptide-receptor sequence-structure space, but the learned generative distribution
  does not explicitly represent the underlying atomistic potential-energy landscape.
  As a result, generated complexes may contain locally unfavorable atomic arrangements
  even when they remain plausible under the learned structural prior. Here, we develop
  an inference-time physical guidance framework that couples machine-learned interatomic
  potential (MLIP)-derived forces to the all-atom reverse diffusion trajectory of
  RFDiffusion3 for receptor-conditioned peptide design. Rather than applying energy
  minimization after generation, atomistic physical information is introduced before
  the joint sequence-structure trajectory termination. MLIP-derived forces therefore
  provide atomic coordinate corrections that are propagated through subsequent denoising
  steps, allowing physical information to influence not only atomic geometry but also
  subsequent residue selection. The framework requires neither retraining nor modification
  of the pretrained diffusion model and uses late-stage force guidance, adaptive step-size
  control, and geometry-preserving projection to retain the underlying generative
  prior. Across 12 receptor systems for peptide design, MLIP guidance reduced peptide-receptor
  steric clashes by 23.2% and intrapeptide clashes by 38.2%, while promoting more
  hydrogen-bond-compatible interface geometries. Guided structures shifted toward
  more favorable energetic regions in both the guiding MACE potential and an independent
  MM/GBSA evaluation, with 83.8% of retained structures exhibiting more favorable
  MM/GBSA energetic estimates. These improvements were achieved with a median peptide
  backbone deviation of only 0.053 Å. Importantly, 93.3% of generated peptide sequences
  were preserved, whereas 6.7% underwent residue substitutions, demonstrating that
  physical feedback can propagate beyond coordinate correction to influence subsequent
  residue selection. Across all 12 receptor systems, sequence-changing samples exhibited
  more favorable MM/GBSA scores than sequence-preserving samples, suggesting that
  guidance-associated sequence adaptation can accompany improved energetic compatibility.
  This capability distinguishes inference-time physical guidance from conventional
  postgeneration relaxation, which is restricted to coordinate optimization at fixed
  chemical identity. The framework provides a strategy for coupling pretrained biomolecular
  generators with differentiable atomistic energy models during sampling.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.1021/acs.jctc.6c01990
  journal: 'Journal of Chemical Theory

    and Computation'
  publisher: American Chemical Society (ACS)
  type: journal-article
  subjects: []
---

# Machine-Learned Interatomic Forces as Inference-Time Physical Guidance for All-Atom Diffusion Peptide Design

- **Type:** paper
- **Source:** https://doi.org/10.1021/acs.jctc.6c01990
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Biao Zeng, Youyi Song, Jinfeng Liu
- **Published:** 2026-12-22

## Summary
Abstract Diffusion-based biomolecular generative models can efficiently explore peptide-receptor sequence-structure space, but the learned generative distribution does not explicitly represent the underlying atomistic potential-energy landscape. As a result, generated complexes may contain locally unfavorable atomic arrangements even when they remain plausible under the learned structural prior. Here, we develop an inference-time physical guidance framework that couples machine-learned interatomic potential (MLIP)-derived forces to the all-atom reverse diffusion trajectory of RFDiffusion3 for receptor-conditioned peptide design. Rather than applying energy minimization after generation, atomistic physical information is introduced before the joint sequence-structure trajectory termination. MLIP-derived forces therefore provide atomic coordinate corrections that are propagated through subsequent denoising steps, allowing physical information to influence not only atomic geometry but also subsequent residue selection. The framework requires neither retraining nor modification of the pretrained diffusion model and uses late-stage force guidance, adaptive step-size control, and geometry-preserving projection to retain the underlying generative prior. Across 12 receptor systems for peptide design, MLIP guidance reduced peptide-receptor steric clashes by 23.2% and intrapeptide clashes by 38.2%, while promoting more hydrogen-bond-compatible interface geometries. Guided structures shifted toward more favorable energetic regions in both the guiding MACE potential and an independent MM/GBSA evaluation, with 83.8% of retained structures exhibiting more favorable MM/GBSA energetic estimates. These improvements were achieved with a median peptide backbone deviation of only 0.053 Å. Importantly, 93.3% of generated peptide sequences were preserved, whereas 6.7% underwent residue substitutions, demonstrating that physical feedback can propagate beyond coordinate correction to influence subsequent residue selection. Across all 12 receptor systems, sequence-changing samples exhibited more favorable MM/GBSA scores than sequence-preserving samples, suggesting that guidance-associated sequence adaptation can accompany improved energetic compatibility. This capability distinguishes inference-time physical guidance from conventional postgeneration relaxation, which is restricted to coordinate optimization at fixed chemical identity. The framework provides a strategy for coupling pretrained biomolecular generators with differentiable atomistic energy models during sampling.

## Provider details
- **Doi:** 10.1021/acs.jctc.6c01990
- **Journal:** Journal of Chemical Theory
and Computation
- **Publisher:** American Chemical Society (ACS)
- **Type:** journal-article
