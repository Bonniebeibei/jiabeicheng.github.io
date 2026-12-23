---
layout: archive
title: "Carbon-Based Views"
permalink: /carbon-based-views/
author_profile: true
---

{% include reading-styles.html %}
<p class="reading-intro">News&amp;views written by a carbon-based life form</p>
{% assign essays = site.carbon_views | sort: "date" | reverse %}
{% if essays.size > 0 %}
<div class="reading-grid">
{% for item in essays %}{% include reading-card.html item=item %}{% endfor %}
</div>
{% else %}
<p class="reading-empty">No essays yet.</p>
{% endif %}
