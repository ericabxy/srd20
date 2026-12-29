---
title: Monsters
---

<p>
  <strong>Aberration:</strong>
{% for doc in site.data.creatures.aberration %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Animal:</strong>
{% for doc in site.data.creatures.animal %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Construct:</strong>
{% for doc in site.data.creatures.construct %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Dragon:</strong>
{% for doc in site.data.creatures.dragon %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Elemental:</strong>
{% for doc in site.data.creatures.elemental %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Fey:</strong>
{% for doc in site.data.creatures.fey %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Giant:</strong>
{% for doc in site.data.creatures.giant %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Humanoid:</strong>
{% for doc in site.data.creatures.humanoid %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Magical Beast:</strong>
{% for doc in site.data.creatures.magical-beast %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Monstrous Humanoid:</strong>
{% for doc in site.data.creatures.monstrous-humanoid %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Ooze:</strong>
{% for doc in site.data.creatures.ooze %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Outsider:</strong>
{% for doc in site.data.creatures.outsider %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Plant:</strong>
{% for doc in site.data.creatures.plant %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Undead:</strong>
{% for doc in site.data.creatures.undead %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>

<p>
  <strong>Vermin:</strong>
{% for doc in site.data.creatures.vermin %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>
