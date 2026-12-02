---
layout: page
title: Characters
---

The Srd20 Project is producing new races, classes, special abilities, locations, and more to experiment with and build upon the SRD ruleset.

## Backgrounds

Work-in-progress racial backgrounds designed to bring variety to player choices without adding complexity. Many of these are adapted from creatures from the Monster or Psionic section of the SRD, modified to bring them in balance with the standard backgrounds and appropriate for beginners.

<p>
{% for doc in site.backgrounds %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

## Characters

<p>
{% for doc in site.characters %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
