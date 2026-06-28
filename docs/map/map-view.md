# The Map View

The **MAP** document sits in the center of the window and is always open - it cannot be
closed, floated, or moved. This page covers everything you can do on the map itself: the
on-map overlay toolbar, the right-click context menu, the editing sub-panel, and the small
on-map widgets.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      map-view-overview.png
save to:   docs/assets/screenshots/map-view-overview.png
scenario:  Load an AIXM dataset so features are visible. Leave the on-map overlay
           toolbar (bottom-right) and scale bar (bottom-left) visible.
app state: An AIXM dataset loaded; any base map.
capture:   The whole map document, including the overlay toolbar and scale bar.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The map document with data, overlay toolbar and scale bar](../assets/screenshots/map-view-overview.png){ width="820" }
  <figcaption>The map document with its on-map overlay toolbar at the bottom-right.</figcaption>
</figure>

## The overlay toolbar

A vertical stack of icon buttons floats over the bottom-right corner of the map. From top to
bottom:

| Button | Tooltip | What it does |
| --- | --- | --- |
| Pencil | **Toggle Editing** | Shows or hides the editing sub-panel (the geometry-drawing modes, see below). |
| Map | **Select Map Provider** | Opens the **Base Map** switcher dialog. See [Base Maps](base-maps.md). |
| ◄ | **Previous Extent** | Steps back to the previous map view in your extent history. |
| ► | **Next Extent** | Steps forward again through the extent history. |
| Rubber-band | **Zoom to Area** | Lets you drag a box on the map; the view zooms to that box. |
| Ruler | **Measure Distance** | Toggles the [Measure tool](measure.md) and its floating window. |
| + | **Zoom In** | Zooms the map in one step. |
| − | **Zoom Out** | Zooms the map out one step. |

The **Previous Extent** / **Next Extent** buttons walk through your view history - every time
the view changes (zooming to data, zooming to an area, going to a location), the previous view
is remembered so you can step back and forward through where you have been.

## The right-click context menu

Right-click anywhere on the map to open a small context menu of quick actions:

| Item | What it does |
| --- | --- |
| **Zoom In** | Zooms the map in. |
| **Zoom Out** | Zooms the map out. |
| **Copy Coordinates** | Copies the coordinates under the pointer to the clipboard. See [Coordinates](coordinates.md). |
| **Location Info** | Opens the **Location Info** panel with reverse-geocoded details for that point. See [Coordinates](coordinates.md). |
| **Go To Location** | Opens the **Go To Location** entry panel to jump to typed coordinates. See [Coordinates](coordinates.md). |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      map-context-menu.png
save to:   docs/assets/screenshots/map-context-menu.png
scenario:  Right-click anywhere on the map to open the context menu.
app state: Any; data optional.
capture:   The map with the right-click context menu open.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The map right-click context menu](../assets/screenshots/map-context-menu.png){ width="520" }
  <figcaption>Right-click the map for zoom, Copy Coordinates, Location Info and Go To Location.</figcaption>
</figure>

!!! tip "A reminder hint"
    The first time you use the map, a small dismissible hint reads
    *"Right-click the map for quick actions."* Dismiss it once you know the menu is there.

## The editing sub-panel

Click **Toggle Editing** (the pencil) to open the editing sub-panel. It offers a row of
geometry-drawing **modes**; the active mode is highlighted. Click a mode to switch to it,
then interact with the map.

| Mode | What it does |
| --- | --- |
| **Inspect** | The default, non-drawing mode. The panel hints *"Double-click a feature to view properties."* |
| **Add Point** | Place point geometry on the map. |
| **Add Line** | Draw line geometry on the map. |
| **Add Polygon** | Draw polygon geometry on the map. |
| **Modify** | Move the vertices of existing geometry. |
| **Rotate** | Rotate existing geometry. |
| **Scale** | Resize existing geometry. |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      map-editing-subpanel.png
save to:   docs/assets/screenshots/map-editing-subpanel.png
scenario:  Click the pencil (Toggle Editing) button so the editing sub-panel of
           modes appears next to the overlay toolbar.
app state: Any; data optional.
capture:   The editing sub-panel with its mode buttons, near the overlay toolbar.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The editing sub-panel showing Inspect, Add Point, Add Line, Add Polygon, Modify, Rotate, Scale](../assets/screenshots/map-editing-subpanel.png){ width="520" }
  <figcaption>The editing sub-panel exposes the map's geometry-drawing modes.</figcaption>
</figure>

!!! note "These are map geometry-drawing modes"
    The editing sub-panel draws and edits **geometry on the map canvas**. It is not the AIXM
    feature editor - that is the **Feature Info** panel you reach by double-clicking a feature
    (and which, in this build, is a read-only inspector). While the editing sub-panel is open,
    a click on the map is handled by the active drawing mode rather than opening Feature Info,
    so close the sub-panel (or switch to **Inspect**) when you want to inspect features again.

## On-map widgets

A few small widgets render directly on the map. They can be toggled on or off, and your
choice is remembered between sessions.

- **Performance** - a render-statistics readout (such as frame rate) in the top-right corner.
- **Logging** - an on-map overlay of log messages, useful for diagnostics.
- **Scale bar** - a scale indicator at the bottom-left showing the current map scale.

!!! info "Live coordinate readout"
    As you move the pointer over the map, a coordinate chip at the bottom-right shows the
    coordinates under the cursor. It is covered in detail in [Coordinates](coordinates.md).

## Where to go next

- Change the backdrop in [Base Maps](base-maps.md).
- Read positions and reverse-geocode points in [Coordinates & Go To Location](coordinates.md).
- Measure a distance in [The Measure Tool](measure.md).

<!-- SHOTLIST: map-view-overview.png | map-context-menu.png | map-editing-subpanel.png -->
