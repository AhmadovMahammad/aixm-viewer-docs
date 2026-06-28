# Importing & Managing Layers

The **Layers** panel is the control centre for everything on the map. From here you import
data, decide what is shown, set the drawing order, style and filter individual layers, and open
their attribute tables. This page documents the whole panel - its toolbar, its search box, the
layer tree, every layer operation, and the Layer Properties dialog.

The **Layers** panel is docked on the left of the window and is always open.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      layers-panel-overview.png
save to:   docs/assets/screenshots/layers-panel-overview.png
scenario:  Load an AIXM dataset (so you get a group with several feature-type
           layers) and import one Shapefile/GeoJSON (so a flat layer is also
           present). Expand the AIXM group and expand one AIXM layer's style
           swatches. The toolbar, search box and layer tree should all be visible.
app state: An AIXM group + at least one flat simple layer; one AIXM layer expanded
           to show its style swatches.
capture:   The whole Layers panel, top to bottom (toolbar, search box, tree).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Layers panel showing the toolbar, search box and a layer tree with a group, AIXM layers and a flat layer](../assets/screenshots/layers-panel-overview.png){ width="760" }
  <figcaption>The Layers panel: toolbar on top, a search box, then the layer tree.</figcaption>
</figure>

## The toolbar

A row of icon buttons sits at the top of the panel. Each has a tooltip.

| Button | Tooltip | What it does |
| --- | --- | --- |
| Folder | **Open AIXM File** | Opens a file picker. A `.xml` file is parsed as AIXM and opens the import dialog; a `.shp`, `.geojson` or `.json` file is imported directly as a flat layer. A *Parsing…* overlay is shown while a file loads. |
| Full-extent | **Zoom to Full Extent** | Zooms and pans the map so that all visible layers fit in view. |
| Eye | **Show all / Hide all layers** | A toggle. It turns every top-level layer on or off at once; the icon and tooltip flip between *Show layers* and *Hide layers*. |
| Up arrow | **Move Up** | Moves the selected layer up one position (drawn later / nearer the top). |
| Down arrow | **Move Down** | Moves the selected layer down one position. |
| Eraser | **Clear All Highlights** | Removes every highlight from the map (see [Highlighting](#highlighting)). |

!!! note "Move Up / Move Down need a selection"
    The **Move Up** and **Move Down** buttons act on the **currently selected** layer in the
    tree and are disabled when the move is not allowed - for example you cannot move a layer
    above a protected system layer, and system/base-map layers cannot be moved at all.

## The search box

Below the toolbar is a **search box** (watermark *Search layers…*). Type into it to filter the
tree by layer name. Matching is case-insensitive and matches any layer whose name contains your
text. A group stays visible if **any** of its child layers match, so you can find a feature type
without first expanding its group. Clear the box to show everything again.

## The layer tree

The tree lists everything on the map. Items are expanded by default. There are **three kinds of
row**, drawn differently according to what the layer is.

### 1. AIXM feature-type layer

A layer that came from an AIXM file. Its row carries the most controls:

- a **visibility toggle** to show or hide the layer;
- the layer **name**;
- a **feature-count pill** showing how many features it holds;
- a **filter icon** (accent-coloured) that appears only while an [attribute filter](filtering.md)
  is active on the layer;
- an **expander chevron** that reveals a row of **style swatches** - one small thumbnail per
  geometry path / symbol. The swatches are shown expanded by default; use the chevron to fold
  them away.

!!! note "Attribute-only AIXM layers look different"
    An AIXM feature type with **no geometry** (see [AIXM Data](aixm.md#attribute-only-feature-types))
    is shown with a table icon and its name only - no visibility toggle and no style swatches,
    because there is nothing to draw. You can still open its attribute table.

### 2. Flat "simple" layer

A layer imported from a [Shapefile or GeoJSON](shapefile-geojson.md) file. Its row is minimal:
a **visibility toggle**, the **name** and a **feature-count pill**. It has no filter icon and no
style swatches, because these layers carry geometry only.

### 3. Group

A **group** gathers all the feature-type layers from one AIXM source under a single parent row.
Its row has a **visibility toggle** and the group **name**. Toggling the group cascades to all of
its children - turning the group off hides every layer inside it.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      layers-three-row-types.png
save to:   docs/assets/screenshots/layers-three-row-types.png
scenario:  Arrange the tree so all three row types are visible together: an AIXM
           group (parent), an expanded AIXM feature-type layer (with count pill,
           filter icon if a filter is active, and a style-swatch strip), and a flat
           simple layer. A crop is fine.
app state: One AIXM group with children + one flat simple layer.
capture:   A vertical crop of the tree showing a group row, an AIXM layer row
           (with swatches) and a simple layer row, one under another.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The three layer row types: a group, an AIXM feature-type layer with swatches, and a flat simple layer](../assets/screenshots/layers-three-row-types.png){ width="520" }
  <figcaption>The three row types: group, AIXM feature-type layer (with style swatches) and flat simple layer.</figcaption>
</figure>

## Layer operations

### Add a layer

Use the **Open AIXM File** toolbar button. AIXM `.xml` files open the import dialog where you
choose feature types; other supported files are imported directly. See [AIXM Data](aixm.md) and
[Shapefile & GeoJSON Data](shapefile-geojson.md).

### Remove a layer or group

Right-click a layer and choose **Remove layer**, or right-click a group and choose **Remove
group**. AixmViewer **asks you to confirm** first. Removing a layer also closes its properties
dialog and its attribute table; removing a group removes every layer inside it and forgets the
source.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      layers-remove-confirm.png
save to:   docs/assets/screenshots/layers-remove-confirm.png
scenario:  Right-click an AIXM layer (or a group) and choose Remove layer / Remove
           group. The confirmation dialog appears asking you to confirm.
app state: At least one removable (non-system) layer or group present.
capture:   The confirmation dialog only.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A confirmation dialog asking whether to remove the layer](../assets/screenshots/layers-remove-confirm.png){ width="420" }
  <figcaption>Removing a layer or group asks for confirmation first.</figcaption>
</figure>

!!! note "System and base-map layers are protected"
    The base map and other internal system layers cannot be moved, and their **Remove** menu
    items are hidden. Two overlay layers (the highlight layer and the label layer) are always
    kept on top of everything else.

### Rename a layer

There is no inline rename in the tree. Open **Properties** (context menu) and edit the **Name**
field on the **General** tab. See [Layer Properties](#the-layer-properties-dialog) below.

### Reorder layers

Select a layer and use **Move Up** / **Move Down** in the toolbar. The new order is mirrored to
the map's drawing order, so moving a layer up draws it nearer the top. You cannot move a layer
above a protected system layer.

### Group membership ("Manage layers")

Groups are created automatically when you import an AIXM file - there is no separate *group* or
*ungroup* command. To change which feature types a group contains, right-click the group and
choose **Manage layers**. This re-opens the AIXM import dialog, pre-filled from the group, so you
can add feature types to it or take them away.

### Toggle visibility

Click a row's **visibility toggle** to show or hide that layer. Toggling a **group** cascades to
all its children. A group's context menu also offers **Show all layers** and **Hide all layers**,
and the toolbar **Show/Hide all** button affects every top-level layer at once.

### Show labels

For an AIXM layer, the context menu has a **Show labels** item (with a checkmark when on). It
toggles label rendering for that layer. The label text, and the zoom range over which labels
appear, are configured on the **General** tab of Layer Properties.

### Expand style swatches

Click the **chevron** on an AIXM layer row to fold or unfold its strip of style swatches. Each
swatch is a small thumbnail of how one geometry path is drawn; hover a swatch to see its name.

### Context menu summary

The right-click menu differs by row type:

| Row type | Menu items |
| --- | --- |
| **AIXM feature-type layer** | Zoom to layer · Open attribute table · Show labels · Remove layer · Properties |
| **Flat simple layer** | Zoom to layer · Remove layer · Properties |
| **Group** | Zoom to group · Show all layers · Hide all layers · Manage layers · Remove group |

!!! note
    For system layers, *Zoom* and *Open attribute table* are disabled and *Remove* is hidden.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      layers-context-menus.png
save to:   docs/assets/screenshots/layers-context-menus.png
scenario:  Right-click an AIXM feature-type layer to open its context menu (Zoom to
           layer, Open attribute table, Show labels, Remove layer, Properties).
app state: An AIXM group with feature-type layers loaded.
capture:   The AIXM layer's open context menu (the layer row plus the menu).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The right-click context menu of an AIXM feature-type layer](../assets/screenshots/layers-context-menus.png){ width="420" }
  <figcaption>Each row type has its own right-click menu.</figcaption>
</figure>

## The Layer Properties dialog

Open **Properties** from any layer's context menu. The dialog title is *{Layer name} -
Properties*. It has up to three tabs and an **OK** / **Cancel** footer. **OK** applies your
changes; **Cancel** discards them.

!!! warning "Symbols and Filter apply to AIXM layers only"
    The **Symbols** and **Filter** tabs are enabled only for AIXM feature-type layers. For a
    flat [simple layer](shapefile-geojson.md) they are disabled - only the **General** tab
    applies.

### General tab

Available for every layer.

| Control | What it does |
| --- | --- |
| **Name** | Renames the layer (the only place to rename). |
| **Opacity** | A slider from 0 to 1 (in steps of 0.05) setting how transparent the layer is drawn. |
| **Labels** | A switch (in the section header) that turns label rendering on or off. |
| **Min resolution** | The lower end of the zoom range over which labels are shown. Enabled only when labels are on. |
| **Max resolution** | The upper end of the zoom range over which labels are shown. Enabled only when labels are on. |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      layer-properties-general.png
save to:   docs/assets/screenshots/layer-properties-general.png
scenario:  Right-click a layer, choose Properties, and stay on the General tab.
           Make sure the Name field, Opacity slider, the Labels switch and the two
           resolution sliders are visible.
app state: Any layer with Properties open on the General tab.
capture:   The Layer Properties dialog window, General tab.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The General tab of the Layer Properties dialog with name, opacity and label settings](../assets/screenshots/layer-properties-general.png){ width="480" }
  <figcaption>The General tab: name, opacity and label settings (with a label zoom range).</figcaption>
</figure>

### Symbols tab

AIXM layers only. This tab is a master/detail editor for the layer's styles. The list page shows
one row per style preview - an **enable checkbox** (for geometry-path styles), a small
**thumbnail**, the style **name** and an **edit chevron**. Opening a style shows an editor whose
controls match the geometry kind (point, line or fill). Turning a geometry path's checkbox off
removes that path's features from the map. Full details are in [Styling](../styling/feature-styling.md).

### Filter tab

AIXM layers only. This tab builds a per-layer attribute filter - see [Filtering](filtering.md).

## Highlighting

AixmViewer can **highlight** features in a distinct colour on top of everything else. Highlights
appear when you click a row in a [Table of Attributes](table-of-attributes.md) or open a feature
in the feature editor, so you can find the matching feature on the map. To clear them all, use
the **Clear All Highlights** (eraser) button in the toolbar.

## Where to go next

- [Filtering](filtering.md) - narrow an AIXM layer to matching features.
- [Styling](../styling/feature-styling.md) - the **Symbols** tab in detail.
- [Table of Attributes](table-of-attributes.md) - inspect feature attributes.

<!-- SHOTLIST: layers-panel-overview.png | layers-three-row-types.png | layers-remove-confirm.png | layers-context-menus.png | layer-properties-general.png -->
