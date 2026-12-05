---
layout:     page
title:      Backgrounds
permalink:  /Docs/Backgrounds
published:  false
---

The Srd20 Project refers to the collection of physical characteristics, genetic markers, cultural norms, etc. of a character as their "background". This definition includes the traditional SRD races, and the terms "race" and "background" are treated as broadly interchangeable.

## Why "Background"?

The word "race" in the SRD usually refers to a mix of genetic and cultural characteristics. For example the [half-human elf](Half-humanElf) is genetically identical to a [half-elf](Races#half-elves) but culturally closer to an elf than a human.

## Definitions

### Race (noun)

1. A group of people identified as distinct from other groups because of supposed physical or genetic traits shared by the group.
2. A group of people united or classified together on the basis of common history, nationality, or geographic distribution: the Celtic race.

## Peoples of the World Mill

The [World Mill](WorldMill) is home to thousands of unique peoples and cultures, but the following seven racial backgrounds are a representative portion of the kind of characters you can play in any World Mill sub-setting.

__[Blues](Blue)__ are a small goblinoid species who migrated from the Oort Cloud half a millennium ago and have since integrated into the greater goblinoid population.

__[Dromites](Dromite):__ are a variety of small insectoid-humanoids genetically adapted to the thin air and weak gravity of the World Mill's smaller moons.

__[Duergar](Duergar):__

The __[Elan](Elan)__ are a variety of humanoids possessing an uncanny and ethereal beauty and psionic augmentation.

__[Half-giants](Half-giant)__ are thought to be descendants of an ancient race of titanic proportions responsible for breathing life into much of the World Mill's archaic mysteries. 

__[Maenad](Maenad):__

__[Xeph](Xeph):__

## [The People of Atys](PeopleOfAtys)

## All Backgrounds

<p>
{% for doc in site.backgrounds %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>
