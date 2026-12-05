---
layout:     page
title:      Skills
permalink:  Skills
published:  false
---

<p>
{% for doc in site.skills %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
