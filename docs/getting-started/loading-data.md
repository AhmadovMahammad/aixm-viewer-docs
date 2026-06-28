# Loading Data

This page explains how to bring data into AixmViewer: the **Open AIXM File** button in
the **Layers** panel, the file picker, which file types are supported, and the two very
different things that happen depending on the file you pick. It ends with a first-use
walkthrough.

## What you can load

AixmViewer reads three kinds of map data. Two of them you open yourself from the
**Layers** panel; the third (base maps) is built in and covered under
[Base Maps](../map/base-maps.md).

| File type | Extension(s) | What happens |
| --- | --- | --- |
| **AIXM** | `.xml` | Opens the **AIXM Source Selector** dialog so you choose which feature types to add. Each chosen type becomes its own layer, grouped under the source. |
| **ESRI Shapefile** | `.shp` | Imported directly as a single flat layer. No dialog. |
| **GeoJSON** | `.geojson`, `.json` | Imported directly as a single flat layer. No dialog. |

The decision is made purely by **file extension**. A `.xml` file is always treated as
AIXM; anything else is treated as a flat geometry source.

## The Open AIXM File button

Loading always starts in the **Layers** panel on the left of the window. At the top of the
panel is a toolbar; the folder icon at its left is the **Open AIXM File** button.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      layers-open-aixm-button.png
save to:   docs/assets/screenshots/layers-open-aixm-button.png
scenario:  Open the app with no data loaded. Hover the folder icon at the left of
           the Layers panel toolbar so its "Open AIXM File" tooltip shows.
app state: Fresh app, empty map, Layers panel open.
capture:   The Layers panel (or a crop of its toolbar) with the Open AIXM File
           button and tooltip visible.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Open AIXM File button in the Layers panel toolbar](../assets/screenshots/layers-open-aixm-button.png){ width="420" }
  <figcaption>The folder icon opens the file picker.</figcaption>
</figure>

Click it to open the system file picker. Its title is **AIXM Viewer - OPEN**. The picker
applies **no extension filter**, so every file in the folder is shown - it is up to you to
pick a supported file. Choose the file and confirm.

!!! info "Despite the name"
    The button is called **Open AIXM File**, but it is the single entry point for *all*
    supported data. You also use it to import shapefiles and GeoJSON; the app branches on
    the extension after you pick the file.

## Loading an AIXM file (.xml)

When you pick a `.xml` file, AixmViewer reads it in the background and groups its features
by **feature type** (for example `Airspace`, `RunwayElement`, `DesignatedPoint`). It then
opens the **AIXM Source Selector** so you can choose which of those types to put on the map.

### The Source Selector dual-list

The Source Selector is a **dual-list transfer** dialog. The left list holds the feature
types *available* in the file; the right list holds the types you have *selected* to add.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      source-selector-dual-list.png
save to:   docs/assets/screenshots/source-selector-dual-list.png
scenario:  Open an AIXM .xml file so the Source Selector appears. Move a few
           feature types to the right (selected) list and type a display name.
app state: An AIXM .xml file chosen; Source Selector open with some types moved
           to the right.
capture:   The whole Source Selector dialog.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The AIXM Source Selector with available types on the left and selected types on the right](../assets/screenshots/source-selector-dual-list.png){ width="760" }
  <figcaption>Choose which feature types to add: available on the left, selected on the right.</figcaption>
</figure>

The dialog gives you:

- **Available list (left)** - every feature type found in the file, each with the **count**
  of features it contains. Types are listed most-numerous first.
- **Selected list (right)** - the types you have chosen to add to the map.
- **Search box** - filters the lists by feature-type name so you can find a type quickly in
  a large file.
- **Move controls** - move one type across, or move all types across, in either direction.
- **Display name** - an editable name for the source as it will appear in the **Layers**
  panel. It defaults to the file name; change it to label the source however you like.
- **Add to map** - commits your selection. This is enabled only once you have actually
  changed something (so an unchanged dialog cannot be committed by mistake).

To use it:

1. Find the feature types you want, using the search box if the list is long.
2. Move them from the **available** list to the **selected** list (one at a time, or all at
   once).
3. Optionally edit the **display name** for the source.
4. Click **Add to map**.

Each selected feature type becomes its own layer, and all of those layers are grouped under
a single source entry (named by your display name) in the **Layers** panel. The map then
zooms to fit the new data.

!!! tip "You can come back and change the selection"
    The Source Selector is also used to *re-edit* an existing AIXM source. Re-opening it for
    a source already on the map lets you add or remove feature types, and rename the source;
    the app adds and removes only the layers that changed.

!!! note "Some feature types have no geometry"
    A few AIXM feature types carry no mappable geometry. If you add such a type it still
    appears as a layer and its features show up in the
    [Table of Attributes](../data/table-of-attributes.md), but nothing is drawn on the map.

## Loading a shapefile or GeoJSON

When you pick a `.shp`, `.geojson`, or `.json` file, there is **no dialog**. The file is
read straight away and added as a single, flat layer named after the file. The map then
zooms to fit it.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      layers-flat-source.png
save to:   docs/assets/screenshots/layers-flat-source.png
scenario:  Import a .geojson or .shp file. Show the resulting single flat layer in
           the Layers panel, named after the file.
app state: A shapefile or GeoJSON imported; its single layer visible in the Layers
           panel and drawn on the map.
capture:   The Layers panel with the flat layer, ideally with the map behind it.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A flat shapefile/GeoJSON layer in the Layers panel](../assets/screenshots/layers-flat-source.png){ width="420" }
  <figcaption>Shapefiles and GeoJSON load as one flat layer, with no Source Selector.</figcaption>
</figure>

!!! warning "Attributes are dropped - geometry only"
    For shapefiles and GeoJSON, AixmViewer imports the **geometry only**. All attribute data
    is discarded: shapefile DBF fields and GeoJSON `properties` are **not** carried into the
    app. As a result, a flat layer has:

    - no feature names or properties to inspect;
    - **no usable attribute table** - opening the
      [Table of Attributes](../data/table-of-attributes.md) on a flat layer shows an empty
      grid, because that panel only reads AIXM features;
    - no editing or filtering (there is no underlying AIXM object).

    Only AIXM (`.xml`) sources carry the full data model. If you need attributes, names, the
    attribute table, or the Feature Info inspector, use AIXM data.

!!! warning "Projection is assumed to be WGS84"
    Imported geometry is reprojected to the map's Web Mercator coordinate system on the
    assumption that it is in **WGS84 longitude/latitude** (or already in Web Mercator). There
    is no general coordinate-system conversion, so a shapefile stored in some other projection
    will be placed in the wrong location.

## First-use walkthrough

A typical first session looks like this:

1. Launch the app and wait for the [splash screen](../workspace.md#starting-the-app) to
   finish. The main window opens with an empty map and the **Layers** panel on the left.
2. In the **Layers** panel, click **Open AIXM File** (the folder icon).
3. In the **AIXM Viewer - OPEN** picker, choose your file.
   - Pick a `.xml` file to load AIXM data, then use the **Source Selector** to choose feature
     types and click **Add to map**.
   - Pick a `.shp`, `.geojson`, or `.json` file to import it directly as a flat layer.
4. The new layers appear in the **Layers** panel and the map zooms to fit them.
5. Explore: zoom and pan, switch the [base map](../map/base-maps.md), or
   [measure a distance](../map/measure.md).
6. For AIXM data, double-click a feature to open its **Feature Info**, or open the
   [Table of Attributes](../data/table-of-attributes.md) from a layer's menu.

!!! note "If a file fails to load"
    If a file cannot be read, AixmViewer shows an error dialog with the reason instead of
    adding a layer. Check that the file is a valid AIXM, shapefile, or GeoJSON file and try
    again.

## Where to go next

- Manage what you have loaded in [Layers](../data/layers.md).
- Learn the map controls in [The Map View](../map/map-view.md).
- Choose a backdrop in [Base Maps](../map/base-maps.md).

<!-- SHOTLIST: layers-open-aixm-button.png | source-selector-dual-list.png | layers-flat-source.png -->
