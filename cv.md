---
layout: default
title: Curriculum Vitae
permalink: /cv/
# ✏️ To update: replace assets/cv.pdf with your new file (same name) and change this date.
pdf: /assets/cv.pdf
updated: "December 2026"
---

<div class="cv-actions">
  <a class="button" href="{{ page.pdf | relative_url }}" download>Download CV (PDF)</a>
  <a class="button button-secondary" href="{{ page.pdf | relative_url }}" target="_blank" rel="noopener">Open in new tab</a>
  <span class="small">Last updated {{ page.updated }}</span>
</div>

<object class="cv-embed" data="{{ page.pdf | relative_url }}#view=FitH" type="application/pdf">
  <p>Your browser can’t display the PDF here.
  <a href="{{ page.pdf | relative_url }}">Download the CV</a> instead.</p>
</object>
