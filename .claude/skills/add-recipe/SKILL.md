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
   - `title`, `tags` (lowercase, e.g. `[stir-fry, peanuts]`; tags are the only categories), `servings` (number), `date` (today, `YYYY-MM-DD`; the home page lists recipes newest first and skips any recipe without a date).
   - `prep_time` (chopping and other prep) and `cook_time` (heat on) are separate fields. Include each only if given, never guess, and ask if the user gives one lump figure (e.g. "10-15 mins after chopping" is `cook_time` only, so ask for the prep time).
   - `calories` and `protein` as plain numbers (kcal and grams) for the whole recipe, if nutrition was asked for. The site adds the units, so don't write them in the field.
   - `image`: only if the user supplies a photo (see Photo below); otherwise leave it blank and the recipe shows without a picture.
   - `source`: leave blank unless the recipe is someone else's.
6. **Nutrition (only when asked, or the user gave quantities).**
   - Quantities are usually missing. Assume sensible amounts, round the result, and put a table of assumptions in `## Notes` (ingredient, assumed amount, kcal, protein) with the totals.
   - Say plainly it's an estimate and name the biggest swing items (oil, nuts, cheese, rice and the like), with how much each extra unit adds.
   - Ask for or suggest weighing those items next time, and update the numbers when the user gives real amounts.
7. **Photo (only when the user gives one).** See below.
8. **Show the user the result** and list your calls: spelling fixes, assumed quantities, anything left out.

## Photo

Boxes and recipe pages show the photo as a 16:10 landscape picture, so prepare it that way.

1. Copy the user's file to a scratch directory (e.g. `/tmp/<recipe>-img/`) and work on the copy. Never edit, move or delete the original, and never keep its file name: phone and WhatsApp names carry dates.
2. Look at it first (Read the image) and pick the most appetising part. Then, with the macOS `sips` tool:
   - `sips --resampleWidth 1200 in.jpeg --out w.jpg`
   - `sips --cropToHeightWidth 750 1200 --cropOffset <y> 0 -s format jpeg -s formatOptions 80 w.jpg --out out.jpg`, where `<y>` is how far down the resized image the crop starts (use 0 if the resized image is already only 750 tall). Result: 1200x750, roughly 150-250 KB.
3. Look at the result. If the crop misses the food, redo it with a different `<y>`. Don't change colours or add filters.
4. Privacy check: the saved file must carry no GPS, device make or model, or timestamp. A tiny Exif block with only orientation is fine. Anything more, strip it before saving.
5. Save it as `assets/images/recipes/<recipe-file-name>.jpg` (same name as the recipe's `.md`) and set `image: /assets/images/recipes/<recipe-file-name>.jpg` in the front matter.

## Committing

- Commit and push only when the user says to.
- This repo is deliberately anonymous. Check `git config user.email` is `recipes@experimentswithfood.invalid` and `user.name` is `experimentswithfood`. Never change them, and never put the user's name, email or GitHub handle in a recipe, commit message or file.
- Jekyll isn't installed locally, so verify after pushing: wait for `gh api repos/experimentswithfood/experimentswithfood.github.io/pages/builds/latest --jq .status` to read `built`, then fetch `https://experimentswithfood.github.io/recipes/<name>.html` and confirm the title, pills and photo show, and that the recipe's box appears on the home page (newest first). Also fetch the image URL and confirm it returns 200.
