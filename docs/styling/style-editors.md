# Style Editors

The style editors are where you change how AIXM features look - their colours, fill patterns, line
styles, widths and point markers. This page is the complete reference: it shows how to open the
editors, then documents every control in each of the three editors, with the full range of values
each control accepts.

For the model behind these editors (geometry paths, base styles and conditions), see
[How Feature Styling Works](feature-styling.md).

## Opening an editor

1. Open **Layer Properties** for an AIXM layer.
2. Switch to the **Symbols** tab.
3. The tab shows the **symbol dashboard** - a master list of every style for that layer (each base
   style and each condition), each with a small 24-pixel thumbnail and a name.
4. Click a style in the list to **edit** it. AixmViewer opens the right editor automatically,
   **routed by the geometry kind** of that style: a point style opens the **Point** editor, a line
   style opens the **Line** editor, and a polygon style opens the **Fill** editor.
5. Change settings - a **live preview swatch** updates as you go, so you see the result before
   committing.
6. Use **Go back** to apply your changes; the edited symbol is written back into the dashboard list
   (and saved to `styles.json`).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      symbol-dashboard-list.png
save to:   docs/assets/screenshots/symbol-dashboard-list.png
scenario:  Open Layer Properties for an AIXM layer, go to the Symbols tab, and show
           the symbol dashboard list with several styles and their 24px thumbnails
           (a mix of point, line and fill entries, including a base and a couple of
           conditions).
app state: An AIXM dataset loaded; a layer selected with multiple styled paths.
capture:   The Symbols tab / dashboard list panel.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The symbol dashboard listing each style with a thumbnail](../assets/screenshots/symbol-dashboard-list.png){ width="760" }
  <figcaption>The symbol dashboard: every base style and condition, each with a thumbnail.</figcaption>
</figure>

!!! note "Names in the list"
    A base style with no conditions is named after its cleaned geometry path. A base style that has
    conditions is shown as `<path> (Base)`. Each condition is shown as
    `<path> (PropertyPath=PropertyValue)` so you can tell at a glance which attribute value it
    matches.

The three editors share the same colour controls and the same numeric limits: every width and size
control accepts a value from **0.1 to 50.0**, in steps of **0.1**.

## Fill editor (polygons)

The **Fill** editor (header *FILL SYMBOL / Configure Area Appearance*) styles polygon areas. It
controls the fill, and optionally an outline.

| Control | What it does | Values / range |
| --- | --- | --- |
| **Fill colour** | The area fill colour | Hex text box, colour picker, and a live swatch - any colour |
| **Transparent fill** (∅) | Toggles a fully transparent fill | On sets `#00000000`; turning it off restores the last opaque colour |
| **Fill style** | The fill pattern | One of the 7 fill patterns (see table below) |
| **Outline style** | The outline line style, or no outline | `None`, or one of the 5 line styles |
| **Outline width** | Outline thickness (enabled only when outline style is not `None`) | 0.1–50, step 0.1 |
| **Outline colour** | Outline colour (enabled only when outline style is not `None`) | Hex text box, colour picker, and swatch - any colour |

!!! tip "Transparent but selectable"
    A transparent fill keeps the polygon faintly hit-testable, so the shape stays clickable even when
    the fill is invisible. See [How Feature Styling Works](feature-styling.md#automatic-defaults-for-unstyled-geometry).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      style-editor-fill.png
save to:   docs/assets/screenshots/style-editor-fill.png
scenario:  In the symbol dashboard, edit a polygon style to open the Fill editor.
           Pick a fill colour, choose a fill pattern, set an outline style and width,
           so the preview swatch shows a patterned, outlined fill.
app state: An AIXM dataset with at least one polygon (e.g. an airspace boundary).
capture:   The Fill editor pane including the colour controls, dropdowns and the
           live preview swatch.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Fill editor with colour, pattern and outline controls](../assets/screenshots/style-editor-fill.png){ width="760" }
  <figcaption>The Fill editor: fill colour and pattern, plus an optional outline.</figcaption>
</figure>

## Line editor

The **Line** editor (header *LINE SYMBOL / Configure Stroke Appearance*) styles line geometry.

| Control | What it does | Values / range |
| --- | --- | --- |
| **Line style** | The stroke dash pattern | One of the 5 line styles (see table below) |
| **Line width** | Stroke thickness | 0.1–50, step 0.1 |
| **Stroke colour** | The line colour | Hex text box, colour picker, and swatch - any colour |
| **Transparent** (∅) | Toggles a fully transparent stroke | On sets `#00000000`; turning it off restores the last opaque colour |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      style-editor-line.png
save to:   docs/assets/screenshots/style-editor-line.png
scenario:  Edit a line style from the dashboard. Choose a dash style (e.g. DashDot),
           set a width and stroke colour so the preview swatch shows a dashed line.
app state: An AIXM dataset with at least one line feature.
capture:   The Line editor pane with its line-style dropdown, width, colour controls
           and the live preview swatch.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Line editor with line style, width and colour controls](../assets/screenshots/style-editor-line.png){ width="760" }
  <figcaption>The Line editor: dash style, width and stroke colour.</figcaption>
</figure>

## Point editor

The **Point** editor (header *POINT SYMBOL / Configure Point Appearance*) styles point markers.

| Control | What it does | Values / range |
| --- | --- | --- |
| **Marker style** | The marker shape | `Circle`, `Square`, or `Diamond` (see note below) |
| **Symbol size** | Marker size | 0.1–50, step 0.1 (default **6.0**) |
| **Fill colour** | The marker fill colour | Hex text box, colour picker, and swatch - any colour |
| **Transparent** (∅) | Toggles a fully transparent fill | On sets `#00000000`; turning it off restores the last opaque colour |
| **Has outline** | Turns the marker outline on or off (gates the two controls below) | On / off |
| **Outline width** | Outline thickness (enabled when *Has outline* is on) | 0.1–50, step 0.1 |
| **Outline colour** | Outline colour (enabled when *Has outline* is on) | Hex text box, colour picker, and swatch - any colour |

!!! warning "Diamond renders as a triangle"
    The **Diamond** marker style currently draws as a **triangle** on the map, because of how the
    marker shapes map onto the underlying renderer. If you need a true diamond, this build does not
    provide one.

!!! note "No point rotation"
    The Point editor has **no rotation control** - point markers are always drawn upright. Rotation
    exists only for rotated text labels (see [Labels](labels.md)).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      style-editor-point.png
save to:   docs/assets/screenshots/style-editor-point.png
scenario:  Edit a point style from the dashboard. Choose a marker shape, set a size
           and fill colour, enable Has outline and pick an outline width/colour so
           the preview swatch shows an outlined marker.
app state: An AIXM dataset with point features (e.g. aerodrome reference points).
capture:   The Point editor pane with marker, size, fill, outline controls and the
           live preview swatch.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Point editor with marker, size, fill and outline controls](../assets/screenshots/style-editor-point.png){ width="760" }
  <figcaption>The Point editor: marker shape, size, fill and an optional outline.</figcaption>
</figure>

## Reference: patterns, line styles and markers

### Fill patterns

Seven fill patterns are available in the Fill editor.

| Pattern | Appearance |
| --- | --- |
| `Solid` | Solid fill |
| `Horizontal` | Horizontal hatch lines |
| `Vertical` | Vertical hatch lines |
| `ForwardDiagonal` | Forward (`/`) diagonal hatch |
| `BackwardDiagonal` | Backward (`\`) diagonal hatch |
| `Cross` | Crossed horizontal + vertical hatch |
| `DiagonalCross` | Crossed diagonal (`X`) hatch |

### Line styles

Five line (dash) styles are available, used for both line strokes and polygon outlines.

| Line style | Dash pattern |
| --- | --- |
| `Solid` | Unbroken line |
| `Dash` | Dashes - `[4, 2]` |
| `Dot` | Dots - `[1, 2]` |
| `DashDot` | Dash-dot - `[4, 2, 1, 2]` |
| `DashDotDot` | Dash-dot-dot - `[4, 2, 1, 2, 1, 2]` |

In the Fill editor, an outline can also be set to `None` to draw no outline at all.

### Point markers

Three marker shapes are available in the Point editor.

| Marker | Drawn as |
| --- | --- |
| `Circle` | Circle (ellipse) |
| `Square` | Square (rectangle) |
| `Diamond` | Triangle - see the warning above |

<!-- SHOTLIST: symbol-dashboard-list.png | style-editor-fill.png | style-editor-line.png | style-editor-point.png -->
