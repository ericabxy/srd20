---
layout:     page
title:      Options
permalink:  Options
nav_order:  30
---

## Skills

Skills are chosen at character creation from a limited set to define their capabilities in a scene. Its a way of subtly customizing the character's overall training. Skills can be used repeatedly and indefinitely, and your ability to use them successfully scales with character level.

<p>
{% for doc in site.skills %}
  <a href='{{ doc.url }}'>{{ doc.title }}</a>
  {% unless forloop.last %}&bull;{% endunless %}
{% endfor %}
</p>

## Features

<p>
  {% for doc in site.features %}
    <a href='{{ doc.url }}'>{{ doc.title }}</a>
    {% unless forloop.last %}&bull;{% endunless %}
  {% endfor %}
</p>
