---
title: The World Mill
---

# The World Mill

The World Mill is a cosmological process that has been churning for four-and-a-half billion years and will continue for millions of years yet. The _mill_ refers to the circular motion exhibited by its parent body and all its creations or _worlds_. What started as a swirling disc of stardust has settled over time into a whirling planar-satellite system with hundreds of habitable worlds and an explosive population of life, peoples, and cultures. 

## Top-level Map of the World Mill

Click on any of the ten major planes in the World Mill for details about its setting and inhabitants.

{% include solar-map.html %}

## The Major Worlds of the World Mill

Below is a more detailed depiction of the possibly-inhabited worlds of the World Mill. None of these are clickable yet, so to get anywhere please refer to the top-level map above.

![The Solar System - Geophysical planets](assets/960px-Układ_Słoneczny_-_Planety_geofizyczne.png)

Image Source: <a href="https://commons.wikimedia.org/wiki/File:Uk%C5%82ad_S%C5%82oneczny_-_Planety_geofizyczne.png">Agnaton</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0">CC BY-SA 4.0</a>, via Wikimedia Commons

## Potential Mythology

### Behemoth, Ziz, and Leviathan

## Backgrounds

The World Mill is home to thousands of unique peoples and cultures, but the following seven racial backgrounds are a representative portion of the kind of characters you can play in any World Mill sub-setting.

{% assign backgrounds = site.backgrounds | where: "campaign", "solar_regions" %}

<table>
  <caption id="table-racial-characteristics">Table: Racial Characteristics</caption>
    <tr>
      <th>Background</th>
      <th>Size and Type</th>
      <th>Ability Adjustments</th>
      <th>Psionics</th>
      <th>Special</th>
    </tr>
{% for race in backgrounds %}
    <tr>
      <td><a href="{{ race.title }}">{{ race.title }}</a></td>
      <td>{{ race.size_and_type }}</td>
      <td>
        {% if race.abilities %}
          {% for ability in race.abilities %}
            {{ ability | slice: 0, 6 }}{% unless forloop.last %}, {% endunless %}
          {% endfor %}
        {% else %}
          &mdash;
        {% endif %}
      </td>
      <td>+{{ race.naturally_psionic }}</td>
      <td>
        {% if race.special %}
          {{ race.special | markdownify }}
        {% else %}
          &mdash;
        {% endif %}
      </td>
    </tr>
{% endfor %}
</table>
