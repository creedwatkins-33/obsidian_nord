# Graph

Node-and-edge colors for a graph of notes: white or slate notes, red tags, green attachments, on faint Polar Night or Snow Storm edges.

## Use
- Notes: `graph-node` (white in dark, nord3 in light). Tags: `graph-node-tag` (nord11). Attachments: `graph-node-attachment` (nord14). Edges: `graph-line` at 1px.
- Size nodes by link count; color says only what kind of node it is.
- In SVG, bind fills and strokes through classes (`.node`, `.node-tag`, `.node-attachment`, `.edge`) so both themes follow.
- Mermaid diagrams use the `mermaid-*` tokens: notes `mermaid-note`, loop frames `mermaid-loopline`, Gantt exclusions `mermaid-exclude`, sequence numbers `mermaid-seqnum`, loop text and entity labels nord11.

## Contrast
- Edges are decorative and recede: 1.69:1 dark, 1.35:1 light.
- Tag and attachment nodes differ by hue (red, green) and only 2.01:1 in lightness. Where kinds must be told apart, add a legend, as here, or vary size.
- Light high contrast: edges `nord3-hc-line` at 3.47:1, attachments `nord14-hc-large` at 4.50:1.

## Don't
- Don't add node colors beyond these three.

Hand-written from `theme.css` (`--graph-*`, `--mermaid-*`).
