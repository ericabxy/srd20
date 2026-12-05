---
layout:     page
title:      Training
permalink:  /Docs/Training
published:  false
---

While a character's [_background_](/Backgrounds) represents their biological and cultural traits, their _training_ represents their areas of expertise and growth in certain disciplines. The Srd20 Project uses the word "training" interchangeably with "class" and both words refer to the same set of game mechanics.

## Fundamental Classes

The [fighter](ClassesI#fighter) class, the [cleric](ClassesI#cleric) class, and the [rogue](ClassesII#rogue) class are considered fundamental to any culture or race. They're also fundamental to the makeup of an effective adventuring party. A genre or setting may necessitate a narrowing or modification to the list of available classes, but those three should always be available in some form or another.

The [wizard](ClassesII#wizard) class is a less fundamental, yet still fairly basic archetype for adventuring. It may overlap with the cleric in many ways (except for the capacity to heal), but it does represent a different kind of training which will be discussed in the "foundation" documents below.

* Fighter Foundation
* Cleric Foundation
* Rogue Foundation
* Wizard Foundation

## All Training

<p>
  {% for doc in site.training %}
    <a href='{{ doc.url }}'>{{ doc.title }}</a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
