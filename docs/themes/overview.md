# Theming Overview

AixmViewer lets you change the look of the whole application by switching **themes**. This page
explains how theming works, how to open and use the **Theme picker**, and the optional **Smart
Theme Sync** that ties the app theme to the base map you are viewing.

## How theming works

A **theme** in AixmViewer is a complete, self-contained colour palette: accent colour, window and
panel backgrounds, text and icon colours, borders, list-row and selection colours, and so on. Every
part of the interface reads its colours from this palette, so switching theme restyles the entire
app at once.

Each theme is itself either a **light** theme or a **dark** theme. There is no separate light/dark
switch independent of the theme - the theme you pick *is* the light or dark mode. The app ships
with two built-in themes:

- **Default Light** - the bare light palette (navy accent on white).
- **Default Dark** - the bare dark palette (navy accent on dark grey).

On top of these, AixmViewer supports drop-in custom **flavor** themes: small JSON files that
override the palette. The app comes with several ready-made flavors (Dracula, Rider Night, Radar
Green and more), and you can add your own. See [Built-in Themes](built-in-themes.md) for the full
catalogue and [Creating a Custom Theme](custom-themes.md) to make your own.

## Opening the Theme picker

Click the **Theme** button in the header bar (top-right of the window) to open the **Theme picker**
dialog, titled *Theme - Pick a look for the app*. It lists every available theme - the two built-ins
first, then each custom flavor - with a numbered circle badge and the theme's name.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      theme-picker.png
save to:   docs/assets/screenshots/theme-picker.png
scenario:  Click the Theme button in the header bar to open the Theme picker.
           Make sure several custom flavors are installed so the list is full.
app state: App running; a few flavor files present in the flavors folder so the
           list shows Default Light, Default Dark and the custom themes.
capture:   The Theme picker dialog only, showing the list of themes, the numbered
           badges, the Reload button and the Close button.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Theme picker dialog listing the available themes](../assets/screenshots/theme-picker.png){ width="480" }
  <figcaption>The Theme picker lists the built-in themes first, then each custom flavor.</figcaption>
</figure>

## Applying a theme

Selecting a theme in the list applies it **immediately**. There is no **OK** button - the moment you
click an entry, the whole app restyles live so you can preview each option just by clicking through
the list. The currently active theme stays selected in the list.

Your choice is remembered between sessions: the active theme is saved and re-applied automatically
the next time you launch the app.

!!! tip "Try before you commit"
    Because selection is live, the fastest way to choose a theme is to click down the list and watch
    the window change. When you find one you like, just leave it selected and click **Close**.

## Reloading the themes folder

The **Reload** button (the circular-arrow icon) re-scans the themes folder for theme files. Use it
after you drop a new flavor JSON file into the folder - the new theme appears in the list **without
restarting the app**.

If the theme that was active happens to disappear during a reload (for example you deleted its
file), the picker shows an error message and keeps the current list rather than leaving you with no
theme.

!!! info "Where theme files live"
    Custom flavor files are read from the app's flavors folder under its config directory. See
    [Creating a Custom Theme](custom-themes.md#where-to-put-the-file) for the exact path on Linux and
    Windows.

## Smart Theme Sync

**Smart Theme Sync** is an optional setting (labelled *Smart Theme Sync* in
[Settings](../settings/settings-reference.md), on by default) that links the app theme to the base
map. When it is on:

- **Base map → theme.** Switching the base map to **Carto Dark** flips the app to **Default Dark**;
  switching to **Carto Light** flips it to **Default Light**. (The OpenStreetMap and Esri World
  Imagery base maps are theme-neutral and leave the theme alone.)
- **Theme → base map.** Conversely, choosing a **dark** theme while a Carto base map is shown
  switches the base map to **Carto Dark**, and choosing a **light** theme switches it to
  **Carto Light**, so the map and the interface always match in brightness.

The flip only happens when the brightness actually changes - switching between two dark themes, for
example, does not keep re-toggling the map.

!!! note "Turn it off for full control"
    If you prefer to set the app theme and the base map independently, turn **Smart Theme Sync** off
    in [Settings](../settings/settings-reference.md). With it off, picking a theme never changes the
    base map and vice-versa.

## Where to go next

- [Built-in Themes](built-in-themes.md) - the full catalogue of built-in and bundled themes.
- [Creating a Custom Theme](custom-themes.md) - the flavor file format and the complete colour-token
  reference.

<!-- SHOTLIST: theme-picker.png -->
