# Embed

A note embedded in another note, marked by a 6px double rule in the accent on its left.

## Use
- Markup: `div.nd-embed` holding a `div.nd-embed-title` (the embedded note's name) and its content.
- Rule: `embed-border-left` (6px double) in `accent`. Title: `color-yellow` at `tab-font-weight` (500). The embed sits in body text, set in Verdana, which has no Medium, so the title renders at Verdana Regular and stands apart by color, not weight.
- Content keeps every other NORD style: links, tags, code, headings.

## Contrast
- The title is nord13: 8.00:1 on the dark ground, 1.56:1 on white. Kept from the source; in the light theme the rule, not the title color, carries the grouping.
- Light high contrast: the title uses `color-yellow`, which becomes `nord13-hc` at 9.48:1.

## Don't
- Don't reuse the double rule for callouts, quotes or cards. It means "this is another note" and nothing else.

Hand-written from `theme.css` (`--embed-border-left`, `.markdown-embed-title`).
