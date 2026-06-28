# Localization

AixmViewer ships in two languages: **English** and **Russian**. This page explains how to switch
language and what is - and is not - translated in this build.

!!! info "Two languages only"
    The only supported interface languages are **English** and **Russian**. There are no other
    languages available.

## Switching language

1. Open **Settings** (File ▸ Settings, or the gear button in the header).
2. Select the **Appearance** section in the left sidebar.
3. Set **Language** to `English` or `Russian`.
4. Click **OK**.

The change applies **immediately, without restarting the app** - menus, dialogs and toolbars
re-label themselves as soon as you confirm.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      localization-language-dropdown.png
save to:   docs/assets/screenshots/localization-language-dropdown.png
scenario:  Open Settings ▸ Appearance and open the Language dropdown so both
           English and Russian are visible.
app state: Any.
capture:   The Appearance editor pane with the Language dropdown expanded.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Language dropdown showing English and Russian](../assets/screenshots/localization-language-dropdown.png){ width="620" }
  <figcaption>Settings ▸ Appearance ▸ Language switches between English and Russian.</figcaption>
</figure>

## What gets translated

When you switch language, the translation covers the app's main interface chrome:

- **Menus** - File, View, Help and their items.
- **Dialogs** - common buttons and prompts such as **OK**, **Cancel** and confirmations.
- **Panel toolbars and titles** - the labels and tooltips on the panels and tools, the window
  title, and common actions (for example **Measure Distance**).

For example, **File** becomes **Файл**, **Settings** becomes **Настройки**, and **OK** becomes
**ОК** in Russian.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      localization-russian-ui.png
save to:   docs/assets/screenshots/localization-russian-ui.png
scenario:  Switch the language to Russian, confirm, then capture the main window
           so the translated menus and panel titles are visible.
app state: Russian selected; a dataset loaded helps show panel titles.
capture:   The main window with Russian menu bar and panel labels.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The main window with the interface in Russian](../assets/screenshots/localization-russian-ui.png){ width="820" }
  <figcaption>With Russian selected, the menus and panel toolbars are translated.</figcaption>
</figure>

## What is not translated

Translation in this build is broad but not total. A few areas are **English-only** regardless of
the language you choose:

!!! warning "English-only areas"
    Some screens are not translated in this build and stay in English even when the app is set to
    Russian:

    - The **Feature Info** panel body - its field names and labels such as **Features**,
      **Geometry**, **Nil-reason** and **Copy to Clipboard**. (The panel's title is translated.)
    - The **Theme picker** built-in theme names (for example **Default Light** / **Default Dark**).
    - A few smaller labels, such as the Measure tool's mode and unit names and the `--` placeholder.

This is a known limitation of the current build; the rest of the interface follows your chosen
language.

## Related pages

- [Settings Reference](settings-reference.md) - where the **Language** setting lives.
- [Configuration Files](configuration-files.md) - your language choice is saved in
  `app_settings.json`.

<!-- SHOTLIST: localization-language-dropdown.png | localization-russian-ui.png -->
