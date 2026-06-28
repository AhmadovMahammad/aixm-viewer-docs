# Keyboard & Mouse Reference

A reference of the keyboard shortcuts and mouse gestures AixmViewer supports. Only the shortcuts and
gestures the app actually provides are listed here.

## Keyboard shortcuts

| Shortcut | Where | What it does |
| --- | --- | --- |
| ++alt+f4++ | Anywhere | Exits the application (same as **File ▸ Exit**). |
| ++f11++ | Main window | Toggles full-screen mode (same as **View ▸ Full Screen**). |
| ++ctrl+f++ | Table of Attributes | Opens the in-table search box to filter rows. |
| ++esc++ | Table of Attributes | Closes the in-table search box. |
| ++esc++ | Measure tool | Clears the current measurement. |

## Mouse gestures

| Gesture | Where | What it does |
| --- | --- | --- |
| **Double-click** a feature | Map | Opens the **Feature Info** panel for that feature. |
| **Right-click** | Map | Opens the map context menu (see below). |
| **Single-click** | Measure tool (while measuring) | Adds a point to the measurement line. |
| **Double-click** | Measure tool (while measuring) | Finishes the current measurement. |

After a measurement is finished, the next single-click on the map clears it and starts a fresh one.

## Map context menu

Right-clicking the map opens a context menu with these actions:

| Action | What it does |
| --- | --- |
| **Zoom In** | Zooms the map in one step. |
| **Zoom Out** | Zooms the map out one step. |
| **Copy Coordinates** | Copies the clicked location's coordinates to the clipboard, formatted per your coordinate settings. |
| **Location Info** | Opens the **Location Info** panel describing what is at the clicked point. |
| **Go To Location** | Opens the **Go To Location** panel to jump to entered coordinates. |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      map-context-menu.png
save to:   docs/assets/screenshots/map-context-menu.png
scenario:  Right-click anywhere on the map to open the context menu.
app state: Any dataset / base map.
capture:   The map with the right-click context menu open (Zoom In/Out, Copy
           Coordinates, Location Info, Go To Location).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The map right-click context menu](../assets/screenshots/map-context-menu.png){ width="420" }
  <figcaption>Right-click the map for quick actions.</figcaption>
</figure>

!!! note "Coordinate formatting follows your settings"
    **Copy Coordinates** and the **Go To Location** panel use the **Coordinate Format** and
    **Coordinate Precision** you set in [Settings ▸ Map](../settings/settings-reference.md).

## Related pages

- [Settings Reference](../settings/settings-reference.md) - coordinate format and precision.
- [The Workspace](../workspace.md) - the menu items behind the **Exit** and **Full Screen**
  shortcuts.

<!-- SHOTLIST: map-context-menu.png -->
