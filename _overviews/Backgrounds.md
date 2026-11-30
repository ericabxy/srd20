---
layout:     page
title:      Backgrounds
---

The Srd20 Project refers to the collection of physical characteristics, genetic markers, cultural norms, etc. of a character as their "background". This definition includes the traditional SRD races, and the terms "race" and "background" are treated as broadly interchangeable.

<p>
{% for doc in site.backgrounds %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

## Why "Background"?

The word "race" in the SRD usually refers to a mix of genetic and cultural characteristics. For example, 

### Example: Half-human Elves

* Medium: As Medium creatures, half-human elves have no special bonuses or penalties due to their size.
* Half-human elf base land speed is 30 feet.
* Immunity to *sleep* spells and similar magical effects, and a +2 racial bonus on saving throws against enchantment spells or effects.
* Low-Light Vision: A half-human elf can see twice as far as a human in starlight, moonlight, torchlight, and similar conditions of poor illumination. She retains the ability to distinguish color and detail under these conditions.
* +1 racial bonus on Listen, Search, and Spot checks.
* Weapon Proficiency: Elves receive the Martial Weapon Proficiency feats for the longsword, rapier, longbow (including composite longbow), and shortbow (including composite shortbow) as bonus feats. _This replaces the half-elf racial bonus on Diplomacy and Gather Information checks._
* Elven Blood: For all effects related to race, a half-human elf is considered an elf.
* Favored Class: Wizard. _Half-human elves lack some of the flexibility of half-elves who are raised by humans._

## Definitions

### Race (noun)

1. A group of people identified as distinct from other groups because of supposed physical or genetic traits shared by the group.
2. A group of people united or classified together on the basis of common history, nationality, or geographic distribution: the Celtic race.
