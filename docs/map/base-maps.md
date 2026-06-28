# Base Maps

The **base map** is the tiled backdrop drawn underneath your data. AixmViewer ships with
four base maps and a switcher dialog to change between them. This page covers the choices,
how the switcher behaves, how tiles are cached for offline use, and the optional link
between a base map and the app theme.

## The four base maps

| Base map | Source | Best for |
| --- | --- | --- |
| **OpenStreetMap** | OpenStreetMap standard tiles | General-purpose street map. |
| **Carto Light** | Carto (over OpenStreetMap data) | A muted, light backdrop that lets your data stand out. This is the default. |
| **Carto Dark** | Carto (over OpenStreetMap data) | A dark backdrop, easy on the eyes and good for dark rooms. |
| **ESRI World Imagery** (Satellite) | ESRI World Imagery | Aerial/satellite imagery. |

The map starts on **Carto Light** unless you have changed it. Your choice is saved, so the
app reopens on the base map you last used.

## The Base Map switcher

Open the switcher with **Select Map Provider** (the map icon) on the
[overlay toolbar](map-view.md#the-overlay-toolbar). It shows the available base maps as a
gallery of cards. Each card has a preview image, the base map's **name**, and its data
**attribution**. The currently selected base map is marked with a cyan checkmark.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      base-map-switcher.png
save to:   docs/assets/screenshots/base-map-switcher.png
scenario:  Click the map icon (Select Map Provider) on the overlay toolbar to open
           the Base Map switcher. The current base map shows a cyan checkmark.
app state: Any; data optional.
capture:   The whole Base Map switcher dialog with all four cards.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Base Map switcher showing four base-map cards](../assets/screenshots/base-map-switcher.png){ width="760" }
  <figcaption>The switcher shows each base map as a card with a preview and attribution.</figcaption>
</figure>

!!! warning "Selection is live the instant you click"
    The switcher has no Apply or OK button. The moment you click a base-map card, the map
    **switches immediately**. There is no separate confirmation step. The only button is
    **Cancel**, which closes the dialog - but any switch you already made by clicking a card
    stays in effect.

When you switch, the base layer is swapped, the map background colour is adjusted to match
(a dark grey for **Carto Dark**, white otherwise), the map redraws, and your choice is saved.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      base-map-satellite.png
save to:   docs/assets/screenshots/base-map-satellite.png
scenario:  Switch to ESRI World Imagery (Satellite) and show data drawn over it.
app state: An AIXM dataset loaded; ESRI World Imagery base map.
capture:   The map document showing data over satellite imagery.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Data drawn over ESRI satellite imagery](../assets/screenshots/base-map-satellite.png){ width="760" }
  <figcaption>The same data over the ESRI World Imagery (Satellite) base map.</figcaption>
</figure>

## Tile caching and offline use

Base-map tiles are downloaded from the internet as you pan and zoom, and are **cached to
disk**. Once a tile has been fetched, it is reused from the cache instead of being downloaded
again.

This has a practical consequence for working offline:

- **Cached tiles work offline.** Areas and zoom levels you have already viewed continue to
  display with no connection.
- **Uncached tiles do not.** Panning or zooming to an area you have never loaded, while
  offline, will leave those tiles blank until you reconnect.

!!! note "There is no offline switch"
    AixmViewer has no explicit offline mode. To have map coverage offline, browse the area -
    at the zoom levels you will need - while you still have a connection, so the tiles are
    cached first.

## Theme auto-sync

The two Carto base maps can optionally drive the app's overall **theme**:

- Switching to **Carto Dark** can flip the app to a dark theme.
- Switching to **Carto Light** can flip the app to a light theme.

This keeps the window chrome in step with the backdrop, so a dark base map does not sit
inside a bright window. See [Themes](../themes/overview.md) for how theme syncing is
configured and how to control it.

## Where to go next

- Back to the map controls in [The Map View](map-view.md).
- Manage your data layers in [Layers](../data/layers.md).
- Match the app's look to the map in [Themes](../themes/overview.md).

<!-- SHOTLIST: base-map-switcher.png | base-map-satellite.png -->
