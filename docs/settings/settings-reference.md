# Settings Reference

This page documents the **Settings** window: how to open it, how its two-pane layout works, and
every setting it exposes, grouped by section. Use it as the complete catalog of options you can
change from inside the app.

## Opening Settings

There are two ways to open the **Settings** window:

- **File ▸ Settings** in the menu bar, or
- the **Settings** (gear) button on the right of the header bar.

Both open the same window.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      settings-window-overview.png
save to:   docs/assets/screenshots/settings-window-overview.png
scenario:  Open File ▸ Settings (or click the gear in the header). Leave the
           Appearance section selected in the left sidebar.
app state: Any. No dataset required.
capture:   The whole Settings window - category sidebar on the left, editor pane
           on the right, OK/Cancel footer at the bottom.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Settings window with its category sidebar, editor pane and OK/Cancel footer](../assets/screenshots/settings-window-overview.png){ width="760" }
  <figcaption>The Settings window: categories on the left, the chosen section's settings on the right.</figcaption>
</figure>

## The two-pane layout

The window is split into two panes with a footer:

- **Category sidebar** (left) - a list of sections: **Appearance**, **Map** and **General**.
  Select a section to show its settings.
- **Editor pane** (right) - the settings that belong to the selected section. Each setting shows a
  **label**, a short **description**, and the right control for its type (a dropdown, a toggle, a
  number box, or a folder field).
- **Footer** - **OK** confirms your changes, **Cancel** closes the window without saving them.

!!! note "When changes take effect"
    Your changes are applied when you confirm the window with **OK** (settings are saved and the
    app re-applies appearance, language, coordinate formatting and so on). **Cancel** skips saving,
    so nothing is written to disk.

## Appearance

Settings that control how the app looks and the language it uses.

| Setting | What it does | Control | Default |
| --- | --- | --- | --- |
| **Language** | Sets the application display language. Changing it re-labels menus, dialogs and panel toolbars. | Dropdown - `English`, `Russian` | `English` |

The language change takes effect immediately when you confirm, without restarting the app. See
[Localization](localization.md) for what is and is not translated.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      settings-appearance.png
save to:   docs/assets/screenshots/settings-appearance.png
scenario:  Open Settings and select the Appearance section. Open the Language
           dropdown so both English and Russian are visible.
app state: Any.
capture:   The editor pane (right side) showing the Language dropdown expanded.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Appearance section with the Language dropdown open](../assets/screenshots/settings-appearance.png){ width="620" }
  <figcaption>Appearance ▸ Language offers English and Russian.</figcaption>
</figure>

## Map

Settings that control map theming and how coordinates are shown across the app.

| Setting | What it does | Control | Default |
| --- | --- | --- | --- |
| **Smart Theme Sync** | When on, the app theme follows the selected base map and vice-versa: choosing a Carto Dark base map switches the app to the dark theme, choosing Carto Light switches it to the light theme, and changing the theme switches the matching Carto base map. OpenStreetMap and ESRI imagery are theme-neutral and are not affected. | Toggle (on/off) | On |
| **Coordinate Format** | How coordinates are displayed throughout the app (the cursor read-out, Copy Coordinates, Go To Location, feature detail rows). `DMS` shows degrees-minutes-seconds (`40°07'24.5600"N`); `DD` shows decimal degrees (`40.1235`). | Dropdown - `DMS`, `DD` | `DMS` |
| **Coordinate Precision** | The number of decimal places used when formatting coordinates - the seconds decimals in `DMS` or the fraction digits in `DD`. `0` drops the decimal part entirely. | Number box, range `0`–`8` | `4` |

!!! info "Where coordinate settings apply"
    Coordinate format and precision are read live: the cursor coordinate chip, the **Copy
    Coordinates** action and the **Go To Location** panel all update to match as soon as you
    confirm. There is no separate distance/area unit setting here - the unit selector inside the
    Measure tool is a per-tool choice and is not stored in Settings.

## General

| Setting | What it does | Control | Default |
| --- | --- | --- | --- |
| **Config Folder** | Shows where the app keeps its files: settings, themes, logs and the tile cache. | Folder field with an **Open** button | The config directory (Linux `~/.config/aixm-viewer`, Windows `%APPDATA%\aixm-viewer`) |

The **Open** button next to the field opens that folder in your operating system's file manager.

!!! warning "Config Folder is informational"
    The **Config Folder** field tells you where the app's files live; it does **not** let you move
    them. Changing or re-pointing the field does not relocate any files - the app always reads and
    writes the standard config directory. Use it to find your files, not to move them.

For the full list of files in that folder and what each one stores, see
[Configuration Files](configuration-files.md) and the
[File Locations reference](../reference/file-locations.md).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      settings-general.png
save to:   docs/assets/screenshots/settings-general.png
scenario:  Open Settings and select the General section to show the Config Folder
           field and its Open button.
app state: Any.
capture:   The editor pane (right side) showing the Config Folder field.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The General section with the read-only Config Folder field and Open button](../assets/screenshots/settings-general.png){ width="620" }
  <figcaption>General ▸ Config Folder shows where your files live and can open the folder.</figcaption>
</figure>

## Confirming or discarding changes

- **OK** - saves all changes and applies them immediately.
- **Cancel** - closes the window and skips saving.

!!! note "In-place edits are not rolled back"
    A handful of settings (such as the language) update the running app as you edit them in the
    window. **Cancel** only skips writing your changes to disk; it does not undo edits that have
    already taken visible effect in the current session. Re-open Settings and set the value back if
    you need to revert.

<!-- SHOTLIST: settings-window-overview.png | settings-appearance.png | settings-general.png -->
