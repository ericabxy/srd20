---
layout: page
title: Documents
---

The Srd20 Project is producing new races, classes, special abilities, locations, and more to experiment with and build upon the SRD ruleset.

## Backgrounds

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

## Locations

<p>
{% for doc in site.locations %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

## Scenarios

<p>
{% for doc in site.scenarios %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

## Special Abilities

A special ability grants a character the option to perform some particular feat, or otherwise grants the character some unusual quality. See [Special Abilities and Conditions](/AbilitiesandConditions) for details.

### Extraordinary (Ex)

> Extraordinary abilities are nonmagical. They are, however, not something that just anyone can do or even learn to do without extensive training. Effects or areas that negate or disrupt magic have no effect on extraordinary abilities.

<p>
{% assign docs = site.special_abilities | where: "category", "extraordinary" %}
{% for doc in docs %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

### Spell-like (Sp)

> Spell-like abilities, as the name implies, are spells and magical abilities that are very much like spells. Spell-like abilities are subject to spell resistance and [_dispel magic_](SpellsD-E#dispel-magic). They do not function in areas where magic is suppressed or negated (such as an [_antimagic field_](SpellsA-B#antimagic-field)).

<p>
{% assign docs = site.special_abilities | where: "category", "spell-like" %}
{% for doc in docs %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

### Supernatural (Su)

> Supernatural abilities are magical but not spell-like. Supernatural abilities are not subject to spell resistance and do not function in areas where magic is suppressed or negated (such as an [_antimagic field_](SpellsA-B#antimagic-field)). A supernatural ability’s effect cannot be dispelled and is not subject to counterspells. See the table below for a summary of the types of special abilities.

<p>
{% assign docs = site.special_abilities | where: "category", "supernatural" %}
{% for doc in docs %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
