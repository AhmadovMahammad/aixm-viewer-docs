# File Locations

A quick reference to every important path AixmViewer uses on disk. For a fuller explanation of what
each file stores and how it is created, see [Configuration Files](../settings/configuration-files.md).

## Config directory root

Everything the app stores lives under one root folder:

| Operating system | Config directory |
| --- | --- |
| Linux | `~/.config/aixm-viewer` |
| Windows | `%APPDATA%\aixm-viewer` |

This is the folder shown by the **Config Folder** field in
[Settings ▸ General](../settings/settings-reference.md). The **Open** button there opens it in your
file manager.

!!! note
    All the paths below are written relative to that root. On Windows, replace the leading
    `~/.config/aixm-viewer` with `%APPDATA%\aixm-viewer` and use backslashes.

## Paths

| Path | What it is |
| --- | --- |
| `app_settings.json` | Your user settings (language, Smart Theme Sync, coordinate format and precision, config folder). |
| `map_configuration.json` | Map setup: CRS, default base map, on-map widgets, and the render-simplification tolerance. |
| `styles.json` | Per-AIXM-feature-type symbology rules. |
| `theme_configuration.json` | The name of the currently selected theme. |
| `flavors/` | Custom theme palettes, one `*.flavor.json` per theme. |
| `flavors/<name>.flavor.json` | A single theme palette (colour keys mapped to hex values). |
| `window_states/` | Saved position and size for each window. |
| `window_states/home_view.json` | The main window's saved geometry. |
| `window_states/settings_window.json` | The Settings window's saved geometry. |
| `logs/` | Application logs. |
| `logs/aixmviewer.log` | The current log file. |
| `tile_cache/` | Cached base-map tiles (PNG). |
| `tile_cache/<source>/` | Cached tiles for one base map, named after that source. |

## Bundled, read-only

One configuration file is not in your config directory at all. It ships inside the application and
cannot be edited:

| Path | What it is |
| --- | --- |
| `tile_sources.json` (inside the app) | The four base-map definitions: OpenStreetMap, Carto Light, Carto Dark, ESRI World Imagery. |

## Related pages

- [Configuration Files](../settings/configuration-files.md) - what each file stores, first-run
  seeding, and corrupt-file recovery.
- [Creating a Custom Theme](../themes/custom-themes.md) - how to add a palette to the `flavors/`
  folder.
