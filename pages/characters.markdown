---
layout:     page
title:      Characters
permalink:  Characters
nav_order:  20
---

## Backgrounds

The Srd20 Project refers to the collection of physical characteristics, genetic markers, cultural norms, etc. of a character as their "background". This definition includes the traditional SRD races, and the terms "race" and "background" are treated as broadly interchangeable.

<p>
{% for doc in site.backgrounds %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

## Training

A character's _training_ represents their areas of expertise and growth in certain disciplines. The Srd20 Project uses the word "training" interchangeably with "class" and both words refer to the same set of game mechanics.

<p>
  {% for doc in site.training %}
    <a href='{{ doc.url }}'>{{ doc.title }}</a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>

## Examples

<p>
{% for doc in site.characters %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
