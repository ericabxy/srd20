---
layout:     page
title:      Reference
permalink:  /Reference
---

<p>
  <center>
{% for group in site.data.grouped-srd %}
    <a href="#{{ group[0] | slugify }}">{{ group[0] }}</a>
  &bull;
{% endfor %}
{% for group in site.data.grouped-msrd %}
    <a href="#{{ group[0] | slugify }}">{{ group[0] }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
  </center>
</p>

<table>
{% for group in site.data.grouped-srd %}
  <tr>
    <th id="{{ group[0] | slugify }}">{{ group[0] }}</th>
    <td>{% for doc in group[1] %}<a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %} &bull; {% endunless %}{% endfor %}</td>
  </tr>
{% endfor %}
{% for group in site.data.grouped-msrd %}
  <tr>
    <th id="{{ group[0] | slugify }}">{{ group[0] }}</th>
    <td>{% for doc in group[1] %}<a href="{{ doc[1] }}">{{ doc[0] }}</a>{% unless forloop.last %} &bull; {% endunless %}{% endfor %}</td>
  </tr>
{% endfor %}
</table>
