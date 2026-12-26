---
layout: default
title: Research
---

<!-- ✏️ Short introduction (Markdown). The research aims below come from _data/research.yml -->
My research program asks how the places people live, the programs they rely on, and the foods available to them shape diet quality and health. Current work is organized around three aims.

{% for aim in site.data.research %}
{% include card.html item=aim %}
{% endfor %}
