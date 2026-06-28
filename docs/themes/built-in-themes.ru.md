# Встроенные темы

На этой странице каталогизированы все темы, поставляемые с AixmViewer: две встроенные палитры
(**Default Light** и **Default Dark**) и поставляемые пользовательские темы-**flavor**. О том, как
переключаться между ними, смотрите в разделе [Обзор оформления](overview.md); о создании собственной
темы читайте в разделе [Создание пользовательской темы](custom-themes.md).

## Встроенные темы

В само приложение встроены две темы. У них нет файла на диске, и их нельзя удалить - они всегда
находятся в начале списка [палитры тем](overview.md).

| Название | Светлая/Тёмная | Акцент | Описание |
| --- | --- | --- | --- |
| **Default Light** | Светлая | Тёмно-синий `#00437f` | Стандартная светлая палитра: тёмно-синий акцент на белой / почти белой поверхности с тёмным текстом. |
| **Default Dark** | Тёмная | Тёмно-синий `#00437f` | Стандартная тёмная палитра: тот же тёмно-синий акцент на тёмно-серых (`#202020`) поверхностях со светлым текстом. |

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
  ![Приложение с темой Default Light](../assets/screenshots/theme-default-light.png){ width="760" }
  <figcaption>Default Light - тёмно-синий акцент на белых поверхностях.</figcaption>
</figure>

## Поставляемые пользовательские flavor-темы

AixmViewer также поставляется с набором готовых тем-**flavor**, которые при первом запуске
добавляются в вашу папку flavors. Каждая из них является полным переопределением палитры; все, кроме
**Daylight**, являются тёмными темами.

| Название | Светлая/Тёмная | Акцент | Настроение |
| --- | --- | --- | --- |
| **Dracula** | Тёмная | `#BD93F9` фиолетовый | Классическая схема Dracula - фиолетовый акцент на приглушённых сине-серых поверхностях. |
| **Rider Night** | Тёмная | `#3592C4` лазурный | Тёмный облик JetBrains Rider - нейтральный графит со спокойным синим акцентом. |
| **Radar Green** | Тёмная | `#2DD4A7` бирюзовый/мятный | Ощущение авиационного радарного экрана: фосфорный зелёный на почти чёрном. |
| **High Contrast** | Тёмная | `#00437f` тёмно-синий | Тема для доступности - чистый чёрный фон, почти белый текст (`#EDEDED`) и более яркие границы. |
| **Aero Dark** | Тёмная | `#3B82C4` стальной синий | Прохладный синий в стиле Aero на глубоком тёмно-синем (`#0E1722`) фоне. |
| **Night Amber** | Тёмная | `#FFB000` янтарный | Тёплый янтарный на чёрном, облик в стиле янтарного ЭЛТ / ночного режима. |
| **Daylight** | Светлая | `#00437f` тёмно-синий | Единственная светлая flavor-тема - чистые белые / холодно-серые поверхности, тёмно-синий акцент и грифельный текст. |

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
  ![Приложение с flavor-темой Dracula](../assets/screenshots/theme-dracula.png){ width="760" }
  <figcaption>Dracula - характерная тёмная flavor-тема, фиолетовый акцент на сине-сером.</figcaption>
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
  ![Приложение с flavor-темой Night Amber](../assets/screenshots/theme-night-amber.png){ width="760" }
  <figcaption>Night Amber - тёплая flavor-тема янтарного на чёрном, облик в стиле янтарного ЭЛТ / ночного режима.</figcaption>
</figure>

!!! note "Тема должна находиться в папке flavors, чтобы появиться"
    Только файлы тем, присутствующие в папке flavors приложения, отображаются в [палитре
    тем](overview.md). Поставляемые flavor-темы копируются туда автоматически при первом запуске
    приложения. О том, как добавлять или редактировать темы самостоятельно, читайте в разделах
    [Создание пользовательской темы](custom-themes.md) и
    [Расположение файлов](../reference/file-locations.md).

!!! info "Поставляемые flavor-темы добавляются только один раз"
    Поставляемые flavor-темы копируются в вашу папку flavors только при первом запуске; впоследствии
    приложение не пересинхронизирует и не удаляет их. Если более поздняя сборка добавит новую
    поставляемую flavor-тему, поместите её файл в папку самостоятельно и нажмите **Reload** в палитре
    тем.

## Загрузка поставляемых flavor-тем

Каждая поставляемая flavor-тема представляет собой небольшой файл `*.flavor.json`. Если вы когда-либо
удалите один из них, захотите скопировать его на другую машину или просто хотите получить готовый
шаблон для доработки, загрузите его здесь и поместите в свою папку flavors (смотрите
[Создание пользовательской темы](custom-themes.md#where-to-put-the-file)), затем нажмите **Reload** в
палитре тем.

| Flavor-тема | Вариант | Акцент | Файл |
| --- | --- | --- | --- |
| **Dracula** | Тёмная | `#BD93F9` фиолетовый | [`dracula.flavor.json`](../assets/themes/dracula.flavor.json){ :download } |
| **Rider Night** | Тёмная | `#3592C4` лазурный | [`rider_night.flavor.json`](../assets/themes/rider_night.flavor.json){ :download } |
| **Radar Green** | Тёмная | `#2DD4A7` бирюзовый/мятный | [`radar_green.flavor.json`](../assets/themes/radar_green.flavor.json){ :download } |
| **High Contrast** | Тёмная | `#00437f` тёмно-синий | [`high_contrast.flavor.json`](../assets/themes/high_contrast.flavor.json){ :download } |
| **Aero Dark** | Тёмная | `#3B82C4` стальной синий | [`aero_dark.flavor.json`](../assets/themes/aero_dark.flavor.json){ :download } |
| **Night Amber** | Тёмная | `#FFB000` янтарный | [`night_amber.flavor.json`](../assets/themes/night_amber.flavor.json){ :download } |
| **Daylight** | Светлая | `#00437f` тёмно-синий | [`daylight.flavor.json`](../assets/themes/daylight.flavor.json){ :download } |

<!-- SHOTLIST: theme-default-light.png | theme-dracula.png | theme-night-amber.png -->
