---
layout: default
title: Teaching
description: "Teaching in nutrition science, public health, research methods, and nutrition education."
---

<div markdown="1">
<!-- ✏️ Teaching philosophy / intro (Markdown) -->
I teach courses in nutrition, public health, and research methods. My teaching philosophy is grounded in pedagogical theory and shaped by personal and professional experiences. In the classroom, I work to create an environment in which students: 1) are actively engaged and curious about the study of nutrition, food systems, and public health while developing transferable and applied skills; and 2) experience a collaborative, safe and inclusive classroom suited for all learning styles, backgrounds, and identities.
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
