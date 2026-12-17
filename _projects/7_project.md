---
published: false
layout: page
title: Task-Conditioned Structural Probing on Graphs
description: Estimator-aware probing geometries, exact variance identities, and representation trade-offs. Working manuscript (Nov 2026).
importance: 6
category: Ongoing Explorations
related_publications: false
---

### Connection to Research Vision

This project anchors **Primary Research Program II** (_Representation, Expressivity, and Structural Information_), studying how random-signal geometry can be tailored to specific structural computations rather than treating probing width or graph-distance heuristics uniformly—alongside broader exploratory work on group-theoretic ($SU(2)$ / rotary) and higher-order positional encodings.

### Research Question

Random probing gives message-passing GNNs access to structural self-interactions (such as simple cycles vs. backtracking walks), but at fixed probe width $q < n$, finite-sample variance is governed by interference between node signals. Can estimator-specific interference weights organize compact, unbiased probing geometries with substantially lower variance, and when does better structural sketching translate to learned neural encoders?

### Approach

For signed unit-row sketches $Z = \mathrm{diag}(z)B$ with Gram matrix $G_B = BB^\top$, exact expansion of quadratic graph-operator readouts yields conditional unbiasedness ($\mathbb{E}[\hat{s}_i^a \mid B] = s_i^a$) and pairwise interference weights $W_{jk}^a$ governing nodewise variance $\mathcal{V}_a(B) = \sum_{j<k} W_{jk}^a (b_j^\top b_k)^2$. Three builders optimize the same normalized objective $J_P(B)$: discrete weighted coloring, continuous spherical repulsion, and amortized learned candidate geometry.

### Main Results & Scope Discipline

- **Exact Estimators & Corrected Simple Cycles**: Derives exact corrected node-level simple-cycle readouts through length six ($\hat{c}_3, \dots, \hat{c}_6$) verified against DFS enumeration on $5{,}000$ benchmark graphs, as well as diffusion Gram-matrix readouts and multi-task budget normalization.
- **Strong Structural Estimation & Cycle Counting Gains**: On the official Huang $I^2$-GNN cycle benchmark at width $16$, weighted coloring cuts average normalized MAE from $0.5109$ to $0.0418$ against corrected IID probes (and from $0.1606$ to $0.0630$ against distance coloring on compressed graphs $n > 16$). In a 100-epoch DIAL probe-replacement pilot at width $16$, weighted geometry reduces average prediction error by $35.4\%$.
- **Candid Downstream Boundaries**: While weighted geometry reduces random-walk return-probability MSE by $85.5\text{--}99.5\%$ in real-graph GCN/GIN pilots (Cora, Roman-empire, IMDB-BINARY, PROTEINS, USAir97), it does not consistently outperform standard encodings downstream, and dense $W$ construction can exceed exact computation cost. We therefore frame the contribution carefully as **task-conditioned structural sketching**, alongside ongoing theoretical inquiries into group-theoretic ($SU(2)$) and higher-order positional encodings.

### Publication / Status

Working manuscript (November 2026) — exploratory / in-progress research distinct from accepted conference publications.
