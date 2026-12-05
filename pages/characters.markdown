---
layout:     page
title:      Characters
permalink:  Characters
nav_order:  20
---

## Backgrounds

The Srd20 Project refers to the collection of physical characteristics, genetic markers, cultural norms, etc. of a character as their "background". This definition includes the traditional SRD races, and the terms "race" and "background" are treated as broadly interchangeable.

### Standard Backgrounds

The _Dungeon Master's Guide_ suggests when designing new backgrounds you ought to use the seven standard [Races](Races) as a basis and guideline.

### Variant Backgrounds

_Unearthed Arcana_ introduces an experimental set of variants based on the standard backgrounds.

### Monte Cook's Arcana Unearthed Backgrounds

* No alignments.
* No favored classes.
* Maximum of one ability bonus and one ability penalty.
* Fewer complex racial qualities.

<p>
  {% for doc in site.data.arcana-unearthed-backgrounds %}
    <a href='/{{ doc[1] }}'>
        {{ doc[0] }}
    </a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>

### Peoples of the World Mill

This set of backgrounds meant for a science fantasy setting is adapted from [Psionic Races](PsionicRaces) and [Psionic Monsters](PsionicMonsters) according to the preceding guidelines and examples.

<p>
  {% for doc in site.data.solar-system-backgrounds %}
    <a href='/{{ doc[1] }}'>
        {{ doc[0] }}
    </a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>

### All Backgrounds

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
