---
layout: skm
title: "Which Communication Routes Help a GNN?"
description: "Can we tell whether strengthening a connection will help a GNN with a particular task?"
importance: 3
category: Conference papers
---

![Original overview figure from the paper](/assets/img/papers/edge-sensitivity-original.webp){: .project-figure }

We computed how sensitive the loss is to a small change in an edge weight. The calculation uses the representations exchanged across the edge and the gradients we obtain by backpropagating the loss.

This gives each edge a signed score. For instance, two nodes with quite different representations may still benefit from exchanging information if doing so reduces the loss.

We used graphons to study when these scores remain stable as the graph changes. In experiments on the METR-LA traffic dataset, we also used scores from smaller networks to adjust connections in a model with 207 sensors.

Accepted at the **International Conference on Learning Representations (ICLR 2027)** ([OpenReview](https://openreview.net/forum?id=Tea9ZCePz6)).
