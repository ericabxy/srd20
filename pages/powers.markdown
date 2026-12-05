---
layout:     page
title:      Powers
permalink:  /Docs/Powers
published:  false
---

<p>
{% for doc in site.powers %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
