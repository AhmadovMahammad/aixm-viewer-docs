# Filtering

Filtering lets you narrow an AIXM layer down to just the features you care about, based on their
attribute values. A filter hides non-matching features on the map and removes them from the
layer's attribute table. This page explains the **Filter** tab, how conditions and groups
combine, and what happens when a filter is active.

!!! warning "AIXM layers only"
    Filtering works against feature **attributes**, so it is available only for AIXM
    feature-type layers. [Shapefile and GeoJSON](shapefile-geojson.md) layers carry no
    attributes, so the **Filter** tab is disabled for them. See
    [AIXM Data](aixm.md) for why.

## Opening the Filter tab

1. Right-click an AIXM layer in the **Layers** panel and choose **Properties**.
2. Select the **Filter** tab.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      filter-tab-groups.png
save to:   docs/assets/screenshots/filter-tab-groups.png
scenario:  Open an AIXM layer's Properties and switch to the Filter tab. Build two
           filter groups so the tab strip shows more than one group and the "OR"
           badge appears between them. Inside a group, add two or more conditions
           (an attribute property + a value each) so the AND combination is visible.
app state: An AIXM layer with Properties open on the Filter tab; two filter groups,
           each with conditions.
capture:   The Filter tab content (the group tab strip with the OR badge, and the
           conditions inside the selected group).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Filter tab showing two filter groups separated by an OR badge, each holding conditions](../assets/screenshots/filter-tab-groups.png){ width="480" }
  <figcaption>The Filter tab: conditions combine with AND inside a group; groups combine with OR.</figcaption>
</figure>

## Filter groups and conditions

The **Filter** tab is organised as a strip of **filter groups**, shown as a tab strip. Each
group holds one or more **conditions**, and each condition is an **attribute property** paired
with a **value** to match.

The two levels combine like this:

- **Within a group**, all conditions are combined with **AND** - a feature must satisfy *every*
  condition in the group to match it.
- **Between groups**, the groups are combined with **OR** - a feature matches the filter if it
  satisfies *any* group. An **OR** badge is shown between the groups to make this clear.

In other words, a filter is an OR of groups, where each group is an AND of conditions. This lets
you express requests such as "*airspaces of type A above this level*, **or** *airspaces of type
B*".

### Adding and deleting groups

- Use the control on the group tab strip to **add** a new group.
- To **delete** a group, remove it from the tab strip. AixmViewer **asks you to confirm** before
  deleting a group.

## Applying a filter

When you confirm the dialog with **OK**, AixmViewer builds the filter from your groups and
conditions and applies it to the layer. An **empty** filter - no conditions - means *no filter*:
the layer shows all of its features.

## What an active filter does

While a filter is active on a layer:

- **The map hides non-matching features.** Only features that match the filter are drawn.
- **The attribute table is narrowed too.** Features that do not match are excluded from that
  layer's [Table of Attributes](table-of-attributes.md), so the table and the map stay in
  agreement.
- **The layer row shows a filter icon.** In the **Layers** panel, an accent-coloured filter
  icon appears on the layer's row for as long as a filter is active, so you can tell at a glance
  which layers are filtered.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      filter-active-indicator.png
save to:   docs/assets/screenshots/filter-active-indicator.png
scenario:  Apply a filter to an AIXM layer (OK on the Filter tab). Back in the
           Layers panel, the layer's row now shows the accent-coloured filter icon.
           Frame the map and the layer row together so the reduced set of features
           and the filter icon are both visible.
app state: An AIXM layer with an active filter; the map showing the filtered result.
capture:   The Layers panel layer row (with its filter icon) and ideally the map
           beside it showing only matching features.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A layer row showing the active-filter icon, with the map drawing only matching features](../assets/screenshots/filter-active-indicator.png){ width="760" }
  <figcaption>An active filter shows a filter icon on the layer row and hides non-matching features.</figcaption>
</figure>

## Clearing a filter

To remove a filter, open the **Filter** tab again and delete its conditions (or its groups) so
the filter is empty, then confirm with **OK**. The filter icon disappears from the layer row and
all of the layer's features return to the map and the attribute table.

## Where to go next

- [Importing & Managing Layers](layers.md) - the Layer Properties dialog and the **Filter** tab.
- [Table of Attributes](table-of-attributes.md) - the table a filter narrows.
- [AIXM Data](aixm.md) - why only AIXM layers can be filtered.

<!-- SHOTLIST: filter-tab-groups.png | filter-active-indicator.png -->
