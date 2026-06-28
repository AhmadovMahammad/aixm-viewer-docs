# The Table of Attributes

The **Table of Attributes** is a spreadsheet-style view of a layer's features. It lists one row per
feature and one column per attribute, so you can scan, sort, search and act on the underlying AIXM
data without clicking each feature on the map. This page explains how to open it, what its columns
mean, and every tool in its toolbar and row menu.

!!! warning "Built for AIXM layers only"
    The Table of Attributes is designed for **AIXM** datasets. If you open it on a shapefile or
    GeoJSON layer, the table appears but the grid is **empty** - these flat layers carry no AIXM
    attributes for the table to display. The menu item stays enabled, so an empty grid is expected
    behaviour, not an error.

## Opening the table

You open a table from the **Layers** panel:

1. In the **Layers** panel, find the layer whose features you want to inspect.
2. Open the layer's context menu (the layer's menu button, or right-click the layer).
3. Choose **Open Attribute Table...**.

The table opens as a new tab docked along the **bottom** of the window. The tab is labelled with the
**layer's name**, so you can tell several tables apart.

!!! tip "One tab per layer"
    Each layer opens its **own** bottom tab. You can have several attribute tables open at once -
    open the table on as many layers as you like and switch between the tabs at the bottom.

!!! note "The table is a snapshot"
    When you open the table it loads a **snapshot** of the layer's features as they are *at that
    moment*, and it respects the layer's active filter (only filtered-in features appear). The table
    does **not** update live. If you change the layer's filter or its data after opening the table,
    close the tab and open it again to refresh. Closing a layer (or its source) automatically closes
    any attribute tables opened from it.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      attribute-table-overview.png
save to:   docs/assets/screenshots/attribute-table-overview.png
scenario:  Load an AIXM dataset. In the Layers panel, open a feature layer's
           context menu and choose "Open Attribute Table...". Let the bottom tab
           populate with rows.
app state: An AIXM dataset loaded with at least one feature layer; the attribute
           table docked at the bottom with rows visible.
capture:   The whole bottom-docked table tab - its toolbar, the column headers
           (ValidTime, Seq&Corr, attribute columns, geometry column) and several
           data rows, including the row count.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Table of Attributes docked at the bottom of the window with AIXM columns and rows](../assets/screenshots/attribute-table-overview.png){ width="820" }
  <figcaption>The Table of Attributes opens as a bottom tab named after the layer.</figcaption>
</figure>

## What the columns are

The table builds its columns from the AIXM feature data, in this order:

| Column | Contents |
| --- | --- |
| **ValidTime** | The feature's validity, shown as a formatted date or date range. |
| **Seq&Corr** | The feature's sequence and correction numbers. |
| One column **per AIXM attribute** | Every AIXM field property of the feature gets its own column (the internal `Id` is excluded). |
| One column **per geometry path** | Each geometry of the feature gets a column, shown in a monospace font. A single point is formatted as readable coordinates; any more complex geometry (a line, polygon or multi-part shape) shows the literal text **`COMPLEX`** instead of full coordinates. |

!!! info "Why some geometry cells say COMPLEX"
    The table can format a single point inline, but it does not try to print full line or polygon
    coordinates in a cell. For those, the cell reads `COMPLEX` - to see the actual geometry, open the
    feature in the [Feature Info](feature-info.md) panel, where geometry is shown as GeoJSON or WKT.

## Choosing which columns to show

AIXM features can have many attributes, so you can hide the columns you do not need.

1. In the table's toolbar, click the **Manage columns visibility** button (the filter icon).
2. The **COLUMNS VISIBILITY** dialog opens, listing every column with a checkbox.
3. Tick the columns you want to keep, untick the ones to hide. Use **Select All** / **Deselect All**
   to toggle the whole list at once.
4. Click **OK** to rebuild the table with your chosen columns, or **Cancel** to discard the change.

!!! note "At least one column is required"
    **OK** is **disabled** until at least one column is ticked. If you deselect everything, the dialog
    shows the hint *"Select at least one column"* and will not let you continue until you tick one.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      attribute-table-columns-visibility.png
save to:   docs/assets/screenshots/attribute-table-columns-visibility.png
scenario:  With an attribute table open, click the "Manage columns visibility"
           (filter) toolbar button. Optionally deselect all columns so the OK
           button is shown disabled with the "Select at least one column" hint.
app state: Attribute table open on an AIXM layer; COLUMNS VISIBILITY dialog open.
capture:   The COLUMNS VISIBILITY dialog only - the scrollable checkbox list, the
           Select All / Deselect All control, and the OK / Cancel buttons.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The COLUMNS VISIBILITY dialog with a checkbox list and Select/Deselect All](../assets/screenshots/attribute-table-columns-visibility.png){ width="420" }
  <figcaption>Pick which columns the table shows; OK needs at least one column ticked.</figcaption>
</figure>

## Working with rows and columns

The grid is **read-only** - you cannot type into cells - but you can rearrange it to read it more
easily:

- **Sort** by a column by clicking its header (click again to reverse the order).
- **Reorder** columns by dragging a column header sideways.
- **Resize** a column by dragging the edge of its header.
- **Select a row** by clicking it. Only **one** row can be selected at a time. Selecting a row does
  nothing to the map on its own - it simply enables the **Zoom** and **Open Feature Editor** toolbar
  buttons for that feature.

### Searching the table

To find a value quickly:

1. Click the **search** button in the toolbar, or press ++ctrl+f++.
2. Type your text. The search is a **case-insensitive substring** match across the **visible**
   columns, so the rows narrow as you type.
3. The table shows a **filtered count out of the total** (for example, how many of all rows match).
4. Press ++esc++ (or close the search box) to clear the search and show all rows again.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      attribute-table-search.png
save to:   docs/assets/screenshots/attribute-table-search.png
scenario:  With an attribute table open, press Ctrl+F and type a value that
           matches some rows so the grid filters down.
app state: Attribute table open on an AIXM layer; the in-table search box open
           with a query typed and the filtered/total count visible.
capture:   The table's search box with the typed query and the "filtered of
           total" count, plus the filtered rows below it.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The in-table search filtering rows and showing a filtered-of-total count](../assets/screenshots/attribute-table-search.png){ width="760" }
  <figcaption>Press Ctrl+F to search the visible columns; the count shows matches out of the total.</figcaption>
</figure>

## Acting on a feature

The table links rows back to the map. Use the toolbar buttons or a row's context menu (right-click a
row):

| Action | Where | What it does |
| --- | --- | --- |
| **Zoom to Feature** | Toolbar (with a row selected) and row menu | Zooms the map to the feature's extent and highlights it. |
| **Open Feature Editor** | Toolbar (with a row selected) and row menu | Opens the feature in the [Feature Info](feature-info.md) panel. |
| **Toggle Highlight** | Row menu | Highlights the feature on the map in **cyan**. Toggle it again to remove the highlight. |
| **Clear All Highlights** | Toolbar | Removes every highlight at once. |

!!! tip "Highlight more than one feature"
    Unlike row *selection* (which is limited to one row), **Toggle Highlight** can mark **several**
    features at once. Highlighted rows are tinted translucent cyan in the table, and the matching
    features glow cyan on the map. Use **Clear All Highlights** in the toolbar to reset them.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      attribute-table-highlight.png
save to:   docs/assets/screenshots/attribute-table-highlight.png
scenario:  With an attribute table open, right-click a few rows and choose
           "Toggle Highlight" on each so multiple rows are highlighted cyan and
           the matching features glow cyan on the map.
app state: AIXM layer with the attribute table open; several rows highlighted.
capture:   Both the map (with the cyan-highlighted features) and the table tab
           (with the cyan-tinted rows), so the link between them is visible.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Several table rows tinted cyan with their features highlighted cyan on the map](../assets/screenshots/attribute-table-highlight.png){ width="820" }
  <figcaption>Toggle Highlight marks rows in the table and their features on the map in cyan.</figcaption>
</figure>

!!! warning "No export"
    The Table of Attributes is for viewing only. There is **no export, save or copy-to-file**
    function - you cannot write the grid out to CSV or any other format from here.

## See also

- [Feature Info](feature-info.md) - open a single feature to inspect all its attributes and geometry.
- [Layers](layers.md) - manage layers, filters and the menu that opens the table.

<!-- SHOTLIST: attribute-table-overview.png | attribute-table-columns-visibility.png | attribute-table-search.png | attribute-table-highlight.png -->
