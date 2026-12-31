---
title:      Fighter Mage
pronouns:   [she, her]
hitdie:     8
attack:     Average
fort:       Good
will:       Good
skills:     2
---

This material is Open Game Content, and is licensed for public use under the terms of the Open Game License v1.0a.

# Fighter Mage

The fighter mage combines the talents of a sorcerer with the martial training of a fighter.

## Game Rule Information

Fighter mages have the following game statistics.

{% include game-rule-information.html %}

### Class Skills

{% assign skills = site.data.class-skills.fighter | concat: site.data.class-skills.wizard | sort %}

<p>
The fighter mage's class skills (and the key ability for each skill) are
{% for name in skills %}
  {% assign url = site.data.skills[name] %}
  {% assign ability = site.data.key-abilities[name] %}
  <a href="{{ url }}">{{ name }}</a> ({{ ability }}){% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
</p>

{% include skills-known.html %}

### Class Features

All of the following are class features of the fighter mage.

{% assign it = "he" %}
{% assign its = "his" %}
{% assign name = page.title | downcase %}

__Weapon and Armor Proficiency:__ A {{ name }} is proficient with all simple and martial weapons and light armor and shields.

{% include features/bard-spells.html %}

{% include features/athame.html %}

{% include features/shimmering-shield.html %}

__Bonus Feats:__ At 5th level, the {{ name }} gets a bonus feat. The {{ name }} gains an additional bonus feat at 10th level, and another at 15th and 20th. Draw these bonus feats from the list of fighter bonus feats or metamagic feats.

_Fighter Bonus Feats:_ {% include fighter-bonus-feats.html %}.

_Metamagic Feats:_ {% include metamagic-feats.html %}.

{% include features/sprightly-step.html %}

{% include features/slice-through-wardings.html %}

{% include features/familiarity-with-magic.html %}

{% include features/spell-parry.html %}

{% include features/slice-through-spells.html %}

## Copyright Notice

Open Game License v 1.0a Copyright 2000, Wizards of the Coast, Inc.

System Reference Document Copyright 2000-2003, Wizards of the Coast, Inc.; Authors Jonathan Tweet, Monte Cook, Skip Williams, Rich Baker, Andy Collins, David Noonan, Rich Redman, Bruce R. Cordell, John D. Rateliff, Thomas Reid, James Wyatt, based on original material by E. Gary Gygax and Dave Arneson.

_Monte Cook’s Arcana Unearthed_ Copyright 2003 Monte J. Cook. All rights reserved.
