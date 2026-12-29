---
layout: default
title: Consulting
---

<!-- Projects below come from _data/consulting.yml -->
<h2>Selected Projects</h2>
{% for project in site.data.consulting %}
{% include card.html item=project %}
{% endfor %}
