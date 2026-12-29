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
  <strong>Outsider:</strong>
{% for doc in site.data.creatures.outsider %}
  <a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %}, {% else %}.{% endunless %}
{% endfor %}
<p>
