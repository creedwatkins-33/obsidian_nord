# Calendar

A month grid for daily notes: week numbers and today in yellow (orange in light), with a red hover on a Polar Night cell.

## Use
- Markup: `div.nd-cal` (an 8-column grid) with a row of `span.nd-cal-head`, then per week a `span.nd-cal-week` and seven `span.nd-cal-day`.
- Week numbers: `calendar-week`. Today: `is-today`, `calendar-today` at `bold-weight`. Days outside the month: `is-other`, in `checklist-done-color`, the system's faded text: 3.50:1 on the dark sidebar; Light high contrast drops the fade (7.49:1).
- Hover (`is-hover` or `:hover`): `calendar-hover` text on `calendar-background-hover`.
- Month title: `ui-large`, the year in `accent`, as the theme's screenshots show it.
- Digits are tabular so the columns line up.

## Contrast
- Dark: week numbers and today are 8.00:1. Light: orange is 2.84:1 on white, which fails; kept from the source.
- Light high contrast: week numbers and today are `nord12-hc` at 9.59:1; hover text is 7.02:1 on its ground.

Hand-written from `theme.css` (`--calendar-*`, `.calendar .week-num`, `.calendar .today`, `.calendar .day:hover`).
