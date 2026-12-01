# Emphasis

Bold and italic are colored as well as weighted, and highlights, selection and the cursor line are tinted, so emphasis reads at a glance in a long note.

## Use
- Bold: `nd-strong`, weight `bold-weight` (700, Seravek Bold) in `bold-color`: yellow in dark, green in light.
- Italic: `nd-em`, in `italic-color`, which always matches `bold-color`. Italic keeps the body weight.
- Highlight (`==text==`, search matches): `nd-mark`, `text-highlight-fg` (nord0) on `text-highlight-bg`, frost in dark and yellow in light. A link inside a highlight turns `color-red` at `bold-weight` so it stays visible on the yellow.
- Selection: `text-selection`, red at 60%. Jump target: `flashing-background`, red at 30%. Cursor line: `cursor-line-background`, red at 20% in dark and 10% in light.

## Don't
- Don't color bold text a third way; it is `bold-color` or nothing.
- Light-theme bold is green on white at 2.04:1. Weight still carries the emphasis, but don't rely on the color alone to say anything.
- The red tints say "here" (selection, cursor, jump). Don't use them for errors; an error uses `error` and the word "error".

Hand-written from `theme.css` (`--bold-color`, `--italic-color`, `--text-highlight-*`, `--text-selection`, `--flashing-background`, `--cursor-line-background`).
