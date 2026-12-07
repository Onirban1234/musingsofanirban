---
permalink: /research/interfacial-area/
title: "Physics-Informed Machine Learning for Multiscale Turbulent Flows"
layout: single
author_profile: true
---

**Anirban Bhattacharjee, Luis H. Hatashita, and Suhas S. Jain**

### Overview

We investigate how incorporating physical knowledge into machine
learning models improves their predictive accuracy and generalization
in multiscale physical systems, using turbulent multiphase flows
as a testbed.

### Methodology

We develop a three-dimensional residual encoder-decoder network
to predict subgrid interfacial area density and introduce a
physics-informed loss function derived from fractal interface theory.

<figure>
  <img src="{{ '/assets/images/Architecture.png' | relative_url }}"
       alt="Residual encoder-decoder architecture"
       style="width: 100%;">
  <figcaption>
    Three-dimensional residual encoder–decoder architecture
    for subgrid interfacial area prediction.
  </figcaption>
</figure>

### Key Findings

- Improved out-of-distribution generalization in data-scarce regimes.
- Reduced prediction error variance and nonphysical predictions.
- Demonstrated that the effectiveness of physical constraints
  depends on the underlying flow physics.

  ### Publication

**A. Bhattacharjee**, L. H. Hatashita, and S. S. Jain.

"Learning subgrid interfacial area in two-phase flows
with regime-dependent inductive biases."

Submitted to *Physical Review Fluids* (2026).

[Preprint](https://arxiv.org/abs/2604.23946){: .btn .btn--primary}