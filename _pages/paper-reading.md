---
layout: archive
title: "Paper Reading Notes"
permalink: /paper_reading/
author_profile: true
reading_page: true
---

{% include reading-styles.html %}
<nav class="reading-nav" aria-label="Reading note categories">
  <a href="#carbon-based-views">Carbon-Based Views</a>
  <a href="#autoresearch">AutoResearch</a>
  <a href="#ai4bio">AI4Bio</a>
</nav>
<section class="reading-section" id="carbon-based-views">
  <h2>Carbon-Based Views</h2>
  <p class="reading-section__description">News&amp;views written by a carbon-based life form</p>
  {% assign essays = site.carbon_views | sort: "date" | reverse %}
  {% if essays.size > 0 %}
  <div class="reading-grid">
  {% for item in essays %}{% include reading-card.html item=item %}{% endfor %}
  </div>
  {% else %}
  <p class="reading-empty">No essays yet.</p>
  {% endif %}
</section>
<section class="reading-section" id="autoresearch">
  <h2>AutoResearch</h2>
  <p class="reading-section__description">MLLMs and AI Agents for streamlining labor-intensive research workflows.</p>
  <div class="reading-grid">
  {% assign notes = site.paper_reading | where: "category", "autoresearch" | reverse %}
  {% for item in notes %}{% include reading-card.html item=item %}{% endfor %}
  </div>
</section>
<section class="reading-section" id="ai4bio">
  <h2>AI4Bio</h2>
  <p class="reading-section__description">Exploring deep learning applications in single-cell perturbation, multi-omics translation, and H&amp;E-to-omics integration.</p>
  <div class="reading-grid">
  {% assign notes = site.paper_reading | where: "category", "ai4bio" | reverse %}
  {% for item in notes %}{% include reading-card.html item=item %}{% endfor %}
  </div>
</section>
