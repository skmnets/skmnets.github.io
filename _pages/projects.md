---
layout: skm
title: Research
permalink: /projects/
description: "Graph limits and learning on networks."
nav: true
nav_order: 1
---

My interest in machine learning stems largely from my background in mathematics and my interest in network science. I am particularly interested in understanding how the connectivity of a network influences the dynamics of a learning system defined on it.

One question I have been thinking about is whether we can understand large networked learning systems by studying their limiting objects. As these systems grow in size, which properties of the underlying network do we need to preserve to meaningfully characterise their behaviour?

Graphons provide a useful framework for approaching some of these questions. Much of my work so far has explored this perspective in the context of pruned neural networks, discrete graph diffusion and graph neural networks.

## Graph limits and pruned neural networks

![Graph limits and pruned neural networks (schematic)](/assets/img/papers/pruned-kernels.svg){: .research-figure }

A fully connected neural network can be viewed as a sequence of complete bipartite graphs connecting consecutive layers. Pruning introduces structure into these graphs by retaining a subset of the connections.

A natural question is how this structure affects the behaviour of the network as its width increases. The usual graphon representation of a pruning mask converges to zero as its edge density vanishes, even when the number of inputs per neuron continues to grow.

In our work, we studied how normalising the connectivity patterns allows us to retain information about the routing of signals across layers. We used this representation to characterise the limiting Neural Network Gaussian Process (NNGP) and Neural Tangent Kernel (NTK) across different density regimes.

[LoG 2026 · Paper](https://openreview.net/forum?id=d1N55tbyIt) · [Project details](/projects/1_project/)

## Discrete graph diffusion

![Discrete graph diffusion (schematic)](/assets/img/papers/graph-diffusion.svg){: .research-figure }

Consider two graphs of different sizes sampled from the same stochastic block model. If we subject both graphs to the same diffusion process, would we expect them to lose information about their community structure at the same time?

In our work on discrete graph diffusion, we used graphons to study how the underlying connection probabilities evolve during the forward diffusion process.

While the evolution of these probabilities can be characterised at the population level, the ability to recover community structure from a finite graph also depends on its size. This distinction allowed us to study how long information about the original communities remains detectable during diffusion.

[LoG 2026 · Paper](https://openreview.net/forum?id=JfFK82bxG1) · [Project details](/projects/2_project/)

## Interpretability of graph neural networks

![Interpretability of graph neural networks (schematic)](/assets/img/papers/edge-sensitivity.svg){: .research-figure }

An edge in a graph allows two nodes to exchange information. However, whether this exchange is useful depends on what we are trying to learn.

I am interested in understanding how the usefulness of a communication route depends on the underlying graph structure, node features and learning objective.

In our recent work, we developed a graphon-based framework to characterise the sensitivity of a task objective to changes in individual edge weights. This allows us to determine whether locally strengthening or weakening a communication route would improve the objective. We also investigated the stability of these sensitivities and their consistency across different graph resolutions.

[ICLR 2027 · Paper](https://openreview.net/forum?id=Tea9ZCePz6) · [Project details](/projects/3_project/)

## Collaborative research

I have also collaborated on problems in molecular generation and computational biology, particularly motif-constrained discrete diffusion for molecular generation and the identification of combinatorial regulatory interactions in gene regulatory networks.

- [MoCDiff](/projects/4_project/) — ICML 2026 GenBio Workshop.
- [Combinatorial Gene Regulation](/projects/5_project/) — ICLR 2026 Gen² and MLGenX Workshops.

## Other interests

Recently, I have also been interested in how one can establish theoretical guarantees for the transferability of learning across networks of different sizes in GNNs and VNNs.
