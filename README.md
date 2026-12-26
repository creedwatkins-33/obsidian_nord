# NORD for Obsidian

The NORD design system as an Obsidian theme, with a dark theme and a light theme. NORD is built on [Nord](https://github.com/arcticicestudio/nord)'s sixteen colors and was first drawn from the Obsidian Nord theme by Eric Davis, which this repository held before.

| Dark | Light |
| --- | --- |
| ![Dark](screenshots/dark.png) | ![Light](screenshots/light.png) |

These screenshots are renders of a sample note against Obsidian 1.16's own stylesheet on Linux, so the fonts shown are fallbacks. On a Mac the theme uses Helvetica Neue, Tahoma, Avenir Next and Monaco.

## Install

Copy `theme.css` and `manifest.json` into `<vault>/.obsidian/themes/NORD/`, then choose **NORD** under Settings → Appearance → Themes. Obsidian's Base color scheme setting switches between dark and light.

## Fonts

There are four role fonts, set at the top of `theme.css`:

| Role | Variable | Stack |
| --- | --- | --- |
| Interface and tabs | `--font-interface-theme` | Helvetica Neue, Helvetica, Arial |
| Headings and inline title | `--font-heading-theme` | Tahoma, then Verdana (iOS has no Tahoma) |
| Note text | `--font-text-theme` | Avenir Next, Avenir, Helvetica Neue |
| Code and Dataview fields | `--font-monospace-theme` | Monaco, then Menlo |

Headings are set at 700, body bold at 600 and tab titles at 500. With the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin you can change the four stacks without editing the file. Obsidian's own font settings still take precedence over all four.

## How the file is laid out

1. **Fonts**: the four stacks.
2. **Tokens**: NORD's palette and both themes' semantic colors. This block is generated from NORD's `tokens.json`; don't edit it by hand.
3. **Map**: Obsidian's own variables (`--link-color`, `--checkbox-marker-color`, `--embed-border-start`, `--nav-indentation-guide-color`, `--table-row-alt-background` and so on) pointed at NORD tokens.
4. **Type and shape**: heading sizes and weights, code size, tag and checkbox radii.
5. **Selectors**, used only where Obsidian has no variable: highlights, the cursor line, raw URLs, the table head rule, Mermaid, the Calendar plugin and Dataview fields.

When NORD's tokens change, re-sync the token block:

```sh
python3 tools/sync_tokens.py path/to/nord-design-system/tokens.json theme.css
```

## Contrast

All text that is set at body size or smaller reads at 4.5:1 or better on its own ground in both themes, which meets WCAG AA. Headings are WCAG large text and read at 3:1 or better. The theme departs from Obsidian's defaults in three places to keep this:

- Unresolved links stay at full strength (Obsidian dims them to 70%) and are marked with a dotted underline instead.
- In dark, callout titles in red, orange, blue and purple use NORD's `-lift` twins.
- Filled buttons and toggles use `nord11-ink`, so white text on them reads at 6.1:1.

## License

MIT. See [LICENSE](LICENSE).
