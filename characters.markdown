---
layout:     page
title:      Characters
permalink:  Characters
nav_order:  20
---

Characters built on the SRD are made up of four primary components. A character's _race_ defines its basic mechanical characteristics, while its _class_ determines what abilities and qualities it will gain over time. A character's _skills_ and _feats_ are options you can choose over time to guide the details of its capabilities and qualities. The Srd20 Project refers to these four components as follows.

1. [Background](#background)
2. [Training](#training)
3. [Skills](#skills)
4. [Features](#features)

## Background

The Srd20 Project refers to the collection of physical characteristics, genetic markers, cultural norms, etc. of a character as their "background". This definition includes the traditional SRD races, and the terms "race" and "background" are treated as broadly interchangeable.

### Standard Backgrounds

The _Dungeon Master's Guide_ suggests when designing new backgrounds you ought to use the seven standard [Races](Races) as a basis and guideline.

### Variant Backgrounds

_Unearthed Arcana_ introduces an experimental set of variants based on the standard backgrounds.

<p>
  {% for doc in site.data.variant-backgrounds %}
    <a href='{{ doc[1] }}'>
      {{ doc[0] }}
    </a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>

### Monte Cook's Arcana Unearthed Backgrounds

* No alignments.
* No favored classes.
* Maximum of one ability bonus and one ability penalty.
* Fewer complex racial qualities.

<p>
  {% for doc in site.data.arcana-unearthed-backgrounds %}
    <a href='{{ doc[1] }}'>
        {{ doc[0] }}
    </a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>

{% include all-backgrounds.html %}

## Training

A character's _training_ represents their areas of expertise and growth in certain disciplines. The Srd20 Project uses the word "training" interchangeably with "class" and both words refer to the same set of game mechanics.

{% include all-training.html %}

## Skills

Skills are chosen at character creation from a limited set to define their capabilities in a scene. Its a way of subtly customizing the character's overall training. Skills can be used repeatedly and indefinitely, and your ability to use them successfully scales with character level.

{% include all-skills.html %}

## Features

{% include all-features.html %}

## Special Abilities

## Example Characters

<p>
{% for doc in site.characters %}
  {% if doc.hidden != "yes" %}
    <a href='{{ doc.url }}'>{{ doc.title }}</a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endif %}
{% endfor %}
</p>
