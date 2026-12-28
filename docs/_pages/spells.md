---
layout:     page
title:      Spells
permalink:  /Spells
nav_order:  20
---

<p>
{% for doc in site.spells %}
    <a href="{{ doc.url }}">{{ doc.title }}</a>
    {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
