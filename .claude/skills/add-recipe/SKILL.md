---
name: add-recipe
description: Use when the user wants to add, save or write up a new recipe in this repo, e.g. they paste a list of ingredients or rough cooking notes, or ask for calorie or protein figures for a dish.
---

# Add a recipe

Recipes are flat Markdown files in `recipes/`, one per dish, with categories as `tags` in the front matter (no folders). The site (`_layouts/recipe.html`) reads the front matter, so every field below has to be spelled exactly.

## Steps

1. **Read `recipes/_template.md`** and use it as the file's skeleton.
2. **Clean up, then confirm.** Fix spelling and obvious typos ("poined" → pointed, "corriander" → coriander). Where a word could be a typo for something else ("half life" → half a lime), state your reading and ask. Never silently guess.
3. **Name it.** If there's no title, suggest a plain descriptive one. File name is the title in lowercase with hyphens: `recipes/pointed-pepper-potato-peanut-stir-fry.md`.
4. **Method: structure what they said, never invent.** Turn rough notes into numbered steps in their order. Don't add temperatures, times, doneness cues or steps they didn't give. If an ingredient (salt, lime, oil) has no stated place in the method, ask where it goes before finishing.
5. **Front matter.**
   - `title`, `tags` (lowercase, e.g. `[vegan, stir-fry]`; tags are the only categories), `servings` (number).
   - `time`: only if given, and say what it covers (e.g. `10-15 min cooking, plus chopping`).
   - `calories` and `protein` as plain numbers (kcal and grams) for the whole recipe, if nutrition was asked for. The layout adds the "~" and units.
   - `source`: leave blank unless the recipe is someone else's.
6. **Nutrition (only when asked, or the user gave quantities).**
   - Quantities are usually missing. Assume sensible amounts, round the result, and put a table of assumptions in `## Notes` (ingredient, assumed amount, kcal, protein) with the totals.
   - Say plainly it's an estimate and name the biggest swing items (oil, nuts, cheese, rice and the like), with how much each extra unit adds.
   - Ask for or suggest weighing those items next time, and update the numbers when the user gives real amounts.
7. **Show the user the result** and list your calls: spelling fixes, assumed quantities, anything left out.

## Committing

- Commit and push only when the user says to.
- This repo is deliberately anonymous. Check `git config user.email` is `recipes@experimentswithfood.invalid` and `user.name` is `experimentswithfood`. Never change them, and never put the user's name, email or GitHub handle in a recipe, commit message or file.
- Jekyll isn't installed locally, so verify after pushing: wait for `gh api repos/experimentswithfood/experimentswithfood.github.io/pages/builds/latest --jq .status` to read `built`, then fetch `https://experimentswithfood.github.io/recipes/<name>.html` and confirm the title line and each tag section on the home page show the recipe.
