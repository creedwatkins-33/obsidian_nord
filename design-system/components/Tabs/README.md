# Tabs

Tabs on the sidebar ground, set in Seravek Medium: the active tab sits on the page color, in Frost, or in red when its pane has the keyboard.

## Use
- Markup: `div.nd-tabs[role=tablist]` holding `div.nd-tab[role=tab]`, each with a `span.nd-tab-title` and a close glyph `span.nd-tab-close`.
- Strip: `background-secondary`. Tab: `tab` type style (Seravek 13px, `tab-font-weight` 500), `text-muted`, top corners `radius-m`.
- Active tab of a pane without focus: `is-active`, `tab-text-color-focused-active` (nord9) on `background-primary`.
- Active tab of the focused pane: `is-current`, `tab-text-color-focused-active-current` (nord11) on `background-primary`. Only one tab on screen is `is-current`.
- Close glyph hover: `icon-color-hover`.
- Long titles truncate with an ellipsis.

## Contrast
- Red on the dark page ground is 3.05:1 and Frost 4.64:1. On white, red is 4.09:1 and Frost 2.69:1.
- Light high contrast: both active states are 9.49:1 on the page.

## Don't
- Don't mark more than one tab red. Red means "your keyboard is here".

Hand-written from `theme.css` (`--tab-font-weight`, `--tab-text-color-focused-active`, `--tab-text-color-focused-active-current`).
