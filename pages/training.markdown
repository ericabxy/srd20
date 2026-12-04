---
layout:     page
title:      Training
permalink:  /Docs/Training
nav_order:  3
---

## All Training

<p>
  {% for doc in site.training %}
    <a href='{{ doc.url }}'>{{ doc.title }}</a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
