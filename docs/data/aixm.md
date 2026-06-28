# AIXM Data

This page explains what AIXM is, how AixmViewer reads an AIXM file, and how the
aeronautical features inside it become layers on the map. Read it before the other data
pages - the concepts here (feature types, geometry paths, draw order, reprojection) are
used throughout the rest of the manual.

## What AIXM is

**AIXM** (Aeronautical Information Exchange Model) is the international standard for
exchanging aeronautical data - airspaces, runways, navaids, routes and the many other
objects that make up an aeronautical information dataset. An AIXM dataset is delivered as
an XML document that contains a list of *features*, where each feature is one real-world
aeronautical object (one airspace, one runway element, and so on).

AixmViewer reads AIXM datasets so you can see those features on a map, inspect their
attributes, style them and filter them.

!!! info "AixmViewer reads AIXM as `.xml`"
    AixmViewer recognises an AIXM dataset strictly by its `.xml` file extension. When you
    open a file whose extension is `.xml`, it is parsed as AIXM and the import dialog opens.
    Any other extension is treated as a [Shapefile or GeoJSON](shapefile-geojson.md) import
    instead.

## How AixmViewer reads an AIXM file

When you open an AIXM `.xml` file, the app parses it on a background thread (a *Parsing…*
overlay is shown while this happens) and reads every feature it contains. The features are
then **bucketed by feature type** - all the airspaces together, all the runway elements
together, and so on - and each bucket is counted. The buckets are ordered by descending
count, so the most populous feature types appear first.

You then choose which feature types to bring onto the map in the import dialog. See
[Importing & Managing Layers](layers.md) for that dialog and the dual-list selector.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      aixm-import-dual-list.png
save to:   docs/assets/screenshots/aixm-import-dual-list.png
scenario:  Click "Open AIXM File" in the Layers panel toolbar, pick an AIXM .xml
           file, and let it parse. The source selector dialog opens with a dual
           list: available feature types (with counts) on the left, chosen types
           on the right. Move a few types to the right so both columns are populated.
app state: A real AIXM .xml dataset available to open. Any base map/theme.
capture:   The source selector dialog window only (dual-list transfer UI, search
           box, the editable display-name field).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The AIXM import dialog with available feature types on the left and chosen types on the right](../assets/screenshots/aixm-import-dual-list.png){ width="760" }
  <figcaption>On import you pick which feature types to bring onto the map; each shows its feature count.</figcaption>
</figure>

## Feature types become layers

The **feature type** is the organising idea of an AIXM dataset in AixmViewer:

- **Each feature type becomes one layer.** Every airspace in the file is collected into an
  *Airspace* layer, every runway element into a *RunwayElement* layer, and so on. The layer
  is named after the feature type, and its feature-count pill shows how many features it holds.
- **The source file becomes a group.** All the feature-type layers that come from one AIXM
  file are gathered under a single **group** in the **Layers** panel, named after the source
  (by default the file name). You can expand or collapse the group, show or hide all of its
  layers at once, and re-open the import dialog to add or remove feature types from it.

This is why one AIXM file produces many layers under one group, while a Shapefile or GeoJSON
file produces just a single flat layer.

## Geometry paths

A single AIXM feature can carry geometry in **several named locations** within its data - for
example a separate boundary, a centre point, or other geometric properties. AixmViewer calls
these named locations **geometry paths**. For each feature type, the app discovers which
geometry paths exist and reads the geometry found at each one.

A feature can therefore contribute **more than one shape** to the map: one per geometry path
that actually holds geometry. Each shape is tagged with the geometry path it came from and the
identifier of the feature it belongs to. This is also why a single layer can show several
different style swatches - one per geometry path. See [Styling](../styling/feature-styling.md) and the
**Symbols** tab in [Importing & Managing Layers](layers.md).

### Attribute-only feature types

Some AIXM feature types have **no geometry path at all** - they describe information that is
not drawn on the map (for example, purely descriptive or relational objects). These feature
types still become layers and their features still appear in the
[Table of Attributes](table-of-attributes.md), but they **do not render** anything on the map.

!!! note "Attribute-only layers"
    A feature type with no geometry is shown in the **Layers** panel as a non-spatial layer
    (with a table icon rather than a visibility toggle and style swatches). You can open its
    attribute table, but *Zoom to layer* and on-map display do not apply - there is nothing
    to draw.

## Draw order

When geometry is added to the map, AixmViewer sorts it so that smaller, more detailed shapes
are not hidden underneath larger ones. The fixed draw order, from bottom to top, is:

| Order | Geometry | Drawn |
| --- | --- | --- |
| 1 | **Polygons** | At the bottom |
| 2 | **Lines** | Above polygons |
| 3 | **Points** | Above lines |
| 4 | Other geometry | On top |

This means polygons are drawn first (underneath), then lines over them, then points on top, so
point and line features stay visible above any filled areas.

## Reprojection to Web Mercator

The map uses **Web Mercator** (`EPSG:3857`) as its coordinate system. As each feature's
geometry is read, AixmViewer reprojects it into Web Mercator so it lines up with the base map.

!!! warning "Input is assumed to be WGS84 longitude/latitude"
    AixmViewer assumes AIXM geometry is expressed in **WGS84 longitude/latitude** (or already
    in Web Mercator). It applies a longitude/latitude → Web Mercator transform on import; it
    does **not** perform a general coordinate-system transform. Data expressed in any other
    projection will be placed in the wrong location on the map.

!!! note "Geometry is simplified on import"
    To keep large datasets responsive, geometry is lightly simplified as it is read, using a
    distance tolerance (100 metres by default). Points are left untouched; polygons and lines
    are simplified while preserving their shape. If simplification would produce an invalid
    result, the original unsimplified geometry is kept.

## Where to go next

- [Importing & Managing Layers](layers.md) - the import dialog and the **Layers** panel.
- [Filtering](filtering.md) - narrow an AIXM layer to the features you care about.
- [Styling](../styling/feature-styling.md) - change how each geometry path is drawn.
- [Table of Attributes](table-of-attributes.md) - inspect feature attributes.

<!-- SHOTLIST: aixm-import-dual-list.png -->
