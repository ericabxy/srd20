---
title: The Solar Regions
---

## Backgrounds 

{% assign backgrounds = site.backgrounds | where: "campaign", "solar_regions" %}

<table>
  <caption id="table-racial-characteristics">Table: Racial Characteristics</caption>
    <tr>
      <th>Background</th>
      <th>Size and Type</th>
      <th>Level Adj.</th>
      <th>Ability Adjustments</th>
      <th>Nat. Psionic</th>
      <th>Favored Class</th>
    </tr>
{% for race in backgrounds %}
    <tr>
      <td>{{ race.title }}</td>
      <td>{{ race.size_and_type }}</td>
      <td>+{{ race.level_adjustment }}</td>
      <td>
  {% for ability in race.abilities %}
    {{ ability }}{% unless forloop.last %}, {% endunless %}
  {% endfor %}
      </td>
      <td>{{ race.naturally_psionic }}</td>
      <td>{{ race.favored_class }}</td>
    </tr>
{% endfor %}
</table>
