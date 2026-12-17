---
published: false
layout: page
title: When Do Population Models Capture Neural ODE Dynamics?
description: Exact graphon embedding, projection closure residuals, nested attribution, and finite-horizon stability for neural ODEs. Under review at AISTATS 2027.
importance: 4
category: Core Doctoral Research
related_publications: false
---

### Connection to Research Vision

Within **Primary Research Program I** (_Graph Limits as a Mathematical Lens for AI_), this study investigates when high-dimensional continuous-depth neural systems admit autonomous low-dimensional population descriptions—turning coarse-graining into a measurable dynamical closure problem in signed, weighted graphon coordinates.

### Research Question

When does averaging hidden coordinates preserve a neural ODE's computation? Because opposing subgroups can cancel in a population mean while still influencing the learned interaction operator, a coarse population model can appear dynamically quiet even while discarded contrasts drive downstream behavior.

### Approach

A width-$n$ dense interaction matrix $A_n = B/n$ and hidden trajectory $h_n(t)$ are embedded without approximation as a signed step kernel $K_n(u, v)$ and signal $h_n(t, u)$ on $[0, 1]^2$. Partitioning $[0, 1]$ defines mass-weighted averaging ($P$), lifting ($J$), and orthogonal projection ($\Pi = JP$), casting population reduction as an exact closure decomposition rather than generic low-rank compression.

### Main Results

- **Exact Closure Decomposition**: Projecting the dynamics $\dot{h} = -\lambda h + A\varphi(h)$ yields $\dot{\bar{h}} = -\lambda \bar{h} + M\varphi(\bar{h}) + r$ with $r = \epsilon + \nu$, separating **unresolved interaction forcing** $\epsilon = PA(I-\Pi)\varphi(h)$ (variation erased by averaging that the learned operator still uses) from **nonlinear averaging** $\nu = M[P\varphi(h) - \varphi(Ph)]$.
- **Nested Attribution & Finite-Horizon Stability**: A nested-projection identity attributes coarse interaction forcing to contrasts recovered by refinement ($\epsilon_c = P_c A(\Pi_f - \Pi_c)\varphi(h) + P_c A(I - \Pi_f)\varphi(h)$), and a Gronwall-type bound relates closure residuals and operator action on visited features to autonomous rollout error—explaining why global $L^2$ kernel distance is stronger than dynamical fidelity.
- **Controlled & Contextual-Routing Findings**: Perturbing a four-population baseline by two rank-one residuals of equal $L^2$ norm ($0.30$) yields a $28.4\times$ gap in rollout RMS ($0.0658$ vs. $0.00231$). Across 30 trained contextual-routing neural ODEs, an interaction-informed 12-population refinement lowers relative closure from $39.68\%$ to $0.22\%$ and recovers $99.23\%$ accuracy (vs. $99.38\%$ dense), outperforming all 300 matched random refinements.
- **Real-Data HAR Stress Test**: Across 20 frozen width-128 Human Activity Recognition checkpoints, unresolved interaction forcing remains substantial even at weak saturation ($62.42 \pm 4.30\%$ vs. $7.86 \pm 0.99\%$ nonlinear averaging), and projected endpoint agreement can mask large readout interaction-increment error ($78\text{--}84\%$).

### Publication / Status

Manuscript under review at **AISTATS 2027**.
