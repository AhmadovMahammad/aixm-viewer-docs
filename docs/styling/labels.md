# Labels

A layer can show **text labels** on the map, drawn from each feature's **name**. This page explains
the two kinds of label rendering AixmViewer uses, how to turn labels on for a layer, and the
per-layer **Show Labels** control.

## What labels show

When labels are enabled for a layer, AixmViewer reads each feature's `name` attribute and draws that
text on the map next to the feature. Features without a name produce no label. Labels are placed at
the feature's centroid, lifted slightly upward so the text sits just above the point.

The label text is navy on a white halo (a 3-pixel outline) so it stays readable over any base map.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      labels-on-map.png
save to:   docs/assets/screenshots/labels-on-map.png
scenario:  Enable Show Labels for an AIXM layer that has named features, then zoom
           so several labels are visible on the map.
app state: An AIXM dataset with named features; labels turned on for that layer.
capture:   The map area showing on-map text labels next to features.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Named AIXM features with text labels on the map](../assets/screenshots/labels-on-map.png){ width="760" }
  <figcaption>Labels are drawn from each feature's <code>name</code>.</figcaption>
</figure>

## Two kinds of label rendering

AixmViewer has two label renderers. They look similar, but they handle crowding very differently.

### Default labels (collision-avoiding)

The default on-map labels are **collision-avoiding**. As labels are placed, AixmViewer keeps track of
the screen rectangles already used. If a new label would **overlap** one that is already drawn, it is
**skipped** rather than drawn on top. This keeps the map readable when many features sit close
together - you see the labels that fit, not an unreadable pile of overlapping text.

The set of placed labels is recalculated whenever you zoom or pan, so the labels that survive change
naturally as you move around and as features spread apart or bunch up.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      labels-collision-avoidance.png
save to:   docs/assets/screenshots/labels-collision-avoidance.png
scenario:  Zoom out over a dense cluster of named features with labels enabled so
           that some labels are hidden to avoid overlap (the map stays readable
           rather than showing a wall of text).
app state: An AIXM dataset with many closely-spaced named features; labels on.
capture:   The map area showing a dense area where overlapping labels are hidden.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A dense area where overlapping labels are hidden to stay readable](../assets/screenshots/labels-collision-avoidance.png){ width="760" }
  <figcaption>Default labels hide one another when they would overlap.</figcaption>
</figure>

### Rotated labels

The second renderer draws **rotated labels** at an angle. These are used where the label should
follow an orientation - for example the [Measure tool](../map/measure.md), where a distance label is
drawn along the measured line. Rotated labels are bold and use the same navy-on-halo styling, but
they have **no collision avoidance**: every rotated label is always drawn, even if it overlaps
another. This is the right behaviour for the small, deliberate set of labels that need an angle.

!!! note "Which one you get"
    You do not choose between the two renderers. Turning on labels for a layer uses the default,
    collision-avoiding renderer. Rotated labels are produced internally by features such as the
    measure tool.

## Turning labels on for a layer

Labels are a per-layer setting.

1. Open **Layer Properties** for the layer.
2. On the **General** tab, enable the **label settings**.
3. Optionally set the **minimum** and **maximum visible resolution** so labels only appear within a
   chosen zoom range - for example, hide labels when zoomed far out and show them once you zoom in.

Only layers that are **enabled** and have **label rendering turned on** contribute labels to the map.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      labels-layer-settings.png
save to:   docs/assets/screenshots/labels-layer-settings.png
scenario:  Open Layer Properties ▸ General for an AIXM layer and show the label
           settings, including the minimum/maximum visible resolution fields.
app state: An AIXM dataset loaded; Layer Properties open on the General tab.
capture:   The General tab label settings (a crop of the dialog).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The label settings on the Layer Properties General tab](../assets/screenshots/labels-layer-settings.png){ width="620" }
  <figcaption>Enable labels and set their visible-resolution range on the General tab.</figcaption>
</figure>

### The Show Labels menu item

Each layer also has a **Show Labels** item in its menu, which toggles that layer's labels on or off
directly without opening Layer Properties. This is the quick way to flip labels for a single layer
while you work.

!!! tip "Labels follow the layer"
    If you turn a layer off, its labels disappear with it - labels only show for layers that are
    currently enabled. See [Layers](../data/layers.md) for the layer controls.

<!-- SHOTLIST: labels-on-map.png | labels-collision-avoidance.png | labels-layer-settings.png -->
