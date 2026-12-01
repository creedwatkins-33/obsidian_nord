# TaskList

A checklist with square checkboxes: an open box, or a filled square inside a ring of page color when done.

## Use
- Markup: `ul.nd-tasks` of `li.nd-task`, each an `input.nd-check[type=checkbox]` then a `span.nd-task-text`. Nest a second `ul.nd-tasks` for subtasks; it indents by `size-4-6`.
- Mark a done row `is-done` and check its box. Its text turns `checklist-done-color` (text at 50% in dark, 40% in light) and is struck through.
- Box: `checkbox-border` (1px) in `checkbox-color`, corners `checkbox-radius` (0). Checked: filled with `checkbox-color` and `checkbox-checked-ring` inset. The native tick is hidden.
- Keyboard focus adds `focus-ring`.
- Give each box an accessible name (`aria-label` or a wrapping `label`).

## Contrast
- Dark: the nord7 box is 5.99:1 on the ground. Light: the nord9 box is 2.69:1 on white, under the 3:1 a control needs. Kept from the source.
- Done text is deliberately faint: 3.97:1 dark, 2.00:1 light.
- Light high contrast: done text is `nord2` at 8.63:1, so the strike-through alone marks it; the box turns nord10, 4.03:1 on white.

## Don't
- Don't round the box. Square is the one shape rule NORD sets on controls.

Hand-written from `theme.css` (`--checkbox-*`, `--checklist-done-color`, `input[type=checkbox]` rules).
