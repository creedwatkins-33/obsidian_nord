# FileTree

The sidebar file list: muted rows that turn red under the pointer and Frost when open, with a small tag for non-note files.

## Use
- Markup: `nav.nd-tree` (ground `background-secondary`) holding `div.nd-tree-folder` and `div.nd-tree-item` rows. Text is `ui-small` (13px).
- Rows: `text-muted`, indented `size-4-6`, padded `size-2-2` top and bottom. Hover (`is-hover` or `:hover`): `nav-item-color-hover`. Open file (`is-active`): `nav-item-color-active` on `background-primary-alt`.
- File-type tag: `span.nd-file-tag` after the name, uppercase 10px at `bold-weight`, in `nav-file-tag` (yellow at 90% in dark, orange at 90% in light).
- Rows are square-edged; the legacy stylesheet sets their radius to 0.

## Contrast
- Dark: the red hover is 2.46:1 and the Frost active row 3.74:1 on `background-secondary`; the yellow file tag 5.56:1.
- Light: the active row is 2.34:1 and the orange tag 2.24:1.
- These states fail 4.5:1 at 13px. Kept from the source; the active row's ground change carries the state as well as the color.
- Light high contrast: hover `nord11-hc`, active `nord9-hc` and file tags `nord12-hc` are all above 8.2:1 on `background-secondary`.

## Don't
- Don't use red for the open file. Red means hover here, and Frost means where you are.

Hand-written from `theme.css` (`--nav-item-color-*`, `--nav-file-tag`) and the legacy `obsidian.css` (active row ground).
