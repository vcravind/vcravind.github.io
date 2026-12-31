---
layout: page
title: Research
subtitle: Selected work in sensor fusion, target tracking, and estimation.
permalink: /projects/
---

{% assign areas = site.data.projects | group_by: "area" %}
{% for area in areas %}
<section class="section">
  <h2>{{ area.name }}</h2>
  {% for p in area.items %}
  <div class="pub">
    <div class="pub-year">{{ p.year }}</div>
    <div>
      <p class="pub-title">{{ p.title }}</p>
      <p class="pub-summary">{{ p.description }}</p>
      <p class="pub-venue">{{ p.meta }}</p>
      {% if p.links %}
      <p class="pub-links">
        {% if p.links.paper %}<a href="{{ p.links.paper }}">Paper</a>{% endif %}
        {% if p.links.patent %}<a href="{{ p.links.patent }}">Patent</a>{% endif %}
        {% if p.links.code %}<a href="{{ p.links.code }}">Code</a>{% endif %}
        {% if p.links.demo %}<a href="{{ p.links.demo }}">Demo</a>{% endif %}
        {% if p.links.docs %}<a href="{{ p.links.docs }}">Docs</a>{% endif %}
      </p>
      {% endif %}
    </div>
  </div>
  {% endfor %}
</section>
{% endfor %}
