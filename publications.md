---
layout: default
title: Publications
---

<!-- Publications are listed in _data/publications.yml — this page sorts and groups them automatically. -->
<p class="lede">Full list also available on
{% if site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" target="_blank" rel="noopener">Google Scholar</a>{% endif %}
and <a href="{{ site.links.orcid }}" target="_blank" rel="noopener">ORCID</a>.
<strong>Bold</strong> indicates {{ site.author.name }}.</p>

{% assign all = site.data.publications | sort: "year" | reverse %}
{% assign peer = all | where: "type", "peer-reviewed" %}
{% assign first = peer | where: "first_author", true %}
{% assign coauthor = peer | where_exp: "p", "p.first_author != true" %}
{% assign other = all | where_exp: "p", "p.type != 'peer-reviewed'" %}

<h2>Peer-Reviewed Publications</h2>

<h3>First Author</h3>
<ol class="pubs" reversed>
{% for pub in first %}{% include publication.html pub=pub %}{% endfor %}
</ol>

<h3>Co-Author</h3>
<ol class="pubs" reversed>
{% for pub in coauthor %}{% include publication.html pub=pub %}{% endfor %}
</ol>

{% if other.size > 0 %}
<h2>Other Publications</h2>
<p class="small">Reports, commentaries, book chapters, and preprints.</p>
<ol class="pubs" reversed>
{% for pub in other %}{% include publication.html pub=pub %}{% endfor %}
</ol>
{% endif %}
