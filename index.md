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
      {% if r.image %}<img class="recipe-img" src="{{ r.image | relative_url }}" alt="{{ r.title }}" loading="lazy">{% endif %}
      <div class="recipe-body">
        <strong>{{ r.title }}</strong>
        {% include meta-pills.html r=r %}
      </div>
    </a>
  </li>
{% endfor %}
</ul>
