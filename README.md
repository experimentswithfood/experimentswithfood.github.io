# Experiments with Food

My recipes, as plain Markdown. Browse them at <https://experimentswithfood.github.io> or just read the files in [`recipes/`](recipes/).

## Adding a recipe

1. Copy `recipes/_template.md` to `recipes/<recipe-name>.md` (lowercase, hyphens).
2. Fill in the front matter and sections. Categories are just `tags` — no folders.
3. Commit and push. GitHub Pages rebuilds the site automatically and the recipe appears under each of its tags.

## Notes

- All recipes live flat in `recipes/`; the front matter (`title`, `tags`, `servings`, `time`, `source`) is what the site reads, so it can move to another static site generator later without touching the recipes.
- Credit the original author in `source` when a recipe isn't your own.
