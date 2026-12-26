---
layout: default
title: Consulting
---

{% if site.consulting.available %}
<section class="callout">
  <p class="callout-eyebrow">Now accepting new projects</p>
  <h2 class="callout-title">Nutrition expertise for programs, policy, and products</h2>
  <p>I partner with public health agencies, nonprofits, foundations, and food-sector organizations on evaluation, evidence reviews, and nutrition program design. Projects range from short advisory engagements to multi-year evaluations.</p>
  <div class="callout-actions">
    <a class="button" href="mailto:{{ site.consulting.email }}?subject=Consulting%20inquiry">Email {{ site.consulting.email }}</a>
    {% if site.consulting.calendar != "" %}<a class="button button-secondary" href="{{ site.consulting.calendar }}" target="_blank" rel="noopener">Book an intro call</a>{% endif %}
  </div>
</section>
{% endif %}

<!-- ✏️ Services (Markdown). Projects below come from _data/consulting.yml -->
<div markdown="1" class="services">

## Services

- **Program and policy evaluation:** study design, outcome measurement, and analysis for nutrition and food-access programs
- **Evidence reviews:** rapid and systematic reviews and policy briefs on diet, food environments, and health
- **Dietary assessment:** selecting, adapting, and validating dietary measures for research and practice
- **Data analysis:** analysis of national surveys (NHANES, NHIS) and program data
- **Advisory and training:** expert input for advisory boards, workshops, and staff training

</div>

<h2>Selected Projects</h2>
{% for project in site.data.consulting %}
{% include card.html item=project %}
{% endfor %}
