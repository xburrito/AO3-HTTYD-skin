# HTTYD Frost: an AO3 site skin

A dark, cold-blue site skin for [Archive of Our Own](https://archiveofourown.org) themed on *How to Train Your Dragon*: near-black backgrounds, frosted panel edges, Toothless-green hover glows, and AO3's rating, category, warning and status icons redrawn as Elder Futhark rune badges in AO3's own colour scheme.

> Unofficial fan project. Not affiliated with or endorsed by Cressida Cowell, DreamWorks, or the OTW/AO3.

## Status

Work in progress. Tested so far:

- The main skin (`skin/httyd-frost-site.css`) has been applied on a real AO3 account: colours, sidebar, footer, header and list pages work.
- Rune badges drawn with `content` and Unicode runes do show on AO3. Hover labels on the badges and the 2x2 icon layout are the newest additions and still being tuned.

## Layout

| Path | What it is |
|---|---|
| `skin/httyd-frost-site.css` | The whole site skin, including the falling-snow background. Paste into AO3 (Skins, then Create Site Skin). The snow rules are deliberately the **last** block, so they override the earlier background. Keep them last when editing. |
| `assets/animations/snow.gif` | The seamless falling-snow tile that the skin loads from this repo's raw GitHub URL. |
| `assets/animations/dragons-formation-1.gif` ... `-3.gif` | Header banner layers: a formation of three dragons flying right, one GIF per dragon so they stay light. |
| `assets/animations/dragon-solo.gif` | Header banner layer: one dragon flying either direction, with long rests between passes. |
| `assets/animations/dragon-loop.gif` | Header banner layer: a Night Fury or Light Fury doing a loop-the-loop. |
| `assets/animations/dragon-coaster.gif` | Header banner layer: a dragon on a rollercoaster path that swoops up out of the top of the header and back down. |
| `assets/animations/footer-roam-1.gif` ... `-8.gif` | Footer background layers: eight dragons that wander across the footer at different sizes, speeds and directions, each on its own timing. |
| `assets/alphabet/` | Optional extras, not used by the skin: the book's Viking alphabet as PNGs (`a`..`z`; `ij` and `uvw` share a glyph, as in the source chart). |

The header dragons are my own simplified silhouettes of the show's species, in their canon colours: Night Fury (black, green glow), Light Fury (silver-white), Deadly Nadder (blue, yellow spikes), Monstrous Nightmare (red-orange), Gronckle (brown) and Hideous Zippleback (green, two heads). Each pass picks a species, and each species flies at its own speed (Furies fastest, Gronckle slowest), so the same GIF shows different dragons over time.

## Using the skin

1. On AO3: **Dashboard, Skins, Create Site Skin**.
2. Paste the contents of `skin/httyd-frost-site.css` into the CSS box and save.
3. Click **Use** on the skin.

> The snow and dragon GIFs are external images, so AO3 will not approve this skin for **public** sharing. This is a personal skin, so that does not matter here. The snow rules must stay the last two rules in the CSS; the header dragon layers sit just above them.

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
