---
layout: default
title: Research
---

<!-- ✏️ Short introduction (Markdown). The research aims below come from _data/research.yml -->
My research program evaluates how food environments shape diet quality, food security, and eating behaviors across the lifecourse to improve health and well-being. Current work is organized around three dimensions.

<hr class="research-divider">

{% for aim in site.data.research %}
{% include card.html item=aim %}
{% endfor %}
