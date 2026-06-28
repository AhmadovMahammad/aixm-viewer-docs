# Редакторы стилей

Редакторы стилей - это то место, где вы меняете внешний вид объектов AIXM: их цвета, узоры заливки,
стили линий, ширины и маркеры точек. Эта страница является полным справочником: она показывает, как
открыть редакторы, а затем документирует каждый элемент управления в каждом из трех редакторов, со всем
диапазоном значений, который принимает каждый элемент.

О модели, лежащей в основе этих редакторов (пути геометрии, базовые стили и условия), см.
[Как работает стилизация объектов](feature-styling.md).

## Открытие редактора

1. Откройте **Layer Properties** для слоя AIXM.
2. Переключитесь на вкладку **Symbols**.
3. На вкладке отображается **панель символов** - главный список всех стилей для этого слоя (каждый
   базовый стиль и каждое условие), каждый с небольшим эскизом в 24 пикселя и именем.
4. Щелкните по стилю в списке, чтобы **отредактировать** его. AixmViewer автоматически открывает нужный
   редактор, **маршрутизируя по виду геометрии** этого стиля: точечный стиль открывает редактор
   **Point**, линейный стиль открывает редактор **Line**, а полигональный стиль открывает редактор
   **Fill**.
5. Меняйте настройки - **образец живого предпросмотра** обновляется по ходу дела, поэтому вы видите
   результат до его применения.
6. Используйте **Go back**, чтобы применить ваши изменения; отредактированный символ записывается
   обратно в список панели (и сохраняется в `styles.json`).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      symbol-dashboard-list.png
save to:   docs/assets/screenshots/symbol-dashboard-list.png
scenario:  Open Layer Properties for an AIXM layer, go to the Symbols tab, and show
           the symbol dashboard list with several styles and their 24px thumbnails
           (a mix of point, line and fill entries, including a base and a couple of
           conditions).
app state: An AIXM dataset loaded; a layer selected with multiple styled paths.
capture:   The Symbols tab / dashboard list panel.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Панель символов, перечисляющая каждый стиль с эскизом](../assets/screenshots/symbol-dashboard-list.png){ width="760" }
  <figcaption>Панель символов: каждый базовый стиль и условие, каждый с эскизом.</figcaption>
</figure>

!!! note "Имена в списке"
    Базовый стиль без условий называется по своему очищенному пути геометрии. Базовый стиль, у которого
    есть условия, показан как `<path> (Base)`. Каждое условие показано как
    `<path> (PropertyPath=PropertyValue)`, чтобы вы могли с первого взгляда понять, какому значению
    атрибута оно соответствует.

Три редактора используют общие элементы управления цветом и общие числовые ограничения: каждый элемент
управления шириной и размером принимает значение от **0.1 до 50.0** с шагом **0.1**.

## Редактор Fill (полигоны)

Редактор **Fill** (заголовок *FILL SYMBOL / Configure Area Appearance*) стилизует полигональные области.
Он управляет заливкой и, при необходимости, контуром.

| Элемент управления | Что он делает | Значения / диапазон |
| --- | --- | --- |
| **Fill colour** | Цвет заливки области | Текстовое поле hex, палитра цветов и живой образец - любой цвет |
| **Transparent fill** (∅) | Переключает полностью прозрачную заливку | Включение устанавливает `#00000000`; выключение восстанавливает последний непрозрачный цвет |
| **Fill style** | Узор заливки | Один из 7 узоров заливки (см. таблицу ниже) |
| **Outline style** | Стиль линии контура или его отсутствие | `None` или один из 5 стилей линий |
| **Outline width** | Толщина контура (включена, только когда стиль контура не `None`) | 0.1–50, шаг 0.1 |
| **Outline colour** | Цвет контура (включен, только когда стиль контура не `None`) | Текстовое поле hex, палитра цветов и образец - любой цвет |

!!! tip "Прозрачный, но выбираемый"
    Прозрачная заливка сохраняет полигон слабо доступным для попадания, поэтому фигура остается
    кликабельной, даже когда заливка невидима. См.
    [Как работает стилизация объектов](feature-styling.md#automatic-defaults-for-unstyled-geometry).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      style-editor-fill.png
save to:   docs/assets/screenshots/style-editor-fill.png
scenario:  In the symbol dashboard, edit a polygon style to open the Fill editor.
           Pick a fill colour, choose a fill pattern, set an outline style and width,
           so the preview swatch shows a patterned, outlined fill.
app state: An AIXM dataset with at least one polygon (e.g. an airspace boundary).
capture:   The Fill editor pane including the colour controls, dropdowns and the
           live preview swatch.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Редактор Fill с элементами управления цветом, узором и контуром](../assets/screenshots/style-editor-fill.png){ width="760" }
  <figcaption>Редактор Fill: цвет и узор заливки, плюс необязательный контур.</figcaption>
</figure>

## Редактор Line

Редактор **Line** (заголовок *LINE SYMBOL / Configure Stroke Appearance*) стилизует линейную геометрию.

| Элемент управления | Что он делает | Значения / диапазон |
| --- | --- | --- |
| **Line style** | Узор штриха обводки | Один из 5 стилей линий (см. таблицу ниже) |
| **Line width** | Толщина обводки | 0.1–50, шаг 0.1 |
| **Stroke colour** | Цвет линии | Текстовое поле hex, палитра цветов и образец - любой цвет |
| **Transparent** (∅) | Переключает полностью прозрачную обводку | Включение устанавливает `#00000000`; выключение восстанавливает последний непрозрачный цвет |

<!-- SCREENSHOT ----------------------------------------------------------------
file:      style-editor-line.png
save to:   docs/assets/screenshots/style-editor-line.png
scenario:  Edit a line style from the dashboard. Choose a dash style (e.g. DashDot),
           set a width and stroke colour so the preview swatch shows a dashed line.
app state: An AIXM dataset with at least one line feature.
capture:   The Line editor pane with its line-style dropdown, width, colour controls
           and the live preview swatch.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Редактор Line с элементами управления стилем линии, шириной и цветом](../assets/screenshots/style-editor-line.png){ width="760" }
  <figcaption>Редактор Line: стиль штриха, ширина и цвет обводки.</figcaption>
</figure>

## Редактор Point

Редактор **Point** (заголовок *POINT SYMBOL / Configure Point Appearance*) стилизует точечные маркеры.

| Элемент управления | Что он делает | Значения / диапазон |
| --- | --- | --- |
| **Marker style** | Форма маркера | `Circle`, `Square` или `Diamond` (см. примечание ниже) |
| **Symbol size** | Размер маркера | 0.1–50, шаг 0.1 (по умолчанию **6.0**) |
| **Fill colour** | Цвет заливки маркера | Текстовое поле hex, палитра цветов и образец - любой цвет |
| **Transparent** (∅) | Переключает полностью прозрачную заливку | Включение устанавливает `#00000000`; выключение восстанавливает последний непрозрачный цвет |
| **Has outline** | Включает или выключает контур маркера (управляет двумя элементами ниже) | Вкл / выкл |
| **Outline width** | Толщина контура (включена, когда *Has outline* включен) | 0.1–50, шаг 0.1 |
| **Outline colour** | Цвет контура (включен, когда *Has outline* включен) | Текстовое поле hex, палитра цветов и образец - любой цвет |

!!! warning "Diamond отрисовывается как треугольник"
    Стиль маркера **Diamond** в настоящее время рисуется на карте как **треугольник** из-за того, как
    формы маркеров сопоставляются с лежащим в основе механизмом отрисовки. Если вам нужен настоящий
    ромб, эта сборка его не предоставляет.

!!! note "Нет вращения точки"
    В редакторе Point **нет элемента управления вращением** - точечные маркеры всегда рисуются прямо.
    Вращение существует только для повернутых текстовых подписей (см. [Подписи](labels.md)).

<!-- SCREENSHOT ----------------------------------------------------------------
file:      style-editor-point.png
save to:   docs/assets/screenshots/style-editor-point.png
scenario:  Edit a point style from the dashboard. Choose a marker shape, set a size
           and fill colour, enable Has outline and pick an outline width/colour so
           the preview swatch shows an outlined marker.
app state: An AIXM dataset with point features (e.g. aerodrome reference points).
capture:   The Point editor pane with marker, size, fill, outline controls and the
           live preview swatch.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Редактор Point с элементами управления маркером, размером, заливкой и контуром](../assets/screenshots/style-editor-point.png){ width="760" }
  <figcaption>Редактор Point: форма маркера, размер, заливка и необязательный контур.</figcaption>
</figure>

## Справочник: узоры, стили линий и маркеры

### Узоры заливки

В редакторе Fill доступно семь узоров заливки.

| Узор | Внешний вид |
| --- | --- |
| `Solid` | Сплошная заливка |
| `Horizontal` | Горизонтальная штриховка |
| `Vertical` | Вертикальная штриховка |
| `ForwardDiagonal` | Прямая (`/`) диагональная штриховка |
| `BackwardDiagonal` | Обратная (`\`) диагональная штриховка |
| `Cross` | Перекрестная горизонтальная + вертикальная штриховка |
| `DiagonalCross` | Перекрестная диагональная (`X`) штриховка |

### Стили линий

Доступно пять стилей линий (штриховки), используемых как для обводки линий, так и для контуров
полигонов.

| Стиль линии | Узор штриха |
| --- | --- |
| `Solid` | Сплошная линия |
| `Dash` | Штрихи - `[4, 2]` |
| `Dot` | Точки - `[1, 2]` |
| `DashDot` | Штрих-точка - `[4, 2, 1, 2]` |
| `DashDotDot` | Штрих-точка-точка - `[4, 2, 1, 2, 1, 2]` |

В редакторе Fill контур также можно установить в `None`, чтобы не рисовать контур вообще.

### Маркеры точек

В редакторе Point доступно три формы маркеров.

| Маркер | Отрисовывается как |
| --- | --- |
| `Circle` | Круг (эллипс) |
| `Square` | Квадрат (прямоугольник) |
| `Diamond` | Треугольник - см. предупреждение выше |

<!-- SHOTLIST: symbol-dashboard-list.png | style-editor-fill.png | style-editor-line.png | style-editor-point.png -->
