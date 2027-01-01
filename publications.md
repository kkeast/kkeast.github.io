---
layout: default
title: Publications
description: "Publications and under-review research by Kelsey Kinderknecht East in public health nutrition, food security, diet quality, and health."
---

<!-- Publications are listed in _data/publications.yml — this page sorts and groups them automatically. -->
<p class="lede">Full list also available on
{% if site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" target="_blank" rel="noopener">Google Scholar</a>{% endif %}
and <a href="{{ site.links.orcid }}" target="_blank" rel="noopener">ORCID</a>.
<br><strong>Bold</strong> indicates {{ site.author.name }} (formerly Kelsey Leigh Kinderknecht).</p>

{% assign all = site.data.publications %}
{% assign peer = all | where: "type", "peer-reviewed" %}
{% assign first = peer | where: "first_author", true %}
{% assign coauthor = peer | where_exp: "p", "p.first_author != true" %}
{% assign conference = all | where: "type", "conference" %}
{% assign reports = all | where: "type", "report" %}
{% assign abstracts = all | where: "type", "abstract" %}
{% assign other = conference | concat: reports | concat: abstracts %}
{% assign submitted = all | where: "type", "submitted" %}


{% if submitted.size > 0 %}
<h2>Under Review</h2>
{% include pub-list.html pubs=submitted %}
{% endif %}

<h2>Peer-Reviewed Publications</h2>

<h3>First Author</h3>
{% include pub-list.html pubs=first %}

<h3>Co-Author</h3>
{% include pub-list.html pubs=coauthor %}

{% if other.size > 0 %}
<h2>Other Publications</h2>
<p class="small">Conference presentations, abstracts, and reports.</p>
{% include pub-list.html pubs=other %}
{% endif %}
