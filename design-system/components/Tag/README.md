# Tag

A #tag is a soft pill in Frost on a Polar Night ground (dark) or slate on Snow Storm (light), underlined on hover.

## Use
- Markup: an `a` or `span` with `nd-tag`; the text includes the `#`.
- Padding `tag-padding-y` × `tag-padding-x` (0.2em × 0.5em), corners `tag-radius` (0.5em), text `tag-color` on `tag-background`.
- Hover: text `text-accent`, ground `tag-background-hover`, and an underline.

## Contrast
- Dark: nord7 on nord2 is 4.14:1, just under 4.5:1. Light: nord3 on nord5 is 6.06:1.
- On hover the orange text falls to 3.54:1 on nord1 (dark) and 2.11:1 on nord4 (light). Kept from the source; the underline carries the state.
- Light high contrast: text `nord2` 7.09:1 on `tag-background`; hover text `nord12-hc` 7.10:1 on `tag-background-hover`.

## Don't
- Don't color tags by meaning; every tag looks the same.
- Don't use a tag as a button.

Hand-written from `theme.css` (`--tag-*`, `.cm-hashtag-begin:hover`).
