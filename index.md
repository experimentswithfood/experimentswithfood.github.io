---
layout: default
title: Recipes
---

{% assign recipes = site.pages | where_exp: "p", "p.path contains 'recipes/'" | sort: "title" %}
{% assign all_tags = recipes | map: "tags" | join: "," | split: "," | uniq | sort %}

## By tag

{% for tag in all_tags %}{% if tag != "" %}
### {{ tag }}
{% for r in recipes %}{% if r.tags contains tag %}
- [{{ r.title }}]({{ r.url | relative_url }}){% if r.time %} · {{ r.time }}{% endif %}
{% endif %}{% endfor %}
{% endif %}{% endfor %}
