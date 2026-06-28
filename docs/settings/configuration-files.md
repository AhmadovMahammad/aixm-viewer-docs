# Configuration Files

AixmViewer keeps everything it needs to remember - your settings, themes, map configuration,
window positions, logs and cached tiles - in a single **config directory** on disk. This page
explains where that directory is, what every file inside it stores, and how the app creates and
repairs those files.

## Where the config directory is

The config directory is the same place the **Config Folder** field in
[Settings](settings-reference.md) points to:

| Operating system | Config directory |
| --- | --- |
| Linux | `~/.config/aixm-viewer` |
| Windows | `%APPDATA%\aixm-viewer` |

Everything below lives under that directory. For a path-by-path map, see the
[File Locations reference](../reference/file-locations.md).

## The files

| File or folder | Stores |
| --- | --- |
| `app_settings.json` | Your five user settings - language, Smart Theme Sync, coordinate format, coordinate precision and the config folder value. |
| `map_configuration.json` | Map setup - the coordinate reference system (CRS), the default base map, the on-map widgets (scale bar, performance overlay), and the render-simplification tolerance. |
| `styles.json` | The per-AIXM-feature-type symbology rules (how each kind of aeronautical feature is drawn). |
| `theme_configuration.json` | The name of the currently selected theme. Written the first time you apply a theme. |
| `flavors/` | Your custom theme palettes, one `*.flavor.json` file per theme (each maps colour keys to hex values). |
| `window_states/` | Saved position, size and state for each window (for example `home_view.json`, `settings_window.json`). |
| `logs/` | The application log, `aixmviewer.log`. |
| `tile_cache/` | Downloaded base-map tiles (PNG images), grouped in a sub-folder per base map. |

There is one more configuration file that does **not** live in your config directory:

| File | Stores |
| --- | --- |
| `tile_sources.json` | The four base-map definitions (OpenStreetMap, Carto Light, Carto Dark, ESRI World Imagery). It ships **inside the application** and is read-only - it is never copied to your config directory and is not user-editable. |

## First-run seeding

The first time you run AixmViewer, the config directory is empty. The app fills it in lazily as
each part starts up:

1. The config directory itself is created if it does not exist.
2. `app_settings.json` is written from the built-in code defaults.
3. `map_configuration.json` and `styles.json` are **copied from the defaults bundled with the
   app** the first time they are read.
4. The embedded theme palettes are copied into `flavors/` (only if the `flavors/` folder is not
   already present).
5. `theme_configuration.json` is written the first time a theme is applied.
6. `logs/`, `window_states/` and `tile_cache/` are created on demand as the app logs, remembers a
   window, or downloads tiles.

A fresh install starts on the **Default Light** theme.

!!! note "New built-in themes are seeded only once"
    The `flavors/` folder is seeded a single time - once it exists, the app does not re-sync it.
    If a later build of the app adds new built-in theme palettes, an existing user will not get
    them automatically. To pick one up, drop the new `*.flavor.json` file into `flavors/` and use
    **Reload Themes** in the theme picker. See
    [Creating a Custom Theme](../themes/custom-themes.md) for the file format.

## Corrupt files are repaired automatically

If the app finds one of your config files but cannot read it (for example the JSON is malformed),
it does not fail. Instead it:

1. renames the bad file to `<name>.corrupt` (so you keep a copy), and
2. re-seeds a fresh, valid file from the bundled defaults.

Writes are **atomic** - the app writes to a temporary file and then moves it into place - so a file
is never left half-written if the app is interrupted.

!!! tip "Editing config files by hand"
    The JSON files are human-readable and the app tolerates `//` comments and is case-insensitive
    about key names. Close the app before editing a file by hand, and keep a backup. If you make a
    mistake the app will move your file aside as `<name>.corrupt` and start again from defaults.

## Render simplification (`map_configuration.json`)

`map_configuration.json` includes a render-simplification setting,
`RenderSimplificationToleranceMeters`, with a default of **`100`** (metres).

When the app projects geometry for drawing, it removes vertices that lie within this tolerance of a
straight line - thinning out dense polygons and lines so they draw faster, without changing their
visible shape at normal zoom. Polygons keep their topology (they will not collapse or self-cross),
lines are simplified independently, and points are never touched.

- A **larger** value simplifies more aggressively (fewer vertices, faster drawing, coarser shapes
  up close).
- A value of **`0`** disables simplification entirely - geometry is drawn exactly as supplied.

!!! info "When to change it"
    The default of 100 m is a good balance for dense AIXM datasets. Lower it (or set it to `0`) if
    you need pixel-exact geometry and your data is small; raise it if very detailed datasets feel
    slow to pan and zoom. If a simplified geometry would be invalid, the app falls back to drawing
    the original, unsimplified shape.

## Related pages

- [Settings Reference](settings-reference.md) - the in-app settings that map to `app_settings.json`.
- [File Locations](../reference/file-locations.md) - a quick path reference.
- [Creating a Custom Theme](../themes/custom-themes.md) - the `flavors/` file format.
