---
layout: default
title: Teaching
photo: /assets/img/teaching.svg
photo_alt: "Kelsey teaching a nutrition seminar"
---

<div class="teaching-intro">
  <img src="{{ page.photo | relative_url }}" alt="{{ page.photo_alt }}">
  <div markdown="1">
<!-- ✏️ Teaching philosophy / intro (Markdown) -->
I teach nutrition as a science that lives in communities. My courses connect core nutrition and epidemiologic methods to real-world public health problems, using case studies, data from national surveys, and partnerships with local organizations. I aim to build an inclusive classroom where students from all backgrounds can see themselves as future nutrition scientists and practitioners.
  </div>
</div>

<h2>Courses Taught</h2>
<!-- Courses come from _data/courses.yml -->
{% assign groups = site.data.courses | group_by: "role" %}
{% for g in groups %}
<h3>{{ g.name }}</h3>
<ul class="courses">
  {% for c in g.items %}
  <li>
    <span class="course-title">{% if c.code %}{{ c.code }}: {% endif %}{{ c.title }}</span>
    <span class="course-meta">{{ c.institution }} · {{ c.terms }}{% if c.notes %} · {{ c.notes }}{% endif %}</span>
  </li>
  {% endfor %}
</ul>
{% endfor %}

<h2>Student Feedback</h2>
<!-- Testimonials come from _data/testimonials.yml -->
<div class="testimonials">
{% for t in site.data.testimonials %}
  <blockquote class="testimonial">
    <p>“{{ t.quote }}”</p>
    <footer>— {{ t.attribution }}</footer>
  </blockquote>
{% endfor %}
</div>
