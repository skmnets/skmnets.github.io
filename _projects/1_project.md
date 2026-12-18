---
layout: skm
title: Normalized Routing Limits for Pruned Neural Networks
description: "How does pruning affect the neural kernels of a wide network?"
importance: 1
category: Conference papers
---

![Original overview figure from the paper](/assets/img/papers/pruned-kernels-original.webp){: .project-figure }

A pruning mask tells us which neurons in one layer receive inputs from which neurons in the previous layer. We treated the mask as a bipartite graph and studied what happens as the width increases.

For each group of neurons, we tracked the fraction of inputs coming from each group in the previous layer. We used these fractions to derive the limiting neural network Gaussian process (NNGP) covariance and neural tangent kernel (NTK) at initialisation.

Under the assumptions in the paper, networks with very different densities can have the same limiting kernels when these fractions and the relative group sizes agree.

Accepted at the **Learning on Graphs Conference (LoG 2026)** ([OpenReview](https://openreview.net/forum?id=d1N55tbyIt); Proceedings of Machine Learning Research / PMLR). Preliminary research presented as a contributed oral talk at the **NetSci 2026** NSIA Satellite.
