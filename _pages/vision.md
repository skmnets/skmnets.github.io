---
layout: page
title: Vision
permalink: /vision/
description: "How does the structure of a network affect what we can learn from it?"
nav: true
nav_order: 1
---

<link rel="stylesheet" href="/assets/css/scholar.css">

I came to machine learning from mathematics. One question I kept coming back to was what happens to a learning system as the network gets larger. Which properties of the network do we need to keep track of to understand its behaviour?

I use graph limits to study this question. A graphon gives us a way to describe the connectivity of a large graph without keeping track of every vertex and edge. What we need to know about that connectivity depends on the problem.

### What happens when we prune a neural network?

Suppose we double the width of a layer but keep the number of connections per neuron the same. The fraction of connections we retain goes down, even though each neuron still receives as many inputs as before.

In our work on pruned neural networks, we studied a related setting where the number of inputs per neuron grows more slowly than the width. The edge density goes to zero, and so does the usual graphon representation of the pruning mask. We looked at the proportion of inputs each neuron receives from different groups of neurons. This let us characterise the limiting neural network Gaussian process and neural tangent kernel across different levels of sparsity.

[Normalized Routing Limits for Pruned Neural Networks · LoG 2026](https://openreview.net/forum?id=d1N55tbyIt)

### How long can we still see communities in a noisy graph?

Take two graphs of different sizes with the same underlying community structure. If we add noise to both for the same number of diffusion steps, can we still recover the communities equally well?

We used graphons to track how the difference between within-community and across-community connection probabilities changes during discrete graph diffusion. Whether we can still detect that difference in a finite graph also depends on its size. This is why diffusion time alone tells us only part of the story.

[Community Information Horizons in Discrete Graph Diffusion · LoG 2026](https://openreview.net/forum?id=JfFK82bxG1)

### Which connections help a GNN with a given task?

An edge tells us that two nodes can exchange information. How do we know whether that exchange helps the GNN make a better prediction?

We studied how the loss changes when we slightly increase the weight of an edge. The sign of that change tells us whether strengthening the connection helps or hurts locally. What I find interesting is that the answer can change with the node features and the task, even if we keep the graph fixed. We also studied how these sensitivities compare across graphs of different sizes sampled from the same graphon.

[Which Communication Routes Help a GNN? · ICLR 2027](https://openreview.net/forum?id=Tea9ZCePz6)

### Other interests

Recently, I’ve been interested in finding theoretical guarantees for how well GNNs and VNNs trained on one network transfer to networks of different sizes.
