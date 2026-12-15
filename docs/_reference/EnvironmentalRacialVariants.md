---
title:  Environmental Racial Variants
---

# Environmental Racial Variants

<p>
  {% for doc in site.data.variant-backgrounds %}
    <a href='{{ doc[1] }}'>
      {{ doc[0] }}
    </a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
