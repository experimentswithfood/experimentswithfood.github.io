---
layout: default
title: Recipes
---

## Latest recipes

{% assign recipes = site.pages | where_exp: "p", "p.path contains 'recipes/'" | where_exp: "p", "p.date" | sort: "date" | reverse %}
<ul class="recipe-list">
{% for r in recipes limit: 20 %}
  <li>
    <a class="recipe-box" href="{{ r.url | relative_url }}">
      <strong>{{ r.title }}</strong>
      {% if r.calories %}<span>{{ r.calories }} kcal</span>{% endif %}
      {% if r.protein %}<span>{{ r.protein }} g protein</span>{% endif %}
      {% if r.prep_time %}<span>Prep {{ r.prep_time }}</span>{% endif %}
      {% if r.cook_time %}<span>Cook {{ r.cook_time }}</span>{% endif %}
    </a>
  </li>
{% endfor %}
</ul>
