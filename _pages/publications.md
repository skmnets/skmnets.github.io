---
layout: page
permalink: /publications/
title: Publications
description: Publications, manuscripts, and selected presentations in graph machine learning, graph limits, network science, quantum decoding, and computational biology.
nav: true
nav_order: 2
---

<link rel="stylesheet" href="/assets/css/scholar.css">


<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->
{% include bib_search.liquid %}

<div class="publications">

<h2 class="category">Peer-Reviewed Conference Proceedings</h2>
{% bibliography --group_by none --query @*[category=conference] %}

<h2 class="category">Manuscripts and Working Preprints</h2>
<ol class="bibliography">
  <li>
    <div class="row">
      <div class="col col-sm-2 abbr"><abbr class="badge rounded w-100">Under Review</abbr></div>
      <div class="col-sm-8">
        <div class="title">When Do Population Models Capture Neural ODE Dynamics?</div>
        <div class="periodical"><em>Manuscript under review at AISTATS 2027.</em></div>
        <div class="links">
          <a href="{{ '/projects/6_project/' | relative_url }}" class="btn btn-sm z-depth-0" role="button">Project</a>
        </div>
      </div>
    </div>
  </li>
  <li>
    <div class="row">
      <div class="col col-sm-2 abbr"><abbr class="badge rounded w-100">Preprint</abbr></div>
      <div class="col-sm-8">
        <div class="title">Size Transferability of Sparse Covariance Neural Networks: A Joint Marked Graphop Framework</div>
        <div class="periodical"><em>Working preprint, December 2026 (author information to be finalized).</em></div>
        <div class="links">
          <a href="{{ '/projects/9_project/' | relative_url }}" class="btn btn-sm z-depth-0" role="button">Project</a>
        </div>
      </div>
    </div>
  </li>
  <li>
    <div class="row">
      <div class="col col-sm-2 abbr"><abbr class="badge rounded w-100">Working Draft</abbr></div>
      <div class="col-sm-8">
        <div class="title">Size-Independent Spectral Damping for Quantum LDPC Decoding</div>
        <div class="periodical"><em>Working preprint, December 2026 (author information to be finalized).</em></div>
        <div class="links">
          <a href="{{ '/projects/8_project/' | relative_url }}" class="btn btn-sm z-depth-0" role="button">Project</a>
        </div>
      </div>
    </div>
  </li>
  <li>
    <div class="row">
      <div class="col col-sm-2 abbr"><abbr class="badge rounded w-100">Working Draft</abbr></div>
      <div class="col-sm-8">
        <div class="title">Task-Conditioned Structural Probing on Graphs: Estimator-Aware Geometries, Neural Readouts, and Computational Trade-offs</div>
        <div class="periodical"><em>Working manuscript, November 2026 (author list to be confirmed).</em></div>
        <div class="links">
          <a href="{{ '/projects/7_project/' | relative_url }}" class="btn btn-sm z-depth-0" role="button">Project</a>
        </div>
      </div>
    </div>
  </li>
</ol>

<h2 class="category">Workshop Papers</h2>
{% bibliography --group_by none --query @*[category=workshop] %}

<h2 class="category">Selected Talks and Presentations</h2>
{% bibliography --group_by none --query @*[category=talk] %}

</div>
