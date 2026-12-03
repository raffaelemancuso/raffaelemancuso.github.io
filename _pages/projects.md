---
layout: page
title: collab
permalink: /projects/
description: funded projects and research contracts I contributed to.
nav: true
nav_order: 2
---

<!-- pages/projects.md -->
<div class="projects">
{% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-3">
  {% for project in sorted_projects %}
    {% include projects.liquid %}
  {% endfor %}
  </div>
</div>
