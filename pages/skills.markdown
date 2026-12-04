---
layout:     page
title:      Skills
permalink:  /Docs/Skills
nav_order:  4
---

<p>
{% for doc in site.skills %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
