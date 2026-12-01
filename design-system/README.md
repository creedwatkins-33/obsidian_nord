NORD is an arctic, north-bluish system for tools people read in for hours: editors, terminals, notes. It is built on Nord's sixteen dimmed pastel colors, split into four named palettes, and on the way the Obsidian Nord theme spends those colors on a real interface. The style is flat, minimal and uncluttered. Ground shade does the separating, color carries meaning, and nothing is decorated for its own sake.

The system is dark-first. Dark is the primary theme and the one every token falls back to. Light is the theme's own light mapping, kept exactly as the source has it. Light high contrast is NORD's addition: the same light surfaces with every hue darkened until it is comfortable to read.

## Voice

- Name the palettes in title case: "Polar Night", "Snow Storm", "Frost", "Aurora". Name single colors in lowercase with their number: `nord0` to `nord15`. Never renumber or rename them; the numbering keeps Nord compatible with terminal color schemes.
- Describe color by role, not by mood: "nord8 is used for functions", "nord11 marks errors". Nord's own docs use this register: "used for comments, invisibles, indent- and wrap guide marker".
- Interface copy is short, plain and in sentence case: "Graph view", "2 backlinks", "114 words". File names stay as the user wrote them (`backpressure_flow_control`). Tags are lowercase (`#rdma`).
- No emoji in interface copy, and no exclamation marks. Nord's changelog marks each entry with a single `❯` glyph; that is the one ornament the brand uses in text.

## Color

### The four palettes

| Palette | Tokens | What it is for |
| --- | --- | --- |
| Polar Night | `nord0` `nord1` `nord2` `nord3` | Dark grounds, raised panels and borders; text in the light theme. `nord3` is for comments, guides and disabled things. |
| Snow Storm | `nord4` `nord5` `nord6` | Text in the dark theme; panels and borders in the light theme. |
| Frost | `nord7` `nord8` `nord9` `nord10` | The cool working colors: code, tags, checkboxes, and every "active" or "focused" state. `nord8` is Nord's own accent. |
| Aurora | `nord11` `nord12` `nord13` `nord14` `nord15` | Meaning and hierarchy: the heading ladder, links, emphasis, status. Red is also the interaction accent. |

`light3` (#ffffff) is the one color outside the sixteen. The Obsidian theme adds it as the light page ground.

### How the themes spend them

| Role | Token | Dark | Light | Light high contrast |
| --- | --- | --- | --- | --- |
| Page | `background-primary` | nord0 | light3 | light3 |
| Sidebars, tab strips | `background-secondary` | nord1 | nord6 | nord6 |
| Raised panels | `background-secondary-alt` | nord2 | nord5 | nord5 |
| Borders | `background-modifier-border` | nord2 | nord5 | nord3-hc-line |
| Body text | `text-normal` | nord6 | nord2 | nord2 |
| Secondary text | `text-muted` | nord5 | nord1 | nord1 |
| Metadata | `text-faint` | nord4 | nord0 | nord0 |
| Links | `text-accent` | nord12 | nord12 | nord12-hc |
| Code | `code-normal` on `code-background` | nord8 on nord1 | nord8 on nord6 | nord8-hc on nord6 |
| Interaction accent | `accent` | ≈ nord11 | ≈ nord11 | nord11-hc |

- Put text on grounds from the same theme column only. `text-normal`, `text-muted` and `text-faint` are at least 6.39:1 on every surface in every theme.
- Use the surfaces as steps: page, then `background-secondary` for chrome, then `background-secondary-alt` for anything raised above that. Don't invent a fourth step.
- In the light theme `text-faint` is nord0, the darkest color, so it is stronger than `text-normal` there. Use it for the same jobs as in dark (metadata, Dataview fields), not for de-emphasis.
- Use Frost for "where you are": `nav-item-color-active`, `tab-text-color-focused-active`, `icon-color-focused`, `text-accent-hover`.
- Use red for "what you are touching": `icon-color-hover`, `nav-item-color-hover`, `calendar-hover`, `tab-text-color-focused-active-current`, `titlebar-text-color-focused`, selection and the cursor line.
- Nord's palette docs reserve nord11 for errors and name nord8 as the accent. The theme NORD is drawn from uses nord11 as the accent instead, and NORD keeps that. So `error` and `accent` share a hue: whenever red means an error, say "error" in words or with an icon.
- Use the status aliases for status: `error` (nord11), `warning` (nord13), `success` (nord14). Success and error differ by only 2.01:1 in lightness, so never tell them apart by color alone.
- Obsidian's named colors (`color-red` … `color-purple`) are for callouts and color-coded groups. They map straight onto Aurora and Frost.

### Known contrast gaps

These pairs come from the source and are kept exactly. Each token's note gives its ratio.

| Pair | Dark | Light | Light high contrast |
| --- | --- | --- | --- |
| `text-accent` (links) on the page | 4.39:1 | 2.84:1 | 9.59:1 |
| `link-url` on the page | 4.41:1 | 2.83:1 | 9.47:1 |
| `code-normal` on `code-background` | 5.03:1 | 1.74:1 | 8.27:1 |
| `bold-color` on the page | 8.00:1 | 2.04:1 | 9.50:1 |
| `h2-color` … `h6-color` on the page | 4.41–8.00:1 | 1.56–2.83:1 | 4.50–9.53:1 |
| `nav-item-color-hover` on `background-secondary` | 2.46:1 | 3.55:1 | 8.23:1 |
| `checkbox-color` (a control border) on the page | 5.99:1 | 2.69:1 | 4.03:1 |
| `tag-color` on `tag-background` | 4.14:1 | 6.06:1 | 7.09:1 |

The dark theme is close to AA throughout. The light theme is not: most Aurora and Frost text falls between 1.5:1 and 2.9:1 on white. Where people must read a light interface, use Light high contrast. In plain Light, set anything people must read in `text-normal`, `text-muted` or `text-faint`, and keep Aurora and Frost text to headings, marks and fills.

### Light high contrast

- Build it on Light's surfaces: `light3` page, `nord6` sidebars, `nord5` raised panels. Only text, marks and borders change.
- Every Aurora and Frost hue gets a deep twin, `nord7-hc` … `nord15-hc`, darkened in OKLCH with its hue kept, to at least 7:1 on white, nord6, nord5 and nord4. Use these for body-size text: links, code, bold, tags on hover, navigation, tabs, calendar marks, status.
- Headings h1–h4 (24px and up) use the lighter `nord11-hc-large`, `nord13-hc-large`, `nord14-hc-large` and `nord15-hc-large`, at 4.5:1 on white, so the ladder still reads as red, yellow, green and purple. h5 and h6 are smaller, so they take `nord7-hc` and `nord9-hc`.
- Separate panes with `background-modifier-border` (`nord3-hc-line`, 3.47:1 on white, 3.01:1 on nord6), not by shade alone. Graph edges use the same gray.
- Selection and jump-target tints drop from red at 60% and 30% to 17%, and the cursor line stays at 10%, so `text-normal` keeps 7:1 on all three.
- The checkbox outline is nord10 (4.03:1); tag text is nord2 (7.09:1 on `tag-background`); done tasks are nord3 (7.38:1).
- Highlights sit on `nord13-hc-tint`, a paler yellow, so both `text-highlight-fg` (9.25:1) and a red link inside a highlight (7.03:1) clear 7:1.
- Use the `-hc` primitives only through the Light high contrast theme. In Dark and Light, keep to the sixteen.
- Mermaid tokens keep their Light values; diagram text sits on Mermaid's own fills, which NORD does not control.

## Typography

- Four faces, one job each:
  - Work Sans (`work-sans`) for headings.
  - Verdana (`verdana`) for body text: note copy and bold (`body`, `strong`), and everything that sits in it, such as tables, embeds, task lists, links and tags.
  - Seravek (`seravek`) for the app's own labels: tabs, the file tree, the calendar, menus and the status bar (`ui-large`, `ui-medium`, `ui-small`, `ui-smaller`, `tab`).
  - Menlo (`menlo`) for code.
- Body and labels differ on purpose. Verdana's wide, open letters are comfortable for reading notes at length. Seravek is narrower, so long file names and tab titles fit before they truncate.
- NORD is made for macOS. Each stack carries backups in case it ever runs on Windows or Linux:
  - `verdana`: `Verdana, "DejaVu Sans", "Noto Sans", "Open Sans", sans-serif`. Verdana ships with macOS and Windows; DejaVu Sans is the closest wide match on Linux, then Noto Sans; Open Sans stays last as the catch-all.
  - `seravek`: `Seravek, "Segoe UI", Ubuntu, Cantarell, "Noto Sans", "Open Sans", sans-serif`. Segoe UI covers Windows; Ubuntu, Cantarell and Noto Sans cover Linux; Open Sans, loaded from Google Fonts, stays last as the catch-all.
  - `work-sans`: `"Work Sans", "Avenir Next", "Segoe UI", "Noto Sans", sans-serif`. Avenir Next is the Mac backup if Work Sans fails to load; Segoe UI covers Windows; Noto Sans covers Linux.
  - `menlo`: `Menlo, Consolas, "DejaVu Sans Mono", "Liberation Mono", monospace`. Consolas covers Windows; DejaVu Sans Mono and Liberation Mono cover Linux.
- Style text only through these four family tokens. Never write a font name into a component's CSS, so a change to a stack reaches everything.
- Seravek is a macOS face. Apple lists it among the "Document-support fonts", which apps get when they ask for it by name, as a CSS font stack does; it does not appear in font menus. Avenir Next ships with macOS as an ordinary installed or downloadable family, Regular through Heavy, so a heading falling back to it gets Avenir Next Medium at 500.
- Load Work Sans (500) and Open Sans (400, 500 and 700, with italics at 400 and 700) from Google Fonts. Verdana and Menlo ship with macOS as ordinary installed fonts.
- Seravek on macOS has five weights, each with an italic: ExtraLight, Light, Regular, Medium and Bold. Verdana on macOS has two, Regular and Bold, each with an italic. Neither has a Semibold, so NORD uses no 600: weights are 400 for text, 500 for tab and embed titles, and 700 for bold. Every one maps to a real face, so nothing is synthesized. The one gap is the embed title: it sits in Verdana, which has no Medium, so its 500 renders as Regular.
- `sans` and `mono` keep the theme's original stacks (the platform sans; Hack Nerd Font, then Source Code Pro) as a record of the source. NORD's styles don't use them.
- Body text is `body`: 16px at line height 1.5. UI text is `ui-large` 20px, `ui-medium` 15px, `ui-small` 13px and `ui-smaller` 12px, all at line height 1.3.
- Headings are Work Sans at weight 500 and step down by 0.2em: `h1` 2.2em through `h6` 1.2em. Each level has its own color, `h1-color` … `h6-color`: red, yellow, green, purple, then two Frost blues. The ladder leaves out orange so links inside headings stay visible.
- Bold is `bold-weight` (700: Verdana Bold in body text, Seravek Bold in labels) and colored `bold-color`; italic is colored `italic-color`, which always matches. Bold also sets table heads, today's date, file-type tags and `ui-large` titles.
- Tab titles are `tab-font-weight` (500, Seravek Medium): one step above the labels around them, so a strip of tabs stays light and color marks the active one. Embed titles share the token but sit in Verdana, so they render at Regular and stand apart by color.
- Code is Menlo at 0.9em of the surrounding text.

## Space, shape and borders

- Space on Obsidian's 4px grid: `size-4-1` (4px) to `size-4-18` (72px), with 2px half-steps (`size-2-1` … `size-2-3`). Pad inline pills in em so they scale with the text: tags `tag-padding-y` × `tag-padding-x`, inline code `code-padding-y` × `code-padding-x`.
- Keep shapes nearly square. Inline code, Dataview fields and code blocks take `radius-s` (4px); tags take `tag-radius` (0.5em); tab tops take `radius-m`; file-tree rows and checkboxes take none (`checkbox-radius` 0).
- Keep it flat. There are no elevation shadows and no gradients. The only box-shadows are two rings: `checkbox-checked-ring` and `focus-ring`.
- Separate with ground shade first and 1px lines second: `border-hairline` in `background-secondary` for table cells, `border-table-head` (2px) under a table head. The one decorative border is the embed's `embed-border-left`, a 6px double rule in `accent`; don't reuse it for anything else.
- Tables are striped (`table-row-odd-background`, `table-row-even-background`). In the dark theme the head is darker than the page.

## States

| State | Treatment |
| --- | --- |
| Hover | Text or icon turns nord11 (`icon-color-hover`, `nav-item-color-hover`, `calendar-hover`); links turn Frost (`text-accent-hover`); tags underline. |
| Active, focused | Frost: `nav-item-color-active`, `tab-text-color-focused-active`, `icon-color-focused` (nord9 dark, nord10 light). |
| Current | The active tab of the focused pane is red (`tab-text-color-focused-active-current`). Only one thing on screen is current. |
| Keyboard focus | `focus-ring`: a 2px gap in the page color, then 2px of the focused Frost. 4.64:1 on the dark ground, 4.03:1 on white. |
| Selected text | `text-selection`, red at 60%. |
| Cursor line | `cursor-line-background`, red at 20% (dark) or 10% (light). |
| Jump target | `flashing-background`, red at 30%. |
| Done | `checklist-done-color` (text at 50% or 40%) and a strike-through. |
| Highlight | `text-highlight-fg` on `text-highlight-bg`: frost in dark, yellow in light. |

## Diagrams and data

- Graphs: notes `graph-node`, tags `graph-node-tag`, attachments `graph-node-attachment`, edges `graph-line`. No other node colors.
- Mermaid: `mermaid-note`, `mermaid-loopline`, `mermaid-exclude`, `mermaid-seqnum`; loop text and entity labels in nord11.
- Calendars: week numbers `calendar-week`, today `calendar-today`, hover `calendar-hover` on `calendar-background-hover`.
- Metadata fields: `dataview-key` on `dataview-key-background`, `dataview-value` on `dataview-value-background`.
- For a categorical chart, take series colors in this order: nord8, nord14, nord13, nord15, nord12, nord10, and keep nord11 for whatever is wrong. Label series directly, because several of these sit close in lightness.
- Use tabular figures wherever digits line up.

## Iconography and marks

- NORD has no icon set of its own; the theme's screenshots show Obsidian's own stroke icons. NORD only recolors them: `icon-color-hover` under the pointer, `icon-color-focused` when on.
- Write the external-link mark and the close mark as glyphs (↗, ×) or as icons from the host's set, never as emoji.
- No logo is part of this system. Nord's logo lives in Nord's separate assets repository and was not copied. Set the name NORD in plain type in `work-sans`.

## Intentional additions

These are NORD's own, not the theme's. Each is drawn from the sources' documented roles.

- `focus-ring`: the theme leaves keyboard focus to the host. NORD draws it in the theme's own focused hue.
- `error`, `warning`, `success`: aliases for Nord's documented roles of nord11, nord13 and nord14.
- Heading line height 1.3, which is Obsidian's `--line-height-tight`; the source sets sizes but no line height.
- The component previews' paddings and sizes where the source sets none (checkbox size, tab width, calendar cells). These are hand-written renditions, not exports.
- The categorical chart order above.
- The Light high contrast theme and its fifteen `-hc` primitives.
- Menlo's fallback is the platform monospace, so code never falls back to a proportional face.

## Not synced

- Nord's color swatch files (`.ase`, `.aco`, `.clr`, `.gpa`, `.gpl`, `.mtl`) and its Less, Sass and Stylus sources. They hold the same sixteen values as the tokens.
- Nord's logo and artwork. The readme links to them in a separate assets repository, which is not one of these repositories.
- Font files. Work Sans and Open Sans load from Google Fonts; Seravek, Avenir Next and Menlo are macOS system faces, and Verdana a macOS and Windows one; none can be redistributed. The theme's original Hack Nerd Font and Source Code Pro are named in `mono` but not shipped.
- Legacy-only variables from `obsidian.css` (Obsidian before 0.16) that `theme.css` replaced, for example `--text-title-h*`, `--vim-cursor` and the old light table head `hsl(218, 27%, 48%)`. Heading sizes are the one thing taken from that file.
- The theme's screenshots predate a heading-color change (h2 orange → yellow, and so on); the tokens follow the current code.
- No component library exists in the source; the components here are static renditions of the theme's element styles. Mermaid diagrams have tokens but no preview.
