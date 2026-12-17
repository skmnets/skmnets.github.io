---
layout: page
permalink: /publications/
title: Publications
description: Conference papers, workshop papers and selected presentations.
nav: true
nav_order: 3
---

<link rel="stylesheet" href="/assets/css/scholar.css">

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->
{% include bib_search.liquid %}

<div class="publications">

<h2 class="category">Conference Papers</h2>
{% bibliography --group_by none --query @*[category=conference] %}

<h2 class="category">Workshop Papers</h2>
{% bibliography --group_by none --query @*[category=workshop] %}

<h2 class="category">Selected Talks and Presentations</h2>
{% bibliography --group_by none --query @*[category=talk] %}

</div>
