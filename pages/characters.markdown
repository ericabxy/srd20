---
layout:     page
title:      Characters
permalink:  /Docs/Characters
nav_order:  6
---

The Srd20 Project is producing new races, classes, special abilities, locations, and more to experiment with and build upon the SRD ruleset.

## Characters

<p>
{% for doc in site.characters %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
