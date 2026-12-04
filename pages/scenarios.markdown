---
layout:     page
title:      Scenarios
permalink:  /Docs/Scenarios
nav_order:  8
---

The Srd20 Project is producing new races, classes, special abilities, locations, and more to experiment with and build upon the SRD ruleset.

## Scenarios

<p>
{% for doc in site.scenarios %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

