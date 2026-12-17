---
layout: page
title: Research
permalink: /projects/
description: Core doctoral research, ongoing explorations, and collaborative applications across graph limits, expressivity, and networked systems.
nav: true
nav_order: 1
display_categories: [Core Doctoral Research, Ongoing Explorations, Collaborative Applications]
horizontal: false
---

<link rel="stylesheet" href="/assets/css/scholar.css">


### Graph limits and learning dynamics

I use graphons, graphops and neural kernels to study how connectivity and sparsity shape learning as networks grow.

### Graph representation learning

I study how information moves through a graph, which routes help a particular task, and which structures a neural network can distinguish.

### Networked computation

I explore how network structure can guide quantum error correction, probabilistic computing and applications in biology.

[Read my research vision and references](/vision/) · [Academic philosophy](/philosophy/)

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
