# The Workspace

This page explains how the AixmViewer window is laid out: the menu bar, the header buttons, the
docking system, and every panel you can open. Once you understand the workspace, the rest of the
guide will make sense quickly.

## Starting the app

When you launch AixmViewer, a **splash screen** appears while the app prepares itself. It shows the
current step and a progress bar as it verifies the licence, loads aeronautical metadata, configures
its services and reads your saved settings.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      splash-screen.png
save to:   docs/assets/screenshots/splash-screen.png
scenario:  Launch the app and capture the splash window while it is still loading
           (for example while it shows "Configuring Core Services..." with the
           progress bar partway across).
app state: App starting up, before the main window appears.
capture:   Just the splash window.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The startup splash screen with a progress bar](assets/screenshots/splash-screen.png){ width="480" }
  <figcaption>The splash screen reports each startup step.</figcaption>
</figure>

When startup finishes, the main window opens with an empty map and the **Layers** panel on the left.
If startup fails (for example a licence problem), an error screen is shown instead with the reason.

## The main window

<!-- SCREENSHOT ----------------------------------------------------------------
file:      workspace-annotated.png
save to:   docs/assets/screenshots/workspace-annotated.png
scenario:  Open the app with a dataset loaded so the layout is clearly visible.
app state: An AIXM dataset loaded; Layers panel left, map center.
capture:   The whole window. (You may annotate it afterwards to label the menu
           bar, header buttons, Layers panel and map.)
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The main window showing the menu bar, header buttons, Layers panel and map](assets/screenshots/workspace-annotated.png){ width="820" }
  <figcaption>The main window: menu bar and header buttons on top, dockable panels below.</figcaption>
</figure>

The window has two parts: a **header bar** along the top, and the **docking area** that fills the
rest of the window.

### Menu bar

On the left of the header bar is a classic menu:

| Menu | Item | What it does |
| --- | --- | --- |
| **File** | **Settings** | Opens the [Settings](settings/settings-reference.md) window. |
| | **Exit** | Closes the application (shortcut ++alt+f4++). |
| **View** | **Full Screen** | Toggles full-screen mode (shortcut ++f11++). |
| **Help** | **AIXM Standard** | Opens the official AIXM website (`https://aixm.aero/`) in your browser. |
| | **About** | Shows the About dialog with the version and build date. |

### Header buttons

On the right of the header bar are two quick-access icon buttons:

- **Theme** - opens the [Theme picker](themes/overview.md) so you can change the app's appearance.
- **Settings** (gear) - opens the [Settings](settings/settings-reference.md) window (same as
  **File ▸ Settings**).

In the center of the header bar, a small spinner and label appear while the app is busy in the
background (for example while parsing a large file).

## The docking area

AixmViewer uses a **docking workspace**. The center holds the **map** as a fixed document. Around it,
**tool panels** dock to the left, right or bottom. You can:

- **Resize** a panel by dragging the splitter between it and the map.
- **Float** a panel out into its own window by dragging its tab (panels that allow it).
- **Close** a panel with its close button; reopen it from the action that created it.

The **map** document is always present in the center and cannot be closed, floated or moved. The
**Layers** panel is always present on the left.

### Panels you can open

| Panel | Where it docks | How you open it | Covered in |
| --- | --- | --- | --- |
| **Layers** | Left | Always open | [Layers](data/layers.md) |
| **MAP** | Center (document) | Always open | [The Map View](map/map-view.md) |
| **Table of Attributes** | Bottom | Layer menu ▸ *Open Attribute Table* (one tab per layer) | [Table of Attributes](data/table-of-attributes.md) |
| **Location Info** | Left | Right-click the map ▸ *Location Info* | [Coordinates & Go To Location](map/coordinates.md) |
| **Feature Info** | Left | Double-click a feature, or a table row's *Open Feature Editor* | [Feature Info](data/feature-info.md) |

!!! tip "Multiple attribute tables"
    The **Table of Attributes** panel can be opened many times - each layer gets its own tab at the
    bottom. The tab is labelled with the layer's name.

## The About dialog

**Help ▸ About** opens a small window showing the application name and description, the **version**
(1.0.0), the **build date**, and the copyright. Use it to confirm which build you are running.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      about-dialog.png
save to:   docs/assets/screenshots/about-dialog.png
scenario:  Open Help ▸ About.
app state: Any.
capture:   The About dialog window only.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The About dialog showing version and build date](assets/screenshots/about-dialog.png){ width="420" }
  <figcaption>The About dialog shows the version and build date.</figcaption>
</figure>

## Where to go next

- Ready to load data? See [Loading Data](getting-started/loading-data.md).
- Want to understand the map controls? See [The Map View](map/map-view.md).
- Curious about the panels? Start with [Layers](data/layers.md).

<!-- SHOTLIST: splash-screen.png | workspace-annotated.png | about-dialog.png -->
