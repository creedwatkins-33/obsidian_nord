# Table

A zebra-striped table with a heavier head rule and 1px cell borders in the sidebar color.

## Use
- Markup: `table.nd-table` with `thead` and `tbody`. Right-align numbers with `nd-num` (tabular figures).
- Head: `table-header-background`, weight `bold-weight`, a `border-table-head` (2px) rule in `background-modifier-border` underneath.
- Body rows alternate `table-row-odd-background` and `table-row-even-background`; a hovered row turns `table-row-background-hover`, a hovered head cell `table-header-background-hover`.
- Cells: `border-hairline` (1px) in `background-secondary` on the outer edge, the sides and the bottom.
- In the dark theme the head is darker than the page (#22272f) and the rows step lighter (hsl 20% then 24%).

## Contrast
- `text-normal` is at least 9.91:1 on every dark row and 7.71:1 on every light row.
- A hovered row holds 6.40:1 in dark but only 3.21:1 in light (nord2 on nord9). Kept from the source.
- Light high contrast: hover rows turn nord5, so `text-normal` holds 7.09:1.

## Don't
- Don't add a colored head; the head is darker or lighter, never tinted.
- Don't drop the stripes for borders between rows; the stripes do that work.

Hand-written from `theme.css` (`--table-*`, `table`, `thead`, `th`, `td` rules).
