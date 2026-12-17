---
published: false
layout: page
title: "Size-Independent Spectral Damping for Quantum LDPC Decoding"
description: Signed message Jacobians, closed-form minimax spectral regret, and Tanner-graph dynamics in qLDPC decoding (plus thermodynamic computing). Working preprint (Dec 2026).
importance: 7
category: Ongoing Explorations
related_publications: false
---

### Connection to Research Vision

Grounded in the overarching theme of **Computation** (_How can computational systems be improved?_), this direction applies spectral graph analysis and message-passing dynamics to fault-tolerant quantum error correction—complemented by early theoretical inquiry into network topology and sampling efficiency on Thermodynamic Sampling Units (TSUs).

### Research Question

Belief propagation (BP) damping significantly improves two-stage quantum LDPC (qLDPC) decoders such as BP+OSD and BP+LSD, yet relaxation strength $\gamma$ is usually tuned empirically per code size and noise rate. Can a size-independent damping coefficient be derived analytically from structural and algorithmic invariants of the Tanner graph without decoding trials?

### Approach

For parallel scaled min-sum BP over a variable-regular Tanner graph with extrinsic degree $d_v - 1$ and scale $\alpha$, we derive the signed, state-dependent message Jacobian $J$ along non-backtracking two-step dependencies, establish the size- and check-degree-independent spectral bound $\rho(J) \le r := \alpha(d_v - 1)$, and minimize worst-case squared spectral regret over the left half-disk $\Omega_r = \{\lambda \in \mathbb{C} : |\lambda| \le r, \Re\lambda \le 0\}$.

### Main Results

- **Closed-Form Minimax-Regret Rule**: Solves the minimax-regret problem analytically to obtain $\gamma_{\mathrm{rob}}(r) = \frac{2}{2+r}$ for $0 \le r \le \frac{4}{3}$ and $(1+r^2)^{-1/2}$ for $r > \frac{4}{3}$. For bivariate bicycle (BB) codes with $d_v = 3$ and $\alpha = 0.625$, this yields $\gamma = 8/13$ without calibration or spectral estimation.
- **Exact Rank Reduction & Conditional Envelope Transfer**: Factors the frozen Jacobian via selected check minima ($J = PQ$), proving $\mathrm{rank}(J) \le 2|C|$ (a $16.4\times$ coordinate compression on BB144 full detector graphs) and bounding minimizer shift via Hausdorff distance between spectral hulls.
- **Empirical Evaluation Across BB72, BB144, and BB288**: In code-capacity studies across three BB sizes and seven scales, observed logical error rates stay within $0.15$ percentage points of validation sweeps. On a 12-round BB144 circuit-level benchmark ($6{,}000$ matched shots), the analytical rule gives $250$ logical failures versus $249$ for tuned damping and $647$ undamped, while reducing localized statistics decoding (LSD) cluster-growth work by $41\text{--}59\%$ across BB72/144/288 and cutting BB144 mean native wall time by $43.3\text{--}46.7\%$ at $p \in \{0.004, 0.005\}$.
- **Mechanism & Scope Boundaries**: Trajectory diagnostics and reliability-order interventions support an oscillation-suppression and reliability-interface mechanism, while exploratory hypergraph-product studies ($d_v \in \{4, 5\}$) document clear boundary cases showing that spectral regret over a relaxed uncertainty set does not universally predict logical optimality.

### Complementary Interest: Thermodynamic Computing

Alongside qLDPC decoding, a related exploratory interest investigates how coupling topology, spectral gaps, and statistical dependencies affect mixing efficiency in **Thermodynamic Sampling Units (TSUs)** and probabilistic hardware architectures _(theoretical inquiry only; no hardware construction claimed)_.

### Publication / Status

Working preprint (December 2026) — exploratory / working manuscript distinct from accepted conference publications.
