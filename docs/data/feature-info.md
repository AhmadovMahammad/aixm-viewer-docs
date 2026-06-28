# The Feature Info Panel

The **Feature Info** panel is AixmViewer's inspector for the AIXM data model. It lets you browse a
feature's full set of attributes, its geometry, and the other features it references - all in one
place. This page explains how to open it, how it is laid out, and how to navigate between linked
features.

!!! warning "Feature Info is read-only in this build"
    In this version the Feature Info panel is a **read-only inspector**. You can browse every
    attribute, view geometry, and follow references, but you **cannot edit any values** from here.
    Each property is shown as a read-only field; there is no Save, and no editable controls are
    exposed. (The underlying data model already understands how to edit the full range of AIXM types,
    but the editing controls are disabled in this build.)

!!! info "Feature Info is not Feature Properties"
    Do not confuse two similarly-named things:

    - **Feature Info** (this page) - the AIXM **data** inspector. It shows a feature's attributes and
      geometry.
    - **Feature Properties** - a separate floating window that edits a feature's **style and symbol**
      (colours, line, fill, marker). It has nothing to do with the AIXM data model.

    To change how a feature *looks* on the map, use the Feature Properties window described on the
    styling pages, not this panel.

## Opening the panel

There are two ways to open Feature Info:

1. **Double-click a feature on the map.** The panel opens docked on the **left** and loads the
   feature you clicked.
2. **From the Table of Attributes.** Select a row (or right-click it) and choose **Open Feature
   Editor**. See [Table of Attributes](table-of-attributes.md).

When the panel opens it appears immediately in a brief loading (skeleton) state while it reads the
feature's source data. It loads **all** of the source's features in the background, so that any
references between them can be resolved and followed.

!!! note "Choosing between overlapping features"
    If your click lands on features from more than one source, AixmViewer first asks which source you
    mean (an **Ambiguous Source Selector** dialog) before opening the panel.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-overview.png
save to:   docs/assets/screenshots/feature-info-overview.png
scenario:  Load an AIXM dataset, then double-click a feature on the map. Wait for
           the Feature Info panel on the left to finish loading so the features
           tree (top) and the property detail (bottom) are both populated.
app state: An AIXM dataset loaded; Feature Info panel docked left and populated.
capture:   The Feature Info panel - the features tree at the top, the splitter,
           and the property detail area at the bottom. Include the "FEATURE INFO"
           header.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Feature Info panel docked on the left with a features tree above and property detail below](../assets/screenshots/feature-info-overview.png){ width="500" }
  <figcaption>Feature Info: a features tree on top, property detail below.</figcaption>
</figure>

## How the panel is laid out

The panel has two stacked areas, separated by a draggable splitter:

### Features tree (top)

A two-level list of the features that were resolved from your click:

- The first level groups features by their **AIXM feature type**.
- The second level lists the **individual features** in each group, labelled with a cleaned-up
  description. The order matches the order of the layers on the map.

Selecting a feature in the tree **highlights it on the map**, so you can see which feature you are
looking at.

### Property detail (bottom)

Below the tree is the detail area for the selected feature. At the top is a **breadcrumb bar**; below
it is a grid of the feature's properties, shown as name / value rows (including lists and geometry
shapes).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-properties.png
save to:   docs/assets/screenshots/feature-info-properties.png
scenario:  With Feature Info open and a feature selected, scroll the property
           detail so a mix of property types is visible - including a coordinate
           row shown in DMS (for example "Lat : 40°07'24.56" N").
app state: Feature Info open on an AIXM feature with several properties, including
           a coordinate.
capture:   The property detail area, framed to show the name/value rows and a DMS
           coordinate row.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The property detail grid showing name/value rows and a coordinate in DMS](../assets/screenshots/feature-info-properties.png){ width="500" }
  <figcaption>Each property is shown as a read-only name/value row.</figcaption>
</figure>

## Coordinates and geometry

- **Coordinates** are shown in **degrees-minutes-seconds (DMS)**, for example
  `Lat : 40°07′24.56″ N`. The panel forces DMS display regardless of the app's coordinate-format
  setting.
- **Geometry** (lines and polygons) is shown as text, with a format dropdown to switch between
  **GeoJSON** (the default) and **WKT**, plus a **Copy to Clipboard** button. The geometry text is
  read-only - you can copy it, but not edit it.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-geometry.png
save to:   docs/assets/screenshots/feature-info-geometry.png
scenario:  Open a feature that has line or polygon geometry in Feature Info and
           scroll to its geometry property. Show the format dropdown (GeoJSON /
           WKT) and the Copy to Clipboard button.
app state: Feature Info open on an AIXM feature with line/polygon geometry.
capture:   The geometry property block - the GeoJSON/WKT text, the format
           dropdown, and the Copy to Clipboard button.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A geometry property shown as GeoJSON text with a format dropdown and Copy to Clipboard button](../assets/screenshots/feature-info-geometry.png){ width="500" }
  <figcaption>Geometry is shown as GeoJSON or WKT, with a Copy to Clipboard button.</figcaption>
</figure>

## Navigating between features

AIXM features point at one another, and Feature Info lets you follow those links:

- **Reference rows** appear as **link buttons**. Clicking a reference resolves the target feature and
  navigates to it. If that feature is already in the features tree, the panel jumps straight to it.
- The **breadcrumb bar** at the top of the detail area records the path you have followed. The root
  is shown with a home icon (⌂) and each step you followed into a reference is a clickable crumb
  (🔗). Click a crumb to jump back to that point.
- A **Back** button steps back one level along the breadcrumb.

This makes it easy to drill from one feature into the features it references and then retrace your
steps.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-breadcrumb.png
save to:   docs/assets/screenshots/feature-info-breadcrumb.png
scenario:  In Feature Info, click a reference (link) row, then another, so the
           breadcrumb bar shows several steps. Frame the breadcrumb with the root
           (home) crumb, the nested (link) crumbs and the Back button.
app state: Feature Info open; you have followed at least two references so the
           breadcrumb has multiple crumbs.
capture:   The breadcrumb bar with multiple crumbs and the Back button, plus the
           current feature's reference link rows below it.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The breadcrumb bar showing a followed path of references with a Back button](../assets/screenshots/feature-info-breadcrumb.png){ width="500" }
  <figcaption>Follow reference links and use the breadcrumb (or Back) to retrace your path.</figcaption>
</figure>

## See also

- [Table of Attributes](table-of-attributes.md) - open a feature here from a table row's *Open
  Feature Editor*.
- For changing a feature's **style** (colour, line, marker), see the styling pages and the **Feature
  Properties** window - that is a different tool from Feature Info.

<!-- SHOTLIST: feature-info-overview.png | feature-info-properties.png | feature-info-geometry.png | feature-info-breadcrumb.png -->
