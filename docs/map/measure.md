# The Measure Tool

The **Measure** tool measures **distance** along a multi-segment line you draw on the map.
This page covers how to start it, how to draw, the units you can choose, and what the
floating Measure window shows. It is also clear about two limits: measurement is
**distance-only**, and distances are **planar**, not geodesic.

!!! warning "Distance only - Area and Angle are not available"
    The Measure tool measures distance only. Although a mode selector lists **Area** and
    **Angle**, neither is implemented in this build: choosing them shows a placeholder
    message rather than a measurement. Use the tool for distance.

## Starting the tool

Click **Measure Distance** (the ruler icon) on the
[overlay toolbar](map-view.md#the-overlay-toolbar). This activates measuring and opens the
floating **Measure Tool** window. Clicking the ruler button again turns the tool off and
closes the window.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      measure-tool-active.png
save to:   docs/assets/screenshots/measure-tool-active.png
scenario:  Click the ruler (Measure Distance) button so the tool activates and the
           floating Measure window opens. Show the button in its active state.
app state: Any; a base map helps show the line. The Measure window is open.
capture:   The map with the active ruler button and the floating Measure window.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Measure tool active with its floating window open](../assets/screenshots/measure-tool-active.png){ width="820" }
  <figcaption>The ruler button activates measuring and opens the Measure Tool window.</figcaption>
</figure>

## Drawing a measurement

1. **Click** the map to drop the first point.
2. **Click** again to add each further point. A dashed line is drawn between points, and a
   live preview segment with a running distance follows the pointer as you move.
3. **Double-click** to finish the line.
4. To start over, click **Clear** in the window footer, or press ++esc++. Clearing removes
   the line and resets the totals.

After you have finished a line, the next single click on the map automatically clears the old
line and begins a fresh measurement.

!!! note "Panning is locked while drawing"
    While the Measure tool is active and you are placing points, dragging the map to pan is
    disabled so your clicks register as points. Turn the tool off (re-click the ruler, or
    close the window) to pan normally again.

The line itself is drawn as a dashed navy line, and each segment is labelled with its
formatted distance, rotated to follow the segment. There are no markers at the vertices.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      measure-line-on-map.png
save to:   docs/assets/screenshots/measure-line-on-map.png
scenario:  Draw a multi-segment measurement line on the map and finish it with a
           double-click, so the dashed line and per-segment distance labels show.
app state: Any base map; a completed multi-segment measure line on the map.
capture:   A crop of the map showing the dashed line and its rotated distance
           labels.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A multi-segment measure line with per-segment distance labels](../assets/screenshots/measure-line-on-map.png){ width="760" }
  <figcaption>Each segment is labelled with its distance, rotated to follow the line.</figcaption>
</figure>

## Units

The **Measure Tool** window has a unit dropdown. Distances re-format live when you change it.

| Unit | Suffix |
| --- | --- |
| Meters | `m` |
| Kilometers (default) | `km` |
| Miles | `mi` |
| Nautical Miles | `nmi` |
| Feet | `ft` |

Distances are shown to two decimal places with the suffix attached, for example `12.34km`.
There is no degrees/bearing option - the tool reports distance, not direction.

## The Measure Tool window

The Measure tool runs in its own floating window. The first time it opens it docks to the
right edge of the screen, and its position and size are remembered afterwards. It contains:

- The **MEASURE TOOL** header.
- A **mode** dropdown (leave it on distance - see the warning above) and the **unit** dropdown.
- **Total Distance** - the full length of the line, shown large in an accent colour.
- **Last Segment** - the length of the most recent segment (shown as `--` until you have one).
- A short instruction line reminding you how to draw.
- A read-only **segment table** with one row per segment, listing its **distance**, **start**
  point, and **end** point.
- A footer with **Clear** and **Close** buttons.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      measure-tool-window.png
save to:   docs/assets/screenshots/measure-tool-window.png
scenario:  Draw a measurement of several segments so Total Distance, Last Segment,
           and the segment table are populated.
app state: A completed multi-segment measure line; Measure window populated.
capture:   The whole Measure Tool window with its totals and segment table filled.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Measure Tool window with Total Distance, Last Segment and the segment table](../assets/screenshots/measure-tool-window.png){ width="420" }
  <figcaption>The Measure window: total, last segment, and a per-segment table.</figcaption>
</figure>

You can close the window with **Close** in the footer, by closing the window, or by
re-clicking the ruler button on the toolbar.

## Accuracy

!!! warning "Distances are planar (Web Mercator), not geodesic"
    The Measure tool computes straight-line distance in the map's **Web Mercator** projected
    coordinates, not true distance over the curve of the Earth. Web Mercator stretches
    distances increasingly as you move away from the equator, so a measured value gets less
    accurate at high latitudes. Treat measurements as approximate, especially for long lines
    or far-from-equator regions.

## Where to go next

- See where the ruler button lives in [The Map View](map-view.md).
- Read positions and copy coordinates in [Coordinates & Go To Location](coordinates.md).

<!-- SHOTLIST: measure-tool-active.png | measure-line-on-map.png | measure-tool-window.png -->
