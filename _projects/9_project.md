---
published: false
layout: page
title: "Size Transferability of Sparse Covariance Neural Networks: A Joint Marked Graphop Framework"
description: Covariance-aware stability, threshold-margin control, and marked graphop action convergence for sparse VNNs. Working preprint (Dec 2026).
importance: 5
category: Core Doctoral Research
related_publications: false
---

### Connection to Research Vision

Connecting **Primary Research Program I** (_Graph Limits & Graphops_) with **Primary Research Program II** (_Covariance-Informed Representations_), this work develops a distributional and reconstruction-risk transferability theory when the graph shift itself is a data-estimated, signed, thresholded covariance matrix.

### Research Question

Sparse covariance neural networks (S-VNNs) propagate signals over hard-thresholded empirical covariance matrices $\overline{C}_n = M_n \odot \widehat{C}_n$. Unlike fixed graph shifts, discarded off-mask covariances still couple with the input distribution. When do fixed-parameter S-VNNs preserve output laws and Gaussian reconstruction risks across feature dimensions under imperfect covariance estimation?

### Approach

The framework separates finite-sample estimation error from structural variation across dimensions. First, it derives localized average-node stability certificates and first-layer Gaussian ReLU error bounds using a weighted threshold-margin mass $\mathcal{M}_n(u)$ rather than exact mask recovery. Second, it identifies the covariance-decorated rooted neighborhood $\mathcal{N}_R(i)$ as the sufficient structural object and constructs a faithful uncolored bounded-degree encoding connecting marked action convergence ($d_{\mathrm{act}}^{R,h}$) to decorated local convergence.

### Main Results

- **Stability Without Exact Mask Recovery**: Combines normalized Frobenius bounds, localized nonlinear influence recursions, and exact first-layer Gaussian ReLU errors with a weighted threshold-margin mass $\mathcal{M}_n(u) = n^{-1}\sum_{i \neq j} C_{n,ij}^2 \mathbf{1}\{||C_{n,ij}| - \tau| \le u\}$, showing Wasserstein output-law stability when $t_n / \log n \to \infty$ even with mask flips.
- **Joint Marked Graphop Transferability**: Demonstrates via same-mask controls why mask-only and retained-operator-only metrics fail, then proves marked action-to-local continuity ($\delta_{R,h} \le \omega(d_{\mathrm{act}}^{R,h})$) and empirical cross-dimensional Wasserstein and Gaussian reconstruction-risk bounds.
- **Tighter Certificates & Scaling**: On path-covariance families, localized and Gaussian first-layer refinements lower the median bound-to-error ratio from $538.7$ to $8.95$, while single-edge perturbations exhibit $O(n^{-1})$ average-node error decay.
- **Reconstruction & Design Trade-offs**: Frozen S-VNN denoisers trained at dimension $128$ maintain near-optimal MSE up to dimension $2048$ under matched block covariance families; radial power-grid voltage simulations demonstrate matched transfer ($33 \to 512$ buses) alongside failure under spectral shift; and a 192-network design study shows joint structural–statistical scores rank risk drift better than statistical scores alone (median Spearman $0.480$ vs. $0.407$), while highlighting a stability–accuracy trade-off.

### Publication / Status

Working preprint (December 2026). _(Also complements broader explorations in [Representation, Expressivity, and Structural Probing]({{ '/projects/7_project/' | relative_url }}).)_
