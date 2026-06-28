# Built-in Themes

This page catalogues every theme that ships with AixmViewer: the two built-in palettes (**Default
Light** and **Default Dark**) and the bundled custom **flavor** themes. For how to switch between
them, see [Theming Overview](overview.md); to make your own, see
[Creating a Custom Theme](custom-themes.md).

## The built-in themes

Two themes are built into the app itself. They have no file on disk and cannot be removed - they are
always at the top of the [Theme picker](overview.md) list.

| Name | Light/Dark | Accent | Description |
| --- | --- | --- | --- |
| **Default Light** | Light | Navy `#00437f` | The standard light palette: navy accent on a white / off-white surface with dark text. |
| **Default Dark** | Dark | Navy `#00437f` | The standard dark palette: the same navy accent on dark grey (`#202020`) surfaces with light text. |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      theme-default-light.png
save to:   docs/assets/screenshots/theme-default-light.png
scenario:  Open the Theme picker and select Default Light, then close the picker.
app state: An AIXM dataset loaded so panels and the map are visible; Default Light
           theme active.
capture:   The whole main window so the light palette (white surfaces, navy accent)
           is clearly visible.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The app under the Default Light theme](../assets/screenshots/theme-default-light.png){ width="760" }
  <figcaption>Default Light - navy accent on white surfaces.</figcaption>
</figure>

## Bundled custom flavors

AixmViewer also ships with a set of ready-made **flavor** themes that are seeded into your flavors
folder on first run. Each is a full palette override; all but **Daylight** are dark themes.

| Name | Light/Dark | Accent | Vibe |
| --- | --- | --- | --- |
| **Dracula** | Dark | `#BD93F9` violet | The classic Dracula scheme - purple accent on muted blue-grey surfaces. |
| **Rider Night** | Dark | `#3592C4` azure | JetBrains Rider's dark look - neutral graphite with a calm blue accent. |
| **Radar Green** | Dark | `#2DD4A7` teal/mint | Aviation radar-scope feel: phosphor green on near-black. |
| **High Contrast** | Dark | `#00437f` navy | Accessibility theme - pure black background, near-white text (`#EDEDED`) and brighter borders. |
| **Aero Dark** | Dark | `#3B82C4` steel blue | Aero-style cool blue on a deep navy (`#0E1722`) background. |
| **Night Amber** | Dark | `#FFB000` amber | Warm amber-on-black, an amber-CRT / night-mode look. |
| **Daylight** | Light | `#00437f` navy | The lone light flavor - clean white / cool-grey surfaces, navy accent and slate text. |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      theme-dracula.png
save to:   docs/assets/screenshots/theme-dracula.png
scenario:  Open the Theme picker and select Dracula, then close the picker.
app state: An AIXM dataset loaded so panels and the map are visible; Dracula theme
           active.
capture:   The whole main window so the dark Dracula palette (violet accent, blue-
           grey surfaces) is clearly visible.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The app under the Dracula flavor](../assets/screenshots/theme-dracula.png){ width="760" }
  <figcaption>Dracula - a representative dark flavor, violet accent on blue-grey.</figcaption>
</figure>

<!-- SCREENSHOT ----------------------------------------------------------------
file:      theme-night-amber.png
save to:   docs/assets/screenshots/theme-night-amber.png
scenario:  Open the Theme picker and select Night Amber, then close the picker.
app state: An AIXM dataset loaded so panels and the map are visible; Night Amber
           theme active.
capture:   The whole main window so the warm Night Amber palette (amber accent on
           near-black surfaces) is clearly visible.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The app under the Night Amber flavor](../assets/screenshots/theme-night-amber.png){ width="760" }
  <figcaption>Night Amber - a warm amber-on-black flavor, an amber-CRT / night-mode look.</figcaption>
</figure>

!!! note "A theme must be in the flavors folder to appear"
    Only theme files present in the app's flavors folder show up in the [Theme picker](overview.md).
    The bundled flavors are copied there automatically the first time you run the app. To add or
    edit themes yourself, see [Creating a Custom Theme](custom-themes.md) and
    [File Locations](../reference/file-locations.md).

!!! info "Bundled flavors are seeded only once"
    The bundled flavors are copied into your flavors folder on first run only; the app does not
    re-sync or prune them afterwards. If a later build adds a new bundled flavor, drop its file into
    the folder yourself and press **Reload** in the Theme picker.

## Download the bundled flavors

Each bundled flavor is a small `*.flavor.json` file. If you ever delete one, want to copy it onto
another machine, or just want a ready-made template to tweak, download it here and drop it into your
flavors folder (see [Creating a Custom Theme](custom-themes.md#where-to-put-the-file)), then press
**Reload** in the Theme picker.

| Flavor | Variant | Accent | File |
| --- | --- | --- | --- |
| **Dracula** | Dark | `#BD93F9` violet | [`dracula.flavor.json`](../assets/themes/dracula.flavor.json){ :download } |
| **Rider Night** | Dark | `#3592C4` azure | [`rider_night.flavor.json`](../assets/themes/rider_night.flavor.json){ :download } |
| **Radar Green** | Dark | `#2DD4A7` teal/mint | [`radar_green.flavor.json`](../assets/themes/radar_green.flavor.json){ :download } |
| **High Contrast** | Dark | `#00437f` navy | [`high_contrast.flavor.json`](../assets/themes/high_contrast.flavor.json){ :download } |
| **Aero Dark** | Dark | `#3B82C4` steel blue | [`aero_dark.flavor.json`](../assets/themes/aero_dark.flavor.json){ :download } |
| **Night Amber** | Dark | `#FFB000` amber | [`night_amber.flavor.json`](../assets/themes/night_amber.flavor.json){ :download } |
| **Daylight** | Light | `#00437f` navy | [`daylight.flavor.json`](../assets/themes/daylight.flavor.json){ :download } |

<!-- SHOTLIST: theme-default-light.png | theme-dracula.png | theme-night-amber.png -->
