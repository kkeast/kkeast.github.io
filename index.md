---
layout: default
title: Home
hide_title: true
photo: /assets/img/headshot.jpg
---

<section class="hero">
  <img class="headshot" src="{{ page.photo | relative_url }}" alt="Portrait of {{ site.author.name }}">
  <div class="hero-text">
    <h1>{{ site.author.name }}</h1>
    <p class="affiliation">{{ site.author.position }}<br>{{ site.author.department }}<br>{{ site.author.institution }}</p>

<div markdown="1">
<!-- ✏️ EDIT YOUR BIO BELOW (normal Markdown) -->

I am an interdisciplinary social scientist and public health nutrition researcher working at the intersection of **nutritional epidemiology** and **public health nutrition**. My research examines how food environments, food assistance programs, and diet quality shape cardiometabolic health across the life course, with a focus on reducing nutrition-related health inequities.

I use large cohort studies, community-engaged methods, and policy evaluation to generate evidence that informs programs and policy. I also teach courses in nutrition science and public health, and mentor students from diverse backgrounds.

<!-- ✏️ END OF BIO -->
</div>

    {% include profile-links.html %}
  </div>
</section>
