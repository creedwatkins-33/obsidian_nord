# InlineField

A key–value pair inside running text, split into a Frost-tinted key and a red-tinted value.

## Use
- Markup: `span.nd-field` holding `span.nd-field-key` then `span.nd-field-value`, with no space between them.
- Mono at 0.875em. Key: `dataview-key` on `dataview-key-background` (nord9 at 30%), left corners `radius-s`, `size-4-1` padding. Value: `dataview-value` on `dataview-value-background` (nord11 at 30%), right corners `radius-s`.
- Both halves use `text-faint`: nord4 in dark, nord0 in light.

## Contrast
- Key 5.65:1 and value 6.75:1 in dark; 9.60:1 and 8.61:1 in light.

## Don't
- Don't use the field for status badges or buttons. It shows metadata that is written into the note.

Hand-written from `theme.css` (`--dataview-*`, `.dataview.inline-field-key`, `.dataview.inline-field-value`).
