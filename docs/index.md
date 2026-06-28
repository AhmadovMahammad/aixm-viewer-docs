# AixmViewer

**AixmViewer** is a desktop application for viewing and exploring **aeronautical information** on an
interactive map. It reads **AIXM** (Aeronautical Information Exchange Model) data - the international
XML standard used to describe airspaces, navaids, routes, airports, obstacles and other aeronautical
features - and draws it over a choice of online base maps. It can also import plain **Shapefile** and
**GeoJSON** vector files.

This site is the user guide. It describes every feature in the application: how to load data, work
with layers, style features, switch themes, measure distances, inspect feature attributes, and
configure the app.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      app-overview.png
save to:   docs/assets/screenshots/app-overview.png
scenario:  Launch the app, load an AIXM file, expand a few layers in the Layers
           panel, and open a Table of Attributes at the bottom.
app state: An AIXM dataset is loaded; Carto Light base map; Layers panel (left),
           map (center), Table of Attributes (bottom) all visible.
capture:   The entire application window.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The AixmViewer main window with the Layers panel, map and attribute table](assets/screenshots/app-overview.png){ width="820" }
  <figcaption>The AixmViewer workspace: Layers panel (left), map (center), Table of Attributes (bottom).</figcaption>
</figure>

## What you can do

- **Load aeronautical data** from AIXM (`.xml`) files, or import **Shapefile** (`.shp`) and
  **GeoJSON** (`.geojson` / `.json`) - see [Loading Data](getting-started/loading-data.md).
- **Browse and organise layers** in a layer tree: toggle visibility, reorder, group, search, and
  zoom to a layer - see [Layers](data/layers.md).
- **Style features** with full control over point markers, lines and fills, including
  attribute-driven conditional styles - see [Feature Styling](styling/feature-styling.md) and
  [Style Editors](styling/style-editors.md).
- **Filter** an AIXM layer by attribute values - see [Filtering](data/filtering.md).
- **Inspect feature attributes** in a sortable table or a detailed feature panel - see
  [Table of Attributes](data/table-of-attributes.md) and [Feature Info](data/feature-info.md).
- **Measure distances** along a path - see [Measure Tool](map/measure.md).
- **Look up coordinates and places**, and jump to a location - see
  [Coordinates & Go To Location](map/coordinates.md).
- **Switch base maps** between OpenStreetMap, Carto Light, Carto Dark and ESRI satellite imagery -
  see [Base Maps](map/base-maps.md).
- **Re-skin the app** with built-in and custom themes - see [Themes](themes/overview.md).
- **Configure** language, coordinate format and more - see [Settings](settings/settings-reference.md).

## How the app is organised

AixmViewer uses a **docking workspace**: the map sits in the center as a document, and tool panels
(Layers, Table of Attributes, Location Info, Feature Info) dock around it. You can resize, float and
close panels. The [The Workspace](workspace.md) page explains the whole layout, menus and toolbars.

## At a glance

| Capability | Summary |
| --- | --- |
| Data formats | AIXM `.xml`, ESRI Shapefile `.shp`, GeoJSON `.geojson` / `.json` |
| Base maps | OpenStreetMap, Carto Light, Carto Dark, ESRI World Imagery (Satellite) |
| Map projection | Web Mercator (EPSG:3857) |
| Coordinate display | Degrees-Minutes-Seconds (DMS) or Decimal Degrees (DD) |
| Place lookup | Reverse geocoding via OpenStreetMap Nominatim |
| Measuring | Distance along a multi-segment path |
| Languages | English and Russian |
| Themes | Light and dark themes, plus drop-in custom theme files |

!!! info "About this build"
    The information here describes AixmViewer **version 1.0.0**. A few capabilities are intentionally
    limited in this build and are called out where relevant - for example, the
    [Feature Info](data/feature-info.md) panel is a read-only inspector, the
    [Measure Tool](map/measure.md) covers distance only, and the
    [Table of Attributes](data/table-of-attributes.md) is designed for AIXM layers.

<!-- SHOTLIST: app-overview.png -->
