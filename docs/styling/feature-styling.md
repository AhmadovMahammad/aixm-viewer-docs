# How Feature Styling Works

AixmViewer draws every AIXM feature using a set of **style rules**. This page explains the model
behind those rules - how a feature's appearance is decided, how attribute-driven conditions let one
feature type look different depending on its data, where the rules are stored, and how sensible
defaults are produced for anything you have not styled yet. Once you understand this model, the
[Style Editors](style-editors.md) will make sense.

## The big picture

Each AIXM **feature type** (an aerodrome reference point, an airspace boundary, a runway, and so on)
has its own styling. Within a feature type, styling is organised by **geometry path** - the named
piece of geometry a feature exposes (for example `ARP.Geo` for an aerodrome reference point, or
`AviationBoundary.Geo` for an airspace boundary). A single feature type can have several geometry
paths, each styled independently.

For every geometry path there is:

- a **base style** - the default look for that path, and
- an optional ordered list of **conditions** - attribute-driven overrides that change the look when
  a feature's data matches a rule.

When the map needs to draw a feature, AixmViewer looks at its type and geometry path, evaluates the
conditions in order, and uses the **first** condition that matches. If no condition matches, the
**base style** is used.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-styling-overview.png
save to:   docs/assets/screenshots/feature-styling-overview.png
scenario:  Load an AIXM dataset that contains aerodrome reference points (ARP) and
           airspace boundaries so the map shows differently-styled point and polygon
           features at once.
app state: An AIXM dataset loaded; default theme; map zoomed so several feature
           types are visible together.
capture:   The map area showing a mix of styled AIXM features (points and polygons).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![A map showing AIXM features drawn with their per-type styles](../assets/screenshots/feature-styling-overview.png){ width="760" }
  <figcaption>Each AIXM feature type is drawn from its own style rules.</figcaption>
</figure>

## Base style plus conditions

A condition is an **attribute-equality** test. It names an attribute on the feature (for example its
`Type`) and a value to compare against (for example `HP`). If the feature's attribute equals that
value, the condition's style is used instead of the base style. The comparison is **case-insensitive**.

Conditions are evaluated **in order**, and the **first match wins**. This means the order of
conditions matters: put the more specific rules first. If none of the conditions match, the feature
falls back to the base style.

!!! example "One feature type, several looks"
    An aerodrome reference point (`ARP.Geo`) might have a blue square as its **base** style, with
    two conditions on the `Type` attribute: `Type = HP` draws a purple circle, and `Type = AH`
    draws a blue circle. A reference point whose `Type` is neither `HP` nor `AH` simply uses the
    blue-square base.

This is the whole conditional model: **one base style per geometry path, plus an ordered list of
attribute-equality overrides, first match wins.**

## How styles are stored

All feature styling lives in a single configuration file, `styles.json`. It is a list of rules, one
entry per feature type. Each entry holds the feature type's geometry paths, and each path holds its
base style (a point, line or fill symbol) and its list of conditions.

Colours in `styles.json` may be written either as `rgba(...)` literals or as hex values
(`#RRGGBB` or `#AARRGGBB`), and named colours are also understood. You do not normally edit this
file by hand - the [Style Editors](style-editors.md) read and write it for you - but it is useful
to know that your styling is saved there.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      styles-json-and-render.png
save to:   docs/assets/screenshots/styles-json-and-render.png
scenario:  Open styles.json in a text editor next to the app, showing an ARP rule
           (base style plus Type=HP / Type=AH conditions), with the matching ARP
           points rendered on the map.
app state: An AIXM dataset with aerodrome reference points loaded.
capture:   A side-by-side (or stacked) crop of the styles.json rule and the map
           points it produces.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The styles.json rule for ARP points and the points it renders](../assets/screenshots/styles-json-and-render.png){ width="760" }
  <figcaption>A rule in <code>styles.json</code> and the features it draws.</figcaption>
</figure>

## Automatic defaults for unstyled geometry

You never have to style every path before data will draw. When AixmViewer meets a geometry path that
has no rule in `styles.json`, it **generates a default on the fly**, marks it enabled, and caches it
so the look is stable for the rest of the session.

Defaults are chosen by the **kind** of geometry, after classifying it:

| Geometry kind | Classified from | Default look |
| --- | --- | --- |
| **Point** | Point, MultiPoint | Blue marker, fill `#2196F3` (semi-transparent), darker `#1976D2` outline |
| **Line** | LineString, MultiLineString, LinearRing | `#1976D2` stroke, width 2 |
| **Polygon** | Polygon, MultiPolygon | Semi-transparent `#2196F3` fill, `#1976D2` outline, width 1.5 |
| **Unsupported** | anything else | Not drawn |

This is why a freshly loaded dataset already looks reasonable: any path you have not touched is
rendered with the default for its geometry kind until you style it yourself.

!!! info "Transparent fills stay clickable"
    If you make a polygon fill fully transparent, AixmViewer nudges its alpha just enough to keep the
    shape faintly **hit-testable**. The fill is effectively invisible, but you can still click inside
    the polygon to select it and open its info. Outlines and labels are unaffected.

## Hidden features

A feature that has been hidden is simply **not drawn** - hiding takes priority over any style rule.
Hiding is about visibility, not appearance; see the layer and feature controls for how to hide and
show features.

## What is not covered by per-type styling

Per-feature-type styling applies to **AIXM** data only. Imported **shapefile** and **GeoJSON**
layers do **not** use this geometry-path / condition model - they are styled as ordinary vector
layers, not by AIXM feature type. Keep that in mind when you mix AIXM data with imported vector
files in the same workspace.

!!! note "Where to change the look"
    This page describes the model. To actually change colours, patterns, widths and markers, use the
    [Style Editors](style-editors.md). To turn on and tune on-map text labels, see
    [Labels](labels.md).

<!-- SHOTLIST: feature-styling-overview.png | styles-json-and-render.png -->
