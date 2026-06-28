# Shapefile & GeoJSON Data

Besides AIXM, AixmViewer can import plain geometry from **Shapefile** and **GeoJSON** files.
These are a quick way to bring a boundary, a set of points or any other shapes onto the map as
a backdrop or reference. This page explains how they are imported and - importantly - what they
do *not* carry.

## Supported files

| Format | Extensions | Becomes |
| --- | --- | --- |
| **Shapefile** | `.shp` | One flat layer |
| **GeoJSON** | `.geojson`, `.json` | One flat layer |

To import, use the **Open AIXM File** button in the **Layers** panel toolbar (despite its
name, it opens any supported file) and pick a `.shp`, `.geojson` or `.json` file. Because the
extension is not `.xml`, the file is imported **directly** - there is no feature-type selection
dialog. AixmViewer reads every shape in the file, adds a single new layer named after the file,
and zooms to it. If the file cannot be read, an error is shown.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      simple-layer-in-tree.png
save to:   docs/assets/screenshots/simple-layer-in-tree.png
scenario:  Import a Shapefile (.shp) or GeoJSON (.geojson) file via the
           "Open AIXM File" toolbar button. After it loads, the Layers panel shows
           a single flat layer named after the file, with a visibility toggle, the
           name, and a feature-count pill (no style swatches, no filter icon).
app state: A Shapefile or GeoJSON file imported. Any base map/theme.
capture:   The Layers panel, framed so the single flat "simple" layer row is clearly
           visible (ideally next to an AIXM group so the difference shows).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A flat shapefile layer in the Layers panel with a visibility toggle, name and count pill](../assets/screenshots/simple-layer-in-tree.png){ width="760" }
  <figcaption>A Shapefile or GeoJSON file becomes a single flat layer with just a toggle, name and count.</figcaption>
</figure>

## A single flat "simple" layer

Unlike AIXM - where one file produces a group of feature-type layers - a Shapefile or GeoJSON
file produces exactly **one flat layer**. The app calls this a *simple* layer. Every shape in
the file goes into that one layer; there is no grouping, no feature types and no geometry paths.

In the **Layers** panel the row for a simple layer is deliberately minimal: a **visibility
toggle**, the **name** and a **feature-count pill**. That is all.

## Attributes are not imported

This is the most important thing to understand about Shapefile and GeoJSON import:

!!! warning "Geometry only - attributes are dropped"
    AixmViewer imports **only the geometry** from a Shapefile or GeoJSON file. The Shapefile
    `.dbf` attribute table and the GeoJSON feature properties are **not** carried over. Each
    imported shape keeps its geometry and is given a fresh internal identifier, and nothing else.

Because no attributes come across, a simple layer has several limitations compared with an
AIXM layer:

- **No attribute table data.** You can open a [Table of Attributes](table-of-attributes.md)
  tab, but there are no attribute values to show.
- **Cannot be filtered.** [Filtering](filtering.md) works against attribute values, so it is
  not available for simple layers - there is nothing to filter on.
- **No per-type styling or style previews.** Because there are no feature types or geometry
  paths, there are no style swatches and no **Symbols** tab. Only the **General** layer
  properties (name, opacity, labels) apply.

!!! note "What you *can* do with a simple layer"
    From the layer's context menu you can **Zoom to layer**, open its (empty) attribute table,
    open **Properties** to rename it and set its opacity and label options, and **Remove** it.
    The **Symbols** and **Filter** tabs of the properties dialog are disabled for simple layers.

See [Importing & Managing Layers](layers.md) for the full **Layers** panel and the Layer
Properties dialog.

## Reprojection

Like AIXM geometry, imported Shapefile and GeoJSON geometry is reprojected into the map's
coordinate system, **Web Mercator** (`EPSG:3857`).

!!! warning "Input is assumed to be WGS84 longitude/latitude"
    AixmViewer assumes Shapefile and GeoJSON geometry is in **WGS84 longitude/latitude** (or
    already in Web Mercator). It does not read or apply a Shapefile `.prj` projection file or
    any other coordinate-system definition. A file in a different projection (for example a
    national grid) will be placed in the wrong location on the map.

## Where to go next

- [AIXM Data](aixm.md) - the richer, fully-featured data source.
- [Importing & Managing Layers](layers.md) - the **Layers** panel and Layer Properties.
- [Styling](../styling/feature-styling.md) - what styling options apply to a simple layer.

<!-- SHOTLIST: simple-layer-in-tree.png -->
