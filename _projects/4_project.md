---
layout: skm
title: "MoCDiff: Efficient Motif-Constrained Discrete Diffusion"
description: "How can we generate valid molecules more efficiently with discrete diffusion?"
importance: 4
category: Workshop papers
---

![Schematic illustration of the paper](/assets/img/papers/mocdiff.svg){: .project-figure }

When we represent a molecule as a sequence, atoms in the same ring can end up far apart. We developed a way to order the atoms that keeps parts of a molecule, such as rings, close together in the sequence.

We also changed when the sampler checks chemical constraints. Early in the diffusion process the sample is still very noisy, so we can skip some of these checks.

On QM9, the fraction of valid molecules increased from 85.3% to 90.5% with the new ordering. The revised sampler generated candidates 1.62 times as fast as the baseline.

Accepted at the **ICML 2026 Workshop on Generative and Agentic AI for Biology**.
