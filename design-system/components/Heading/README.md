# Heading

Six heading levels, each in its own Nord color: red, yellow, green, purple, then two Frost blues.

## Use
- Mark up real `h1`–`h6` elements with `nd-h` plus `nd-h1` … `nd-h6`, or apply the type styles `h1` … `h6` and the matching `h1-color` … `h6-color` token.
- Weight is 500 at every level and line height 1.3; the levels step down by 0.2em, from 2.2em to 1.2em of the body size.
- The note title above the body uses `inline-title-color` (yellow) at h1 size: `nd-inline-title`.
- The ladder leaves out orange on purpose, so a link inside a heading (orange, `text-accent`) stays visible against every level.

## The ladder
| Level | Token | Color | Dark ground | White ground |
| --- | --- | --- | --- | --- |
| h1 | `h1-color` | nord11 red | 3.05:1 | 4.09:1 |
| h2 | `h2-color` | nord13 yellow | 8.00:1 | 1.56:1 |
| h3 | `h3-color` | nord14 green | 6.13:1 | 2.04:1 |
| h4 | `h4-color` | nord15 purple | 4.41:1 | 2.83:1 |
| h5 | `h5-color` | nord7 frost | 5.99:1 | 2.08:1 |
| h6 | `h6-color` | nord9 frost | 4.64:1 | 2.69:1 |

Light high contrast: h1–h4 use the `-hc-large` hues at 4.5:1 on white; h5 and h6 use `nord7-hc` and `nord9-hc` at 9.5:1.

## Don't
- Don't skip levels to get a color; the color follows the level.
- Don't use the ladder colors for body text; they are for headings only.
- Don't bring orange back into the ladder; it would hide links in headings.
- In the light theme h2–h6 fall below 3:1 on white. That is the source's choice and is kept; where legibility matters more than the ladder, set light-theme headings in `text-normal`.

Hand-written from `theme.css` (`--h1-color` … `--h6-color`, reordered in commit b9680d7 so links in headings show) and the heading sizes in the legacy `obsidian.css`.
