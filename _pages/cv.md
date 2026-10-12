---
title: CV
permalink: /cv/
---
# Curriculum Vitae

## Jiawen Lu

Research interests: medical image analysis, multi-center MRI, domain adaptation, annotation-efficient learning, and AI for radiotherapy.

## Publication

{% for pub in site.publications %}{% include publication.html %}{% endfor %}

A downloadable CV and education and employment details will be added when available.

{% if site.author.cv != "" %}<a class="button" href="{{ site.author.cv }}">Download CV</a>{% endif %}
<!-- TODO: Add verified education, affiliation, employment, and CV PDF. -->
