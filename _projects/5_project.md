---
layout: skm
title: Exact Set Discovery in Gene Regulatory Networks
description: "Can we identify the full set of transcription factors that regulate a gene together?"
importance: 5
category: Workshop papers
---

![Schematic illustration of the paper](/assets/img/papers/regulator-sets.svg){: .project-figure }

A model that predicts individual regulatory links can miss how transcription factors act together. We first shortlisted candidate regulators for each target gene and then scored sets of candidates.

We tested how often the model recovered the entire set on the SERGIO benchmark. For sets of three regulators, exact recovery improved from 22.2% to 34.2% when we accounted for interactions within the set.

Presented across workshops at **ICLR 2026** (_Gen²_ and _MLGenX_).
