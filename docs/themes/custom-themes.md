# Creating a Custom Theme

You can add your own theme to AixmViewer by dropping a small JSON file into the app's flavors
folder. This page describes the **flavor** file format, where the file goes, how to make the app pick
it up, and the complete reference of every colour token you can override. For how to switch between
themes once they are installed, see [Theming Overview](overview.md).

## The flavor file format

A custom theme is a single JSON file named `<name>.flavor.json` (for example `radar_green.flavor.json`).
It has three top-level properties:

| Property | Required | Meaning |
| --- | --- | --- |
| `name` | Yes | The display name shown in the [Theme picker](overview.md), e.g. `"Radar Green"`. |
| `variant` | Yes | `"Light"` or `"Dark"`. Anything other than `"Light"` (case-insensitive) is treated as **Dark**. The variant chooses the base light/dark mode *and* drives [Smart Theme Sync](overview.md#smart-theme-sync). |
| `colors` | Yes | An object of `"<TokenKey>": "<hex colour>"` pairs that override the palette. |

Colours are written as hex strings, either `#RRGGBB` or `#AARRGGBB` (with a leading alpha byte for
transparency). Property names are matched case-insensitively. A theme may override as many or as few
tokens as it likes; any token you leave out keeps its built-in value for the chosen variant.

!!! warning "Malformed files are skipped silently"
    If a flavor file cannot be parsed (bad JSON, missing `name`, and so on) the app simply skips it -
    it will not appear in the Theme picker and no error is shown. If a new theme does not turn up
    after a reload, check the JSON is valid and the file ends in `.flavor.json`.

## Where to put the file

Flavor files are read from the **flavors** folder inside the app's configuration directory:

| Platform | Path |
| --- | --- |
| Linux | `~/.config/aixm-viewer/flavors` |
| Windows | `%APPDATA%\aixm-viewer\flavors` |

This folder is created and seeded with the bundled flavors the first time you run the app. Drop your
`*.flavor.json` file in here alongside them. See also [File Locations](../reference/file-locations.md).

## Loading your theme

1. Save your `<name>.flavor.json` file into the flavors folder above.
2. Open the **Theme picker** from the **Theme** button in the header bar.
3. Click **Reload** (the circular-arrow icon) to re-scan the folder.
4. Your theme now appears in the list. Click it to apply it live.

There is no need to restart the app - **Reload** picks up newly added files immediately.

!!! tip "Start from a sample"
    The bundled sample flavor files in your flavors folder (Dracula, Daylight, Radar Green and the
    rest - see [Built-in Themes](built-in-themes.md)) are complete, working examples. The easiest way
    to author a theme is to copy one, rename the file and the `name`, and tweak the colours.

## Colour token reference

The tables below list every overridable token, grouped by what it controls, with the **Default
Light** and **Default Dark** values so you know the starting point for each key. The **Accent**
tokens are identical in the light and dark built-ins (both navy).

!!! info "Three raw colours, the rest are brushes"
    Only the three accent keys `SystemAccentColor`, `SystemAccentColorLight1` and
    `SystemAccentColorDark1` are consumed by the system as raw **colours**; every other token is an
    application **brush**. This distinction is internal - in the flavor file you write all of them the
    same way, as a hex string.

### Accent

The accent colour drives highlights, selected states, the docking indicators and accented controls.
These values are the same in both built-in variants.

| Token | Default value | Controls |
| --- | --- | --- |
| `SystemAccentColor` | `#00437f` | Primary system accent colour (raw colour). |
| `SystemAccentColorLight1` | `#0057a3` | Lighter system accent shade (raw colour). |
| `SystemAccentColorDark1` | `#002d5c` | Darker system accent shade (raw colour). |
| `SystemControlHighlightAccentBrush` | `#00437f` | Accent highlight on controls. |
| `ThemeAccentBrush` | `#00437f` | General theme accent brush. |
| `AccentBrush` | `#00437f` | App accent brush. |
| `AccentBrushMed` | `#0057a3` | Medium accent shade. |
| `AccentBrushDark` | `#00396b` | Dark accent shade. |
| `ColorPrimaryDark` | `#00396b` | Dark primary colour. |
| `DockApplicationAccentBrushLow` | `#00437f` | Docking accent (low emphasis). |
| `DockApplicationAccentBrushMed` | `#0057a3` | Docking accent (medium emphasis). |
| `DockApplicationAccentBrushHigh` | `#0068c2` | Docking accent (high emphasis). |
| `DockApplicationAccentBrushIndicator` | `#00437f` | Dock drop-target indicator. |

### Surfaces

Window, panel and control backgrounds and the borders between them.

| Token | Default Light | Default Dark | Controls |
| --- | --- | --- | --- |
| `AppBackground` | `#fafafa` | `#202020` | Main window / app background. |
| `AppContentBackground` | `#FFFFFF` | `#252525` | Content area background (panels, lists). |
| `AppSubtleBackground` | `#f8f8f8` | `#2D2D2D` | Subtle / secondary background. |
| `AppControlBackground` | `#efefef` | `#353535` | Background of controls (inputs, buttons). |
| `AppBorder` | `#d0d0d0` | `#404040` | Standard borders. |
| `AppSubtleBorder` | `#e0e0e0` | `#333333` | Subtle / secondary borders. |

### Text, icons, borders and rows

Text shades, icon colour, disabled states, the error colour and data-grid row highlights.

| Token | Default Light | Default Dark | Controls |
| --- | --- | --- | --- |
| `ColorTextSecondary` | `#888888` | `#999999` | Secondary text. |
| `ColorTextMuted` | `#666666` | `#777777` | Muted / tertiary text. |
| `ColorBorderDisabled` | `#DDDDDD` | `#33FFFFFF` | Border of disabled controls. |
| `ColorTextDisabled` | `#AAAAAA` | `#666666` | Disabled text. |
| `ColorTextHighlight` | `#FFFFFF` | `#FFFFFF` | Text on highlighted/accented backgrounds. |
| `ErrorBrush` | `#e53935` | `#ff6b6b` | Error and validation colour. |
| `ColorIcon` | `#99000000` (black, 60%) | `#E6FFFFFF` (white, 90%) | Default icon colour. |
| `ColorBorderLight` | `#CCCCCC` | `#33FFFFFF` | Light / subtle border. |
| `DataGridRowHover` | `#4D7FA8D8` | `#4D5DA8D8` | Data-grid row hover tint. |
| `DataGridRowHoverAlt` | `#5D7FA8D8` | `#5D5DA8D8` | Data-grid alternate row hover tint. |

### Selection

Hover and selected states for list and tree items (the **Layers** panel, theme list, and similar).

| Token | Default Light | Default Dark | Controls |
| --- | --- | --- | --- |
| `AppItemHoverBrush` | `#eaf3fb` | `#162c3f` | Item hover background. |
| `AppItemSelectedBrush` | `#b8d4ed` | `#1c3f60` | Selected item background. |
| `AppItemSelectedHoverBrush` | `#9ec4e2` | `#245278` | Selected + hovered item background. |
| `AppItemSelectedBorderBrush` | `#7aadce` | `#2d6494` | Selected item border. |
| `AppItemSelectedForeground` | `#0a1e30` | `#e8f4fd` | Selected item text. |

!!! note "Leaving tokens out"
    Any token you omit from `colors` falls back to the built-in value for your chosen `variant`. A
    light flavor that only sets the accent keys, for example, keeps all the Default Light surface and
    text colours.

## Complete example

The bundled **Daylight** flavor is a full, working light theme that overrides the whole contract.
You can copy it as a template:

```json
{
  "name": "Daylight",
  "variant": "Light",
  "colors": {
    "SystemAccentColor": "#00437f",
    "SystemAccentColorLight1": "#0057a3",
    "SystemAccentColorDark1": "#002d5c",
    "AccentBrush": "#00437f",
    "AccentBrushMed": "#0057a3",
    "AccentBrushDark": "#00396b",
    "ColorPrimaryDark": "#00396b",
    "DockApplicationAccentBrushLow": "#00396b",
    "DockApplicationAccentBrushMed": "#00437f",
    "DockApplicationAccentBrushHigh": "#0068c2",
    "DockApplicationAccentBrushIndicator": "#00437f",
    "SystemControlHighlightAccentBrush": "#00437f",
    "ThemeAccentBrush": "#00437f",
    "AppBackground": "#F4F6F9",
    "AppContentBackground": "#FFFFFF",
    "AppSubtleBackground": "#ECEFF4",
    "AppControlBackground": "#FFFFFF",
    "AppBorder": "#C9D2DE",
    "AppSubtleBorder": "#DEE4EC",
    "ColorTextSecondary": "#3A4654",
    "ColorTextMuted": "#6B7785",
    "ColorBorderDisabled": "#D4DAE2",
    "ColorTextDisabled": "#A8B0BB",
    "ColorTextHighlight": "#FFFFFF",
    "ColorIcon": "#E63A4654",
    "ColorBorderLight": "#DEE4EC",
    "DataGridRowHover": "#1A00437F",
    "DataGridRowHoverAlt": "#2600437F",
    "AppItemHoverBrush": "#E4EBF3",
    "AppItemSelectedBrush": "#D6E4F2",
    "AppItemSelectedHoverBrush": "#C4D8EE",
    "AppItemSelectedBorderBrush": "#00437f",
    "AppItemSelectedForeground": "#002d5c"
  }
}
```

Save this as, say, `my-theme.flavor.json` in the flavors folder, edit the `name` and colours, then
press **Reload** in the Theme picker to load it.

## Where to go next

- [Theming Overview](overview.md) - using the Theme picker and Smart Theme Sync.
- [Built-in Themes](built-in-themes.md) - the catalogue of bundled flavors to copy from.

<!-- SHOTLIST: -->
