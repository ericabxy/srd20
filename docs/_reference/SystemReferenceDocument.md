---
title:  System Reference Document
index:
  
---

This material is Open Game Content, and is licensed for public use under the terms of the Open Game License v1.0a.

# System Reference Document

{% for group in site.data.grouped-srd %}
<h3>{{ group[0] }}</h3>
<p>
  {% for doc in group[1] %}
  <a href='{{ doc[1] }}'>{{ doc[0] }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
{% endfor %}
