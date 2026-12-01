# Link

Links are orange with no underline, turn Frost on hover, and raw URLs in the editor are purple.

## Use
- Internal and external links: `nd-link`, color `text-accent` (nord12), hover `text-accent-hover` (nord9). No text decoration in either state.
- Raw URL text in the editor: `nd-url`, color `link-url` (nord15), the same hover.
- Keyboard focus draws `focus-ring` around the link.

## Contrast
- Dark: orange is 4.39:1 on `background-primary` (just under 4.5:1); purple is 4.41:1.
- Light: orange 2.84:1 and purple 2.83:1 on white, both failing. Because there is no underline, a light-theme link is told apart by hue alone. Kept from the source; where it matters, add an underline in `text-accent`.
- Light high contrast: links `nord12-hc` 9.59:1, URLs `nord15-hc` 9.47:1, hover `nord9-hc` 9.49:1.

## Don't
- Don't underline by default in the dark theme; the theme sets `--link-decoration: none`.
- Don't use `text-accent` for anything that isn't a link; tag hover is the one other use.

Hand-written from `theme.css` (`--text-accent`, `--text-accent-hover`, `--link-url`, `--link-decoration`).
