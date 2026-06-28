# Coordinates & Go To Location

AixmViewer continuously reports the position under your pointer, lets you copy a point to the
clipboard, can tell you *what is here* by reverse-geocoding a point, and lets you jump to a
typed coordinate. This page covers all four, and is clear about one important limit: there
is **no place-name search**.

## The live coordinate readout

As you move the pointer over the map, a coordinate chip at the bottom-right updates with the
position under the cursor. It is formatted according to your settings:

| Format | Setting value | Example |
| --- | --- | --- |
| Degrees-minutes-seconds (default) | `DMS` | `Lat: 40°07'24.5600"N · Lon: 044°23'30.1200"E` |
| Decimal degrees | `DD` | `Lat: 40.1235 · Lon: 44.3917` |

Two settings control this, both in the **Map** category of
[Settings](../settings/settings-reference.md):

- **Coordinate format** (`CoordinateFormat`) - `DMS` or `DD`. The default is `DMS`.
- **Coordinate precision** (`CoordinatePrecision`) - the number of decimal places, `0`–`8`,
  default `4`.

Changes take effect immediately when you save settings - the readout re-formats live.

!!! note "Position only"
    The readout shows latitude and longitude only. There is no elevation, and no MGRS or
    other grid format.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      coordinate-readout.png
save to:   docs/assets/screenshots/coordinate-readout.png
scenario:  Move the pointer over the map so the bottom-right coordinate chip shows
           a value. Capture once in DMS and, if convenient, again in DD.
app state: Any; data optional. DMS is the default format.
capture:   A crop of the bottom-right of the map showing the coordinate chip.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The live coordinate readout chip at the bottom-right of the map](../assets/screenshots/coordinate-readout.png){ width="520" }
  <figcaption>The coordinate chip tracks the pointer, formatted per your settings.</figcaption>
</figure>

## Copy Coordinates

To put a point on the clipboard, right-click the map and choose **Copy Coordinates**. The
coordinates under the pointer are copied as text, using the same format and precision as the
live readout (`DMS` or `DD`). Paste them into any other application.

## Location Info - "What's here?"

Right-click the map and choose **Location Info** to open the **Location Info** panel, which
answers *"what's here?"* for the clicked point. It looks the point up with the **OpenStreetMap
Nominatim** reverse-geocoding service and shows the result in the left-docked panel.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      location-info-panel.png
save to:   docs/assets/screenshots/location-info-panel.png
scenario:  Right-click a populated area (e.g. a city) and choose Location Info.
           Wait for the result so all sections are filled in.
app state: Online connection required (Nominatim lookup). Any data.
capture:   The Location Info panel, ideally showing all sections and the OSM
           attribution footer.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Location Info panel with reverse-geocoded details for a point](../assets/screenshots/location-info-panel.png){ width="420" }
  <figcaption>Location Info reverse-geocodes the clicked point via OpenStreetMap Nominatim.</figcaption>
</figure>

The panel is organised into sections:

| Section | Contents |
| --- | --- |
| **Header** | The clicked coordinates, and the place's display name in bold. |
| **General Information** | Name, type, category, place rank, importance, and OSM class / type / ID. |
| **Address** | Road, city, county, state, postcode, country, and other address parts that apply. |
| **Bounding Box** | The south, north, west, and east bounds of the matched place. |
| **Footer** | The attribution *"Data © OpenStreetMap contributors."* |

While the lookup runs, the panel shows a loading state; if the lookup fails (for example with
no connection), it shows an error state instead.

!!! warning "Location Info needs an internet connection"
    Reverse geocoding is performed by the online OpenStreetMap Nominatim service. Without a
    connection the lookup cannot complete and the panel shows an error. The request has a
    10-second timeout.

!!! info "The Location Info panel stays open"
    Location Info docks on the left and is not closable. Right-click another point and choose
    **Location Info** again to look up a new place in the same panel.

## Go To Location

Right-click the map and choose **Go To Location** to open a small panel at the bottom-center
where you type a coordinate to jump to. It is a **numeric coordinate entry**, with a
segmented switcher to choose how you enter the value:

- **DD** - two numeric boxes: latitude (`-90` to `90`) and longitude (`-180` to `180`), then
  a **Go** arrow.
- **DMS** - separate degrees / minutes / seconds boxes for latitude and longitude, with
  N/S and E/W toggles, then **Go**.

<!-- SCREENSHOT ----------------------------------------------------------------
file:      go-to-location-panel.png
save to:   docs/assets/screenshots/go-to-location-panel.png
scenario:  Right-click the map and choose Go To Location. Show the panel, ideally
           once in DD mode and once in DMS mode.
app state: Any; data optional.
capture:   The Go To Location panel at the bottom-center of the map.
---------------------------------------------------------------------------- -->
<figure markdown="span">
  ![The Go To Location numeric-entry panel](../assets/screenshots/go-to-location-panel.png){ width="520" }
  <figcaption>Go To Location takes typed coordinates in DD or DMS and zooms to them.</figcaption>
</figure>

Enter a coordinate and click **Go**. The map animates to that point and zooms to a box about
**1 km** across around it. No marker is placed.

!!! note "The panel's format is independent of your settings"
    The DD/DMS switcher in this panel defaults to **DD** and is separate from the global
    **Coordinate format** setting used by the readout and Copy Coordinates. Switch it here as
    you prefer.

!!! warning "There is no place-name search"
    Go To Location accepts **coordinates only** - you cannot type a city, airport, or address
    name to fly there. All geocoding in AixmViewer is **reverse-only**: you can turn a point
    *into* a place description with **Location Info**, but there is no forward (name-to-place)
    search anywhere in the app.

## Where to go next

- See where these actions live in [The Map View](map-view.md).
- Change the coordinate format in [Settings](../settings/settings-reference.md).
- Measure a distance in [The Measure Tool](measure.md).

<!-- SHOTLIST: coordinate-readout.png | location-info-panel.png | go-to-location-panel.png -->
