# Code

Inline code and code blocks set in Menlo, one Frost color (nord8) on a ground one step off the page.

## Use
- Inline: `code.nd-code`, 0.9em of the surrounding text, padding `code-padding-y` × `code-padding-x`, corners `radius-s`.
- Block: `pre.nd-pre` holding a `code`, padding `size-4-3` × `size-4-4`, line height 1.3, corners `radius-s`; long lines scroll inside the block.
- Text `code-normal`, ground `code-background` (nord1 dark, nord6 light), family `menlo` (Menlo; Consolas on Windows; DejaVu Sans Mono or Liberation Mono on Linux).
- Syntax colors, where a highlighter adds them, follow Nord's own roles: nord9 keywords and operators, nord8 functions, nord14 strings, nord15 numbers, nord7 types, nord3 comments, nord13 regular expressions and escapes, nord10 imports and @-rules.

## Contrast
- Dark: nord8 on nord1 is 5.03:1.
- Light: nord8 on nord6 is 1.74:1, which fails badly. Kept from the source. For code people must read in a light UI, use the Light high contrast theme (`nord8-hc`, 8.27:1).
- nord3 comments are 1.69:1 on nord0; Nord accepts this so comments recede.
- Light high contrast: `nord8-hc` on `code-background` is 8.27:1.

## Don't
- Don't put code on `background-primary`; it always sits on `code-background`.

Hand-written from `theme.css` (`--code-normal`, `--code-background`, `.cm-inline-code`) and the legacy `obsidian.css` (0.9em size). Syntax roles from `nord/src/nord.css`.
