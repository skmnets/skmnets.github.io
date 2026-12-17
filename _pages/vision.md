---
layout: page
permalink: /vision/
title: vision
description: Mathematical Foundations of Learning and Computation on Networks — research vision, intellectual origins, and curated references.
nav: false
nav_order: 1
mermaid:
  enabled: true
  zoomable: true
---

<link rel="stylesheet" href="/assets/css/scholar.css">


## Mathematical Foundations of Learning and Computation on Networks

Understanding how intelligent computational systems operate at a fundamental level—and how their underlying mathematical structures can be exploited to improve their capabilities—is one of the central scientific challenges of the coming decade. Modern neural networks, generative models, and emerging physical computing architectures behave as large collections of interacting units whose macroscopic behavior depends not only on local parameters, but on the global network structures along which signals and gradients flow.

My research program asks when high-dimensional learning and computational systems admit mathematically tractable continuum or operator-theoretic descriptions, what structural information architectures can represent, and how topological insights can guide the design of better learning algorithms and computing substrates. Rather than viewing my projects as isolated papers, I approach them through a theory-first lens grounded in controlled experiments: tracing a continuous line from classical network dynamics and continuum graph limits to neural kernel limits, task-conditioned routing, architectural expressivity, and emerging probabilistic and quantum computing hardware.

---

### 1. Intellectual Origins: From Classical Network Science to Artificial Intelligence

My entry into graph limits began in 2023 through classical problems in network science—particularly studying threshold contagion and network interventions through **Contagion in Graphons** by Erol, Parise, and Teytelboym (2023). On large finite networks organized around interacting communities (such as stochastic block models), tracking high-dimensional realizations directly is analytically unwieldy. Passing to a block graphon replaces sample-specific combinatorial detail with a population-level representation of community-to-community interactions. Under suitable regularity assumptions, the continuum contagion process approximates key macroscopic features of contagion on large sampled graphs and provides tractable coordinates for analyzing network interventions and seeding policies—connecting closely to **graphon games** (Parise & Ozdaglar, 2023) and **graphon control** of large-scale networked linear systems (Gao & Caines, 2020).

At the same time, working through these results underscored a crucial mathematical distinction: convergence of network *dynamics* to a continuum limit does not automatically establish approximation guarantees or structural properties (such as submodularity) for *optimization* problems defined over those networks. Keeping dynamical approximation distinct from optimization guarantees remains a central principle in my work.

In parallel, machine learning theorists began adapting continuum graph representations to analyze neural architectures: Ruiz, Chamon, and Ribeiro (2020) introduced graphon neural networks to formalize GNN size transferability; Levie (2023) developed graphon-signal analysis for stability and generalization; Le and Jegelka (2023) used Backhausz and Szegedy's (2022) **graphops** to extend approximation and transferability guarantees to sparse regimes; and Le and Weber (2026) investigated sparse graph limits in neural combinatorial optimization. On the foundational mathematics side, research on evolving graphons (Athreya, den Hollander, & Röllin, 2021), gradient flows in graphon spaces (Oh, Pal, Somani, & Tripathi, 2024), differential calculus and consistency on graphon spaces (Diao, Guillot, Khare, & Rajaratnam, 2015, 2016), and quasi-randomness and spectral graph theory (Chung, Graham, & Wilson, 1989; Chung, 1997) developed the analytical machinery underlying modern graph-limit reasoning.

Together, these ideas trace the intellectual arc guiding my research:

$$\text{Classical Network Dynamics} \;\longrightarrow\; \text{Population-Level Representations} \;\longrightarrow\; \text{Intervention \& Control} \;\longrightarrow\; \text{Graph Neural Networks} \;\longrightarrow\; \text{Mathematical Theory of Neural Learning}.$$

---

### 2. Primary Research Program I: Graph Limits as a Mathematical Lens for AI

#### Fundamental Motivation
Neural networks are structured dynamical networks: forward representations propagate through layers and sparse connectivity masks, while backward sensitivities flow along adjoint pathways. My doctoral work asks whether graphons, graphops, and operator-theoretic limits can organize neural learning into a coherent mathematical hierarchy rather than merely serving as graph-compression tools:

```mermaid
flowchart LR
    A["1. Initialization and Connectivity"] --> B["2. Graph-Limit / Operator Representation"]
    B --> C["3. Limiting Forward Propagation and Kernels"]
    C --> D["4. Population-Level Loss Functionals"]
    D --> E["5. Adjoint Flow and Gradient Dynamics"]
    E --> F["6. Stability, Transfer, and Finite-Size Corrections"]
```

Central questions include how weights and communication pathways organize themselves during training, what structures remain invariant as architectures or graph sizes scale, and how forward and backward processes interact with the underlying network topology.

#### Core Doctoral Projects
1. **[Normalized Routing Limits for Pruned Neural Networks: NNGP and NTK across Density Regimes]({{ '/projects/1_project/' | relative_url }})** *(LoG 2026, PMLR; [OpenReview](https://openreview.net/forum?id=d1N55tbyIt))*  
   When pruning drives connection density to zero ($p_n \to 0$), raw step graphons collapse in $L^1$. Under local retained-fan-in scaling, wide networks instead depend on a row-Markov routing operator $P = D^{-1}M$, yielding deterministic finite-dimensional NNGP and NTK recursions across dense and vanishing-density regimes and uncovering forward–backward transport asymmetry via block-mass adjoints.
2. **[Community Information Horizons in Discrete Graph Diffusion: A Graphon Analysis]({{ '/projects/2_project/' | relative_url }})** *(LoG 2026, PMLR; [OpenReview](https://openreview.net/forum?id=JfFK82bxG1))*  
   Formulating discrete binary edge-refresh diffusion in probability-graphon space yields an exact affine population trajectory $W_t = \rho + \bar{\alpha}_t(W_0 - \rho)$ and a size-aware structural signal-to-noise ratio $z_t$ separating weak detection, consistency, and exact recovery—explaining the alignment switch in reverse diffusion past the source-information horizon.
3. **[Which Communication Routes Help a GNN? A Graphon Theory of Task-Conditioned Edge Sensitivity]({{ '/projects/3_project/' | relative_url }})** *(Accepted at ICLR 2027; [OpenReview](https://openreview.net/forum?id=Tea9ZCePz6))*  
   Derives an exact task-conditioned edge sensitivity coupling forward representation differences with activation-gated backward adjoints, characterizing when heterophilous communication helps and using graphon coordinates ($\nabla_A^F J_n = n^{-2} G^{(n)}$) to transfer route interventions across graph resolutions (demonstrated on METR-LA).
4. **[When Do Population Models Capture Neural ODE Dynamics?]({{ '/projects/6_project/' | relative_url }})** *(Under review at AISTATS 2027)*  
   Embeds dense finite-width neural ODE interaction matrices and hidden states exactly in signed, weighted graphon coordinates, formulating coarse-graining as projection with an exact closure residual separating *unresolved interaction forcing* from *nonlinear averaging*, alongside nested closure attribution and finite-horizon trajectory bounds.
5. **[Size Transferability of Sparse Covariance Neural Networks: A Joint Marked Graphop Framework]({{ '/projects/9_project/' | relative_url }})** *(Working preprint, Dec 2026)*  
   Develops distributional and Gaussian reconstruction-risk transferability for thresholded covariance neural networks—combining localized stability bounds and a weighted threshold-margin condition with a faithful bounded-degree encoding connecting joint marked graphop action convergence to decorated local stability.

#### Emerging Questions in Program I (Exploratory)
Beyond these five studies, active theoretical questions include: second-order graphon theories and finite-size corrections; task-conditioned optimization of network communication; discrete graph curvature and continuum rewiring; graphon descriptions of attention mechanisms; feature-aware graph diffusion; graphops for sparse neural algorithmic reasoning; and population-level descriptions of training dynamics beyond initialization.

---

### 3. Primary Research Program II: Representation, Expressivity, and Structural Information

Understanding learning dynamics must be paired with understanding *what structural information* an architecture can represent. Foundational analyses (Xu et al., 2019; Morris et al., 2019) established that standard message-passing GNNs are bounded by the 1-Weisfeiler–Leman isomorphism test, prompting extensive work on symmetry-aware spectral and positional encodings—including invariant architectures like SignNet/BasisNet (Lim et al., 2023) and perturbation-stable Stable and Expressive Positional Encodings (Huang et al., 2024).

My ongoing explorations in this second pillar investigate:
- **[Task-Conditioned Structural Probing on Graphs]({{ '/projects/7_project/' | relative_url }})** *(Working manuscript, Nov 2026)*: Derives exact conditional variance and covariance identities for signed unit-row probes, optimizing estimator-interference geometries via weighted coloring, continuous repulsion, and learned amortization for corrected simple-cycle ($\hat{c}_3\text{--}\hat{c}_6$) and Gram-matrix readouts.
- **Higher-order and group-theoretic positional encodings**, including rotary positional encodings (RoPE) and $SU(2)$-based formulations.
- **Geometry- and covariance-informed representations**, including vector and [sparse covariance neural networks]({{ '/projects/9_project/' | relative_url }}), and their connections to neural algorithmic reasoning and combinatorial optimization.

---

### 4. Emerging Computational Paradigms (Exploratory)

I am also interested in how principles from network science and spectral graph theory extend downward into alternative layers of the computational stack:

- **Quantum Error Correction (qLDPC Codes) — [Size-Independent Spectral Damping]({{ '/projects/8_project/' | relative_url }})** *(Working preprint, Dec 2026)*: Drawing on asymptotically good qLDPC constructions (Panteleev & Kalachev, 2022) and two-stage decoding frameworks such as BP-OSD (Roffe et al., 2020) and Localized Statistics Decoding (Hillmann et al., 2025), this work derives a signed message Jacobian and closed-form minimax spectral-regret relaxation rule ($\gamma_{\mathrm{rob}}(r)$, yielding $8/13$ for degree-3 bivariate bicycle codes) together with exact Jacobian rank reduction, reducing LSD cluster-growth work across BB72/144/288 while mapping boundary cases on hypergraph-product codes.
- **Thermodynamic and Probabilistic Computing:** Motivated by thermodynamic AI and Thermodynamic Sampling Units / stochastic processing units (Coles et al., 2023; Melanson et al., 2025), exploratory theoretical questions examine how coupling topology, interaction strengths, spectral properties, and statistical dependencies govern mixing efficiency on probabilistic hardware. *(Theoretical/network inquiry; no physical hardware implementation claimed.)*

---

### 5. Networked Scientific Systems & Interdisciplinary Applications

To avoid fragmenting my core mathematical identity, collaborative and applied domains are distinguished by maturity:
- **Active Collaborations:** Motif-constrained discrete diffusion for molecular generation ([**MoCDiff**]({{ '/projects/4_project/' | relative_url }}), ICML 2026 Workshop) and residual set modeling for combinatorial gene regulatory network inference ([**GRN Exact Set Discovery**]({{ '/projects/5_project/' | relative_url }}), ICLR 2026 Workshops).
- **Broader Intellectual Interests:** Network optimization and interventions, neural combinatorial optimization, higher-order biological interactions, and biomolecular foundation models.

---

### 6. Selected Intellectual Influences & Reading List

*(The references below are cited strictly to document the scientific context and literature motivating these research questions; they do not imply endorsement or collaboration.)*

#### Network Dynamics, Graphon Games & Control
- **Erol, S., Parise, F., & Teytelboym, A. (2023).** *Contagion in Graphons.* Journal of Economic Theory, 211, 105673 (earlier version in ACM EC '20). DOI: [10.1016/j.jet.2023.105673](https://doi.org/10.1016/j.jet.2023.105673)
- **Parise, F., & Ozdaglar, A. (2023).** *Graphon games: A statistical framework for network games and interventions.* Econometrica, 91(1), 191–225 ([arXiv:1802.00080](https://arxiv.org/abs/1802.00080)). DOI: [10.3982/ECTA17564](https://doi.org/10.3982/ECTA17564)
- **Gao, S., & Caines, P. E. (2020).** *Graphon Control of Large-Scale Networks of Linear Systems.* IEEE Transactions on Automatic Control, 65(10), 4090–4105. DOI: [10.1109/TAC.2019.2955976](https://doi.org/10.1109/TAC.2019.2955976)

#### Graph Limits, Graphons & Graphops in Machine Learning
- **Ruiz, L., Chamon, L. F. O., & Ribeiro, A. (2020).** *Graphon Neural Networks and the Transferability of Graph Neural Networks.* Advances in Neural Information Processing Systems (NeurIPS 2020), 33.
- **Levie, R. (2023).** *A Graphon-Signal Analysis of Graph Neural Networks.* Advances in Neural Information Processing Systems (NeurIPS 2023), 36 ([arXiv:2305.15987](https://arxiv.org/abs/2305.15987)).
- **Le, T., & Jegelka, S. (2023).** *Limits, approximation and size transferability for GNNs on sparse graphs via graphops.* Advances in Neural Information Processing Systems (NeurIPS 2023), 36 ([arXiv:2306.04495](https://arxiv.org/abs/2306.04495)).
- **Le, T., & Weber, M. (2026).** *On Sparse Graph Limits for Neural Combinatorial Optimization.* Preprint ([arXiv:2611.01069](https://arxiv.org/abs/2611.01069)).

#### Mathematical Foundations: Graph Limits, Norms, Evolving Graphons & Gradient Flows
- **Backhausz, Á., & Szegedy, B. (2022).** *Action convergence of operators and graphs.* Canadian Journal of Mathematics, 74(1), 72–121 ([arXiv:1811.00626](https://arxiv.org/abs/1811.00626)). DOI: [10.4153/S0008414X2000070X](https://doi.org/10.4153/S0008414X2000070X)
- **Athreya, S., den Hollander, F., & Röllin, A. (2021).** *Graphon-valued stochastic processes from population genetics.* The Annals of Applied Probability, 31(4), 1724–1745 ([arXiv:1908.06241](https://arxiv.org/abs/1908.06241)).
- **Oh, S., Pal, S., Somani, R., & Tripathi, R. (2024).** *Gradient flows on graphons: existence, convergence, continuity equations.* Journal of Theoretical Probability, 37, 1469–1522 ([arXiv:2111.09459](https://arxiv.org/abs/2111.09459)).
- **Diao, P., Guillot, D., Khare, A., & Rajaratnam, B. (2015).** *Differential Calculus on Graphon Space.* Journal of Combinatorial Theory, Series A, 133, 183–227 ([arXiv:1403.3736](https://arxiv.org/abs/1403.3736)).
- **Diao, P., Guillot, D., Khare, A., & Rajaratnam, B. (2016).** *Model-free consistency of graph partitioning.* Preprint ([arXiv:1608.03860](https://arxiv.org/abs/1608.03860)).
- **Chung, F. R. K., Graham, R. L., & Wilson, R. M. (1989).** *Quasi-random graphs.* Combinatorica, 9(4), 345–362.
- **Chung, F. R. K. (1997).** *Spectral Graph Theory.* CBMS Regional Conference Series in Mathematics, No. 92, American Mathematical Society.

#### GNN Expressivity, Symmetries & Positional Encodings
- **Xu, K., Hu, W., Leskovec, J., & Jegelka, S. (2019).** *How Powerful are Graph Neural Networks?* International Conference on Learning Representations (ICLR 2019).
- **Morris, C., Ritzert, M., Fey, M., Hamilton, W. L., Lenssen, J. E., Rattan, G., & Grohe, M. (2019).** *Weisfeiler and Leman Go Neural: Higher-order Graph Neural Networks.* AAAI Conference on Artificial Intelligence (AAAI 2019).
- **Lim, D., Robinson, J., Zhao, L., Smidt, T., Sra, S., Maron, H., & Jegelka, S. (2023).** *Sign and Basis Invariant Networks for Spectral Graph Representation Learning.* ICLR 2023 Spotlight ([arXiv:2202.13013](https://arxiv.org/abs/2202.13013)).
- **Huang, Y., Lu, W., Robinson, J., Yang, Y., Zhang, M., Jegelka, S., & Li, P. (2024).** *On the Stability of Expressive Positional Encodings for Graphs.* ICLR 2024 ([arXiv:2310.02579](https://arxiv.org/abs/2310.02579)).

#### Emerging Computing Paradigms (Thermodynamic Computing & Quantum Error Correction)
- **Coles, P. J., Szczepanski, C., Melanson, D., Donatella, K., Martinez, A. J., & Sbahi, F. (2023).** *Thermodynamic AI and the fluctuation frontier.* arXiv preprint (2023).
- **Melanson, D., et al. (2025).** *Thermodynamic computing system for AI applications.* Nature Communications, 16, 3757 ([arXiv:2312.04836](https://arxiv.org/abs/2312.04836)).
- **Panteleev, P., & Kalachev, G. (2022).** *Asymptotically Good Quantum and Locally Testable Classical LDPC Codes.* STOC 2022 ([arXiv:2111.03654](https://arxiv.org/abs/2111.03654)).
- **Roffe, J., White, D. R., Burton, S., & Campbell, E. T. (2020).** *Decoding Across the Quantum Low-Density Parity-Check Code Landscape.* Physical Review Research, 2, 043423 ([arXiv:2005.07016](https://arxiv.org/abs/2005.07016)).
- **Hillmann, T., Berent, L., Quintavalle, A. O., Eisert, J., Wille, R., & Roffe, J. (2025).** *Localized statistics decoding for quantum low-density parity-check codes.* Nature Communications, 16, 8214 ([arXiv:2406.18655](https://arxiv.org/abs/2406.18655)).
