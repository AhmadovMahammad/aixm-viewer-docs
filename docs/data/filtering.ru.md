# Фильтрация

Фильтрация позволяет сузить слой AIXM только до тех объектов, которые вам нужны, на основе значений
их атрибутов. Фильтр скрывает несоответствующие объекты на карте и убирает их из таблицы атрибутов
слоя. На этой странице объясняется вкладка **Filter**, как сочетаются условия и группы и что
происходит, когда фильтр активен.

!!! warning "Только слои AIXM"
    Фильтрация работает по **атрибутам** объектов, поэтому она доступна только для слоёв типов
    объектов AIXM. Слои [Shapefile и GeoJSON](shapefile-geojson.md) не несут атрибутов, поэтому
    вкладка **Filter** для них отключена. См. [Данные AIXM](aixm.md), чтобы понять почему.

## Открытие вкладки Filter

1. Щёлкните правой кнопкой по слою AIXM на панели **Layers** и выберите **Properties**.
2. Выберите вкладку **Filter**.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      filter-tab-groups.png
save to:   docs/assets/screenshots/filter-tab-groups.png
scenario:  Open an AIXM layer's Properties and switch to the Filter tab. Build two
           filter groups so the tab strip shows more than one group and the "OR"
           badge appears between them. Inside a group, add two or more conditions
           (an attribute property + a value each) so the AND combination is visible.
app state: An AIXM layer with Properties open on the Filter tab; two filter groups,
           each with conditions.
capture:   The Filter tab content (the group tab strip with the OR badge, and the
           conditions inside the selected group).
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Вкладка Filter с двумя группами фильтра, разделёнными значком OR, каждая из которых содержит условия](../assets/screenshots/filter-tab-groups.png){ width="480" }
  <figcaption>Вкладка Filter: условия внутри группы сочетаются по AND; группы сочетаются по OR.</figcaption>
</figure>

## Группы фильтра и условия

Вкладка **Filter** организована как полоса **групп фильтра**, показанная в виде полосы вкладок.
Каждая группа содержит одно или несколько **условий**, а каждое условие - это **свойство атрибута**,
соединённое со **значением** для сопоставления.

Эти два уровня сочетаются так:

- **Внутри группы** все условия объединяются по **AND** - объект должен удовлетворять *каждому*
  условию группы, чтобы ему соответствовать.
- **Между группами** группы объединяются по **OR** - объект соответствует фильтру, если он
  удовлетворяет *любой* группе. Между группами показывается значок **OR**, чтобы это было понятно.

Иными словами, фильтр - это OR групп, где каждая группа - это AND условий. Это позволяет выражать
запросы вроде «*воздушные пространства типа A выше этого уровня*, **или** *воздушные пространства
типа B*».

### Добавление и удаление групп

- Используйте элемент управления на полосе вкладок групп, чтобы **добавить** новую группу.
- Чтобы **удалить** группу, уберите её из полосы вкладок. AixmViewer **просит подтверждения** перед
  удалением группы.

## Применение фильтра

Когда вы подтверждаете диалог кнопкой **OK**, AixmViewer строит фильтр из ваших групп и условий и
применяет его к слою. **Пустой** фильтр - без условий - означает *отсутствие фильтра*: слой
показывает все свои объекты.

## Что делает активный фильтр

Пока на слое активен фильтр:

- **Карта скрывает несоответствующие объекты.** Отрисовываются только объекты, соответствующие
  фильтру.
- **Таблица атрибутов также сужается.** Объекты, которые не соответствуют, исключаются из
  [Таблицы атрибутов](table-of-attributes.md) этого слоя, так что таблица и карта остаются
  согласованными.
- **В строке слоя появляется значок фильтра.** На панели **Layers** значок фильтра в акцентном цвете
  появляется в строке слоя, пока фильтр активен, так что вы с первого взгляда видите, какие слои
  отфильтрованы.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      filter-active-indicator.png
save to:   docs/assets/screenshots/filter-active-indicator.png
scenario:  Apply a filter to an AIXM layer (OK on the Filter tab). Back in the
           Layers panel, the layer's row now shows the accent-coloured filter icon.
           Frame the map and the layer row together so the reduced set of features
           and the filter icon are both visible.
app state: An AIXM layer with an active filter; the map showing the filtered result.
capture:   The Layers panel layer row (with its filter icon) and ideally the map
           beside it showing only matching features.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![Строка слоя со значком активного фильтра, где карта отрисовывает только соответствующие объекты](../assets/screenshots/filter-active-indicator.png){ width="760" }
  <figcaption>Активный фильтр показывает значок фильтра в строке слоя и скрывает несоответствующие объекты.</figcaption>
</figure>

## Очистка фильтра

Чтобы убрать фильтр, снова откройте вкладку **Filter** и удалите его условия (или его группы), чтобы
фильтр стал пустым, затем подтвердите кнопкой **OK**. Значок фильтра исчезает из строки слоя, и все
объекты слоя возвращаются на карту и в таблицу атрибутов.

## Что дальше

- [Импорт слоёв и управление ими](layers.md) - диалог свойств слоя и вкладка **Filter**.
- [Таблица атрибутов](table-of-attributes.md) - таблица, которую сужает фильтр.
- [Данные AIXM](aixm.md) - почему фильтровать можно только слои AIXM.

<!-- SHOTLIST: filter-tab-groups.png | filter-active-indicator.png -->
