---
layout:     page
title:      Training
---

<p>
  {% for doc in site.training %}
    <a href='{{ doc.url }}'>{{ doc.title }}</a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
