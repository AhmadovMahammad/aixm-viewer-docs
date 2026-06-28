# Панель Feature Info

Панель **Feature Info** - это инспектор модели данных AIXM в AixmViewer. Она позволяет просматривать
полный набор атрибутов объекта, его геометрию и другие объекты, на которые он ссылается, и все это в
одном месте. На этой странице рассказывается, как ее открыть, как она устроена и как перемещаться между
связанными объектами.

!!! warning "В этой сборке Feature Info доступна только для чтения"
    В этой версии панель Feature Info является **инспектором только для чтения**. Вы можете
    просматривать любой атрибут, смотреть геометрию и переходить по ссылкам, но **не можете
    редактировать какие-либо значения** отсюда. Каждое свойство показано как поле только для чтения;
    здесь нет ни кнопки сохранения, ни редактируемых элементов управления. (Лежащая в основе модель
    данных уже умеет редактировать весь диапазон типов AIXM, но элементы управления редактированием в
    этой сборке отключены.)

!!! info "Feature Info - это не Feature Properties"
    Не путайте две похоже названные вещи:

    - **Feature Info** (эта страница) - инспектор **данных** AIXM. Он показывает атрибуты и геометрию
      объекта.
    - **Feature Properties** - отдельное плавающее окно, которое редактирует **стиль и символ**
      объекта (цвета, линию, заливку, маркер). Оно не имеет никакого отношения к модели данных AIXM.

    Чтобы изменить то, как объект *выглядит* на карте, используйте окно Feature Properties, описанное
    на страницах о стилизации, а не эту панель.

## Открытие панели

Открыть Feature Info можно двумя способами:

1. **Дважды щелкните по объекту на карте.** Панель откроется пристыкованной **слева** и загрузит тот
   объект, по которому вы щелкнули.
2. **Из Таблицы атрибутов.** Выберите строку (или щелкните по ней правой кнопкой) и выберите **Open
   Feature Editor**. См. [Таблица атрибутов](table-of-attributes.md).

При открытии панель сразу появляется в кратком состоянии загрузки (скелетон), пока она считывает
исходные данные объекта. В фоновом режиме она загружает **все** объекты источника, чтобы любые ссылки
между ними можно было разрешить и проследить.

!!! note "Выбор между перекрывающимися объектами"
    Если ваш щелчок попадает на объекты из более чем одного источника, AixmViewer сначала спросит, какой
    источник вы имеете в виду (диалог **Ambiguous Source Selector**), и лишь затем откроет панель.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-overview.png
save to:   docs/assets/screenshots/feature-info-overview.png
scenario:  Load an AIXM dataset, then double-click a feature on the map. Wait for
           the Feature Info panel on the left to finish loading so the features
           tree (top) and the property detail (bottom) are both populated.
app state: An AIXM dataset loaded; Feature Info panel docked left and populated.
capture:   The Feature Info panel - the features tree at the top, the splitter,
           and the property detail area at the bottom. Include the "FEATURE INFO"
           header.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Панель Feature Info, пристыкованная слева, с деревом объектов сверху и детализацией свойств снизу](../assets/screenshots/feature-info-overview.png){ width="500" }
  <figcaption>Feature Info: дерево объектов сверху, детализация свойств снизу.</figcaption>
</figure>

## Как устроена панель

Панель состоит из двух расположенных друг над другом областей, разделенных перетаскиваемым разделителем:

### Дерево объектов (сверху)

Двухуровневый список объектов, которые были разрешены по вашему щелчку:

- Первый уровень группирует объекты по их **типу объекта AIXM**.
- Второй уровень перечисляет **отдельные объекты** в каждой группе, помеченные очищенным описанием.
  Порядок соответствует порядку слоев на карте.

Выбор объекта в дереве **подсвечивает его на карте**, поэтому вы можете видеть, на какой объект сейчас
смотрите.

### Детализация свойств (снизу)

Под деревом находится область детализации для выбранного объекта. Сверху расположена **строка
навигации (хлебные крошки)**; ниже - таблица свойств объекта, показанных в виде строк имя / значение
(включая списки и геометрические фигуры).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-properties.png
save to:   docs/assets/screenshots/feature-info-properties.png
scenario:  With Feature Info open and a feature selected, scroll the property
           detail so a mix of property types is visible - including a coordinate
           row shown in DMS (for example "Lat : 40°07'24.56" N").
app state: Feature Info open on an AIXM feature with several properties, including
           a coordinate.
capture:   The property detail area, framed to show the name/value rows and a DMS
           coordinate row.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Таблица детализации свойств со строками имя/значение и координатой в формате DMS](../assets/screenshots/feature-info-properties.png){ width="500" }
  <figcaption>Каждое свойство показано как строка имя/значение только для чтения.</figcaption>
</figure>

## Координаты и геометрия

- **Координаты** показаны в формате **градусы-минуты-секунды (DMS)**, например
  `Lat : 40°07′24.56″ N`. Панель принудительно отображает DMS независимо от настройки формата координат
  в приложении.
- **Геометрия** (линии и полигоны) показана как текст, с выпадающим списком формата для переключения
  между **GeoJSON** (по умолчанию) и **WKT**, а также кнопкой **Copy to Clipboard**. Текст геометрии
  доступен только для чтения - вы можете его скопировать, но не редактировать.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-geometry.png
save to:   docs/assets/screenshots/feature-info-geometry.png
scenario:  Open a feature that has line or polygon geometry in Feature Info and
           scroll to its geometry property. Show the format dropdown (GeoJSON /
           WKT) and the Copy to Clipboard button.
app state: Feature Info open on an AIXM feature with line/polygon geometry.
capture:   The geometry property block - the GeoJSON/WKT text, the format
           dropdown, and the Copy to Clipboard button.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Свойство геометрии, показанное как текст GeoJSON, с выпадающим списком формата и кнопкой Copy to Clipboard](../assets/screenshots/feature-info-geometry.png){ width="500" }
  <figcaption>Геометрия показана как GeoJSON или WKT, с кнопкой Copy to Clipboard.</figcaption>
</figure>

## Навигация между объектами

Объекты AIXM ссылаются друг на друга, и Feature Info позволяет переходить по этим ссылкам:

- **Строки ссылок** отображаются как **кнопки-ссылки**. Щелчок по ссылке разрешает целевой объект и
  переходит к нему. Если этот объект уже есть в дереве объектов, панель сразу переходит к нему.
- **Строка навигации (хлебные крошки)** в верхней части области детализации записывает пройденный вами
  путь. Корень показан значком дома (⌂), а каждый шаг перехода по ссылке является кликабельной крошкой
  (🔗). Щелкните по крошке, чтобы вернуться к этой точке.
- Кнопка **Back** возвращает на один уровень назад по строке навигации.

Это позволяет легко углубляться от одного объекта к объектам, на которые он ссылается, а затем
возвращаться по своим шагам.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      feature-info-breadcrumb.png
save to:   docs/assets/screenshots/feature-info-breadcrumb.png
scenario:  In Feature Info, click a reference (link) row, then another, so the
           breadcrumb bar shows several steps. Frame the breadcrumb with the root
           (home) crumb, the nested (link) crumbs and the Back button.
app state: Feature Info open; you have followed at least two references so the
           breadcrumb has multiple crumbs.
capture:   The breadcrumb bar with multiple crumbs and the Back button, plus the
           current feature's reference link rows below it.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Строка навигации, показывающая пройденный путь по ссылкам, с кнопкой Back](../assets/screenshots/feature-info-breadcrumb.png){ width="500" }
  <figcaption>Переходите по ссылкам и используйте строку навигации (или Back), чтобы вернуться по своему пути.</figcaption>
</figure>

## См. также

- [Таблица атрибутов](table-of-attributes.md) - откройте объект отсюда из пункта *Open Feature Editor*
  строки таблицы.
- Для изменения **стиля** объекта (цвет, линия, маркер) см. страницы о стилизации и окно **Feature
  Properties** - это инструмент, отличный от Feature Info.

<!-- SHOTLIST: feature-info-overview.png | feature-info-properties.png | feature-info-geometry.png | feature-info-breadcrumb.png -->
