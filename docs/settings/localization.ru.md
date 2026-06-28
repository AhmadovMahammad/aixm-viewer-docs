# Локализация

AixmViewer поставляется на двух языках: **английском** и **русском**. На этой странице объясняется,
как переключить язык и что в этой сборке переведено, а что нет.

!!! info "Только два языка"
    Единственные поддерживаемые языки интерфейса - **английский** и **русский**. Других языков нет.

## Переключение языка

1. Откройте **Настройки** (File ▸ Settings или кнопка шестерёнки в заголовке).
2. Выберите раздел **Appearance** в левой боковой панели.
3. Установите **Language** в значение `English` или `Russian`.
4. Нажмите **OK**.

Изменение применяется **немедленно, без перезапуска приложения** - меню, диалоги и панели
инструментов переименовываются сразу же после подтверждения.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      localization-language-dropdown.png
save to:   docs/assets/screenshots/localization-language-dropdown.png
scenario:  Open Settings ▸ Appearance and open the Language dropdown so both
           English and Russian are visible.
app state: Any.
capture:   The Appearance editor pane with the Language dropdown expanded.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Выпадающий список Language, показывающий English и Russian](../assets/screenshots/localization-language-dropdown.png){ width="620" }
  <figcaption>Settings ▸ Appearance ▸ Language переключает между английским и русским.</figcaption>
</figure>

## Что переводится

При переключении языка перевод охватывает основные элементы интерфейса приложения:

- **Меню** - File, View, Help и их пункты.
- **Диалоги** - общие кнопки и запросы, такие как **OK**, **Cancel** и подтверждения.
- **Панели инструментов и заголовки** - подписи и всплывающие подсказки на панелях и инструментах,
  заголовок окна и общие действия (например, **Measure Distance**).

Например, **File** становится **Файл**, **Settings** становится **Настройки**, а **OK** становится
**ОК** на русском.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      localization-russian-ui.png
save to:   docs/assets/screenshots/localization-russian-ui.png
scenario:  Switch the language to Russian, confirm, then capture the main window
           so the translated menus and panel titles are visible.
app state: Russian selected; a dataset loaded helps show panel titles.
capture:   The main window with Russian menu bar and panel labels.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Главное окно с интерфейсом на русском](../assets/screenshots/localization-russian-ui.png){ width="820" }
  <figcaption>При выборе русского языка меню и панели инструментов переведены.</figcaption>
</figure>

## Что не переводится

Перевод в этой сборке широкий, но не полный. Несколько областей остаются **только на английском**
независимо от выбранного вами языка:

!!! warning "Области только на английском"
    Некоторые экраны не переведены в этой сборке и остаются на английском, даже когда приложение
    настроено на русский язык:

    - Тело панели **Feature Info** - имена её полей и подписи, такие как **Features**,
      **Geometry**, **Nil-reason** и **Copy to Clipboard**. (Заголовок панели переведён.)
    - Имена встроенных тем в **выборе тем** (например, **Default Light** / **Default Dark**).
    - Несколько мелких подписей, такие как имена режимов и единиц инструмента Measure и
      заполнитель `--`.

Это известное ограничение текущей сборки; остальная часть интерфейса следует выбранному вами языку.

## Связанные страницы

- [Справочник по настройкам](settings-reference.md) - где находится настройка **Language**.
- [Файлы конфигурации](configuration-files.md) - ваш выбор языка сохраняется в
  `app_settings.json`.

<!-- SHOTLIST: localization-language-dropdown.png | localization-russian-ui.png -->
