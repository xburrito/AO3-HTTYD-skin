# HTTYD Frost: an AO3 site skin

A dark, cold-blue site skin for [Archive of Our Own](https://archiveofourown.org) themed on *How to Train Your Dragon*: near-black backgrounds, frosted panel edges, Toothless-green hover glows, and rating badges drawn with the books' "Viking alphabet".

> Unofficial fan project. Not affiliated with or endorsed by Cressida Cowell, DreamWorks, or the OTW/AO3.

## Status

Work in progress. Tested so far:

- The main skin (`skin/httyd-frost-site.css`) has been applied on a real AO3 account: colors, sidebar, footer, header and list pages work.
- Text-based rune badges (`content` + Unicode runes) did **not** appear on AO3, so they were replaced by image badges.
- The image badges (`skin/httyd-frost-rating-images.css`) are **not yet confirmed on AO3**; they need hosted PNGs (see below).

## Layout

| Path | What it is |
|---|---|
| `skin/httyd-frost-site.css` | The site skin. Paste into AO3 (Skins, then Create Site Skin). |
| `skin/httyd-frost-rating-images.css` | Optional add-on: rating badges that use hosted PNGs. Needs the image URLs filled in. |
| `assets/ratings/` | Five coloured rating glyphs: G, T, M, E, N (General, Teen, Mature, Explicit, Not Rated). |
| `assets/alphabet/` | The full alphabet as PNGs (`a`..`z`; `ij` and `uvw` share a glyph, as in the source chart). |

## Using the skin

1. On AO3: **Dashboard, Skins, Create Site Skin**.
2. Paste the contents of `skin/httyd-frost-site.css` into the CSS box and save.
3. Click **Use** on the skin.

## Rating badges with images (optional)

AO3 cannot host images for skins, so the PNGs must live somewhere public.

1. Upload the files in `assets/ratings/` (for example to this repo, then use the **raw** file links:
   `https://raw.githubusercontent.com/<user>/<repo>/<branch>/assets/ratings/rating-g.png`).
2. In `skin/httyd-frost-rating-images.css`, replace `https://YOUR-IMAGE-HOST` with your base URL, for example:

   ```bash
   sed -i '' "s#https://YOUR-IMAGE-HOST#https://raw.githubusercontent.com/<user>/<repo>/<branch>/assets/ratings#" skin/httyd-frost-rating-images.css
   ```

3. Paste that CSS onto the end of the main skin.

Note: AO3 does not approve skins that use external images for **public** sharing. This add-on is for personal use.

## AO3 skin limits that shaped the design

Based on AO3's published rules (checked December 2026):

- Only a fixed list of CSS properties is allowed; everything else is stripped, and comments are stripped.
- One declaration per property per ruleset, so repeated properties are split into separate rulesets.
- No `@font-face` (fonts must be installed on the viewer's device) and no `animation`; `transition` is allowed.
- `var()` works in site skins only, not work skins, and not in `font-family` or `content`.
- `url()` accepts external JPG, GIF and PNG only.
- Numbers use up to two decimals and units `cm em ex in mm pc pt px %`.

## Credits

The alphabet glyphs are my own line-art redraws of the "Viking Alphabet" chart from Cressida Cowell's *How to Train Your Dragon* books. Credit the original if you share them.

No license has been chosen yet. Add one before inviting reuse.
