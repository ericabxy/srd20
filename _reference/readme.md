---
title:    References
permalink:  /Ref
---

# References

{% for group in site.data.grouped-srd %}
<h2>{{ group[0] }}</h2>
<p>
  {% for doc in group[1] %}
  <a href='/{{ doc[1] }}'>{{ doc[0] }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
{% endfor %}

{% for group in site.data.grouped-msrd %}
<h2>{{ group[0] }}</h2>
<p>
  {% for doc in group[1] %}
  <a href='{{ doc[1] }}'>{{ doc[0] }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
{% endfor %}
