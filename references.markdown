---
layout:     page
title:      References
permalink:  /References
nav_order:  35
system:
  Basic Rules and Legal: BasicRulesAndLegal
  Spells: Spells
  Magic Items: MagicItems
  Monsters: Monsters
  Psionics: Psionics
  Epic: Epic
  Divine: Divine
modern:
  Modern Basics: ModernBasics
  Arcana: Arcana
  Future: Future
  Menaces: Menaces
---

> The System Reference Document is a comprehensive toolbox consisting of rules, races, classes, feats, skills, various systems, spells, magic items, and monsters compatible with the d20 System version of Dungeons & Dragons and various other roleplaying games from Wizards of the Coast.

Material published in the System Reference Document is considered Open Game Content under the Open Game License, and anyone may use, modify, and distribute it.

__System Reference Document:__ {% for doc in page.system %}[{{ doc[0] }}]({{ doc[1] }}){% unless forloop.last %} &bull; {% endunless %}{% endfor %}

__Modern System Reference Document:__ {% for doc in page.modern %}[{{ doc[0] }}]({{ doc[1] }}){% unless forloop.last %} &bull; {% endunless %}{% endfor %}
