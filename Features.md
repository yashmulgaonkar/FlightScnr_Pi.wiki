# Features

FlightScnr Pi shows live aircraft around your location on a circular radar, with rich flight details when you tap a plane. It combines **FlightRadar24 (FR24)**, live positions from **[adsb.fi](https://adsb.fi)** (free cloud feed - no local ADS-B dongle), optional **local dump1090/readsb**, **Tomorrow.io** weather with an automatic **Open-Meteo** fallback, and optional **AirLabs** / **FlightAware AeroAPI** / **OpenSky Network** route enrichment. Optional **LiveATC** audio plays to a USB or Bluetooth speaker, with an optional **LoFi** bed under that stream. Optional layers include **wildfires**, **USGS earthquakes**, and a split-flap **arrivals / departures** board for airports in range. An **ISS tracker** sits to the left of that board. The clock, forecast, settings, and portal can run in English, Dutch, German, French, Spanish, or Hungarian.

Settings, API keys, tracking, and updates are managed through the [[web portal|Web Portal]]. See [[Data Sources]] for the full source list.

## Round touch display

The UI is designed for a round touch LCD: the **4″** Waveshare DSI panel (**720×720**, default) or the **7″** Waveshare HDMI panel (**1080×1080**). FlightScnr detects which panel is attached and keeps a separate radar HUD layout for each, so one SD card works on both.

| Screen | How to open | What you see |
| ------ | ----------- | ------------ |
| **Radar** | Boot / home | Live aircraft, map background, sweep, compass, range rings at round distances, altitude tags; optional clock HUD with Home and LoFi controls; on-screen zoom **− / +**. The ISS icon appears when the station’s ground track is inside the visible disc |
| **Flight / vessel detail** | Tap traffic on radar | Airline logo or aircraft photo, route, type, altitude, speed, heading (vessel: name, type, photo); **Follow this Flight**; PREV / NEXT / RADAR; finger-scroll when content overflows |
| **Airport METAR** | Tap an airport pin | Frosted card: ident, flight category, wind, visibility, sky, temperature, altimeter. A board pill opens that field’s arrivals board. Airports without a METAR still show identity and service chips |
| **Radial target menu** | Tap when aircraft and airports stack | Wedges for each nearby target, with distance and bearing from home. Tap a wedge to open it |
| **Fire detail** | Tap a wildfire marker | Name, county, acres, containment, admin units (wrapped), and a location map; PREV / NEXT / RADAR footer |
| **Earthquake detail** | Tap a quake marker | Magnitude, depth, place, PAGER / tsunami when present; PREV / NEXT / RADAR footer |
| **Tracked flight** | Web portal → Track, or swipe right on radar | Route header with aircraft photo, progress bar, **great-circle route map** (including long-haul framing), LIVE/ETA, vertical speed ticker; pin to keep the screen open |
| **Follow / Live** | Swipe right again from Tracked, or **Follow this Flight** | Live-centered map. Shows **Following / Locating flight** while the pin resolves. A vanished flight clears tracking and shows a popup. Speed-based zoom is configurable |
| **Digital clock** | Swipe down from radar (or the chosen daytime / off-hours face) | Time, date, current weather. Footer power icon |
| **Analog clocks** | Swipe left from the digital clock | Standard analog face, then an altimeter-style night face |
| **Flieger chronograph** | Swipe left again | Chronograph clock with weather wells and the FLIGHTSCNRPI brand |
| **Moon** | Swipe left from Flieger | Moon phase, with moonrise / moonset. Swipe up returns to radar |
| **Weather Forecast** | Swipe right from the digital clock | Multi-day forecast (Tomorrow.io, or Open-Meteo when Tomorrow.io is unavailable) |
| **Arrivals / departures** | Swipe left on radar, or the METAR board pill | Split-flap board for airports in radar range (one field per page). Tap to switch arrivals and departures. Built from aircraft the radar already sees — no schedule API |
| **ISS** | Swipe left from the arrivals board | Flat world map, past track, future orbit, position, and the next pass. An astronaut button opens the crew list; the same button returns to the map |
| **About / details** | Swipe up from radar | Version, network, API status, portal URL. Footer power icon |
| **Update notes** | Tap the firmware-update bubble | Stacked GitHub **What’s Changed** notes, with **Update Now** on the device |
| **Settings** | Swipe left from About | Paged settings (see below), including Language, Targets, and clock faces |
| **Wi‑Fi setup** | First boot with no network, or when automatic hotspot is on and the link stays down | QR code to join the FlightScnr setup hotspot, then finish on your phone |
| **Safety disclaimer** | Every boot, before radar | Required Accept gate; optional on-device **Don't show again** enables an eight-second countdown on later boots |

<table>
<tr>
<td align="center" width="50%">

**Radar**

![Radar screen](assets/images/features/IMG_3336_hero.jpg)

</td>
<td align="center" width="50%">

**Flight detail**

![Flight detail](assets/images/features/IMG_3375_flightdetails.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Tracked flight**

![Tracked flight](assets/images/features/IMG_4947_tracked_flight.jpg)

</td>
<td align="center" width="50%">

**Follow / Live**

![Follow / Live screen](assets/images/features/IMG_4898_follow_live.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Clock & weather**

![Clock and weather](assets/images/features/IMG_3360_weather.jpg)

</td>
<td align="center" width="50%">

**Earthquake detail**

![Earthquake detail](assets/images/features/IMG_4902_earthquake_detail.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Fire detail**

![Fire detail](assets/images/features/IMG_4905_fire_detail.jpg)

</td>
</tr>
</table>

## Gestures and controls

- **Tap** an aircraft, vessel, fire, or earthquake marker → its detail screen. Tap an **airport** pin for a METAR card (flights and fires win when overlapping). When several targets sit under the finger, a **radial menu** asks which one you meant
- **Two-finger pinch** or the on-screen **− / +** buttons → zoom radar range (pinch needs multi-touch on **X11**; see [[Troubleshooting]] and [[Software Setup]]). Range steps follow the display unit (nm, mi, or km) and land on round distances
- **Swipe** between screens (see table above)
- **Swipe left on radar** → **arrivals / departures** board, then the **ISS tracker**. Swipe right from the ISS tracker returns to the board, then to radar
- **Swipe right on radar** → Tracked (when a track is active), then again → Follow / Live. Swipe left from Tracked returns to radar
- **Favorite locations** are not on a swipe. Tap the HUD **Home** icon for a card listing Custom, Home, and saved favorites (up to 10). Settings → Options → Favorite Locations does the same
- **Long-press then drag** on the radar (~0.5 s still hold, then move) → **pan the map** to a new center. Release after moving to save; release without moving cancels
- **Clock chain** from the digital clock: swipe **left** through analog → night altimeter → Flieger → moon; swipe **right** to the forecast. Swipe **up** from analog, Flieger, moon, or forecast returns to radar. The digital clock has no breadcrumb; spacing is the clock itself
- **Power icon** on the digital-clock footer and on About opens **Screen off**, **Reboot**, **Shut down**, and **Restart app**. Screen off blanks the backlight until the next touch. Reboot, shutdown, and restart ask for confirm. The radar rim stays clear of this glyph
- **Footer buttons** appear per screen: flight/fire/quake detail (PREV / NEXT / RADAR), Tracked (PIN / RADAR), the arrivals board (PIN / PREV / RADAR / NEXT / identity), About and Settings
- **Breadcrumb tap** (top label) navigates back one level on screens that show one
- **Finger-drag** scrolls long Settings, ATC / list pickers, and detail lists. A flick that already scrolled the list does not also activate the row under the finger. Overflow shows a curved right-rim scroll arc
- **List pickers** — multi-option Settings rows (favorites, range, map style, language, clock face, HUD position/style, quiet times, units, altitude/speed floors, traffic labels, aircraft ID, ATC airport/channel, and more) open a scrollable overlay
- **Auto-return** to the chosen clock when no aircraft are visible (optional). **Smart AutoFloor** can lower the altitude floor first; see below
- **Off-hours** schedule can dim the panel, turn it off, or force the clock screen at night. Daytime and off-hours can use different clock faces
- **Settings navigation** starts beside About: swipe up from Radar to **About**, then swipe left
- **Secondary screens** (flight/fire/quake detail, settings, and others) show a perimeter **timeout ring** that counts down before returning to radar

### Recenter the radar

After a long-press map pan (or **Settings → Display → Click to Set Radar Center**, which pans with **tap-center to save / tap-rim to cancel**), a **Center saved** dialog lets you:

- **Update &lt;favorite&gt;** - overwrite the active favorite location
- **Save as Home** - make it the home center
- **Tap the rim** - keep it as a one-off custom center

## On-device Settings pages

Swipe up from Radar to **About**, then swipe left into Settings. Settings is a paged screen (page dots at the top; PREV / NEXT / RADAR footer):

| Page | Contents |
| ---- | -------- |
| **Main** | Status hub — IP address, portal URL, CPU / RAM / temperature, latitude/longitude, and which API keys are present |
| **ATC** | LiveATC enable, volume, **Background Lofi Beats** (volume, prev/next, title scroll — shown once tracks exist), airport, channel, output (USB / Bluetooth), status. Airport and channel use list pickers |
| **Quiet** | LiveATC quiet-hours window (start / end) and a quiet-hours **dim** slider, including a screen-off control on that row |
| **Display** | **Language**, **date order** (month-day or day-month), facing calibrate, **Click to Set Radar Center**, compass, range rings, sweep, **tag leaders**, **color by altitude**, rim targets (plane or dot), units, radar range, zoom **− / +** and zoom position, rotation, background texture, brightness |
| **HUD & Volume** | Radar clock HUD on/off, position, dark mode, opacity, and chime / tracked / military / **ISS** / **earthquake voice** volumes, plus **board flip sound** |
| **Options** | Traffic labels, **aircraft ID** (flight number, callsign, tail, or alternate), favorite locations, min/max altitude, aircraft/vessel min speed, **basemap style**, VFR opacity |
| **Layers** | Traffic mode, precipitation, wildfires, **earthquakes**, airport centerlines, airport icons and icon style (classic pin or sectional chart), minimum airport size, ground vehicles, auto-idle clock, **Smart AutoFloor**, **daytime clock** and **off-hours clock**, alert toggles (military / emergency / hide non-alerted) |
| **Theme** | Accent color; runway centerline color for dark maps and for light maps; flight-number color for dark maps and for light maps. Type and altitude rows, and HUD chrome, stay on the theme |
| **Targets** | Per-category color, size, and symbol for planes, helicopters, drones, and vessels, plus compass rose and blip styling. **Auto** keeps the default look |
| **System** | **Start Wi‑Fi Setup**, screen off (tap to wake), relaunch app, reboot, shutdown (with confirm). Icons match the power menu |

Flight-detail and clock **timeouts** are set from the [[web portal|Web Portal]] (**Display, screens & volume**), not on-device. Language and date order are also on the portal **Language and Region** card. Clock format (12/24) and measurement units stay in their own controls and are not inferred from the language.

## Radar features

- Animated radar sweep with a configurable accent **color** (custom RGB for sweep, rings, and labels)
- Optional **compass rose**, **range rings**, and **sweep line** (toggle in portal)
- **Facing direction** - rotate the radar so “up” on the screen matches how the Pi is physically mounted (blips stay correct for non-north-up orientations)
- **Map tile background** - choose from:

  | Id | Label |
  | -- | ----- |
  | `dark` | Dark: Carto |
  | `osm` | Dark: OSM |
  | `stadia_dark` | Dark: Stadia (needs `STADIA_MAPS_API_KEY`) |
  | `black` | Dark: Flat (solid black, no tiles) |
  | `light` | Light: Carto |
  | `toner` | Light: Toner (needs `STADIA_MAPS_API_KEY`) |
  | `vfr` | Light: VFR (FAA sectionals, US) |
  | `seamap` | Nautical: Seamap (Open Waters depths and seamarks — not for navigation) |
  | `streets` | Street: Esri |
  | `voyager` | Street: Voyager (CARTO) |
  | `satellite` | Satellite: Esri |

  **Dark: Carto**, **Light: Carto**, and **Street: Voyager** need a free `CARTO_BASEMAPS_API_KEY`. Without it those tiles show an “API key required” watermark. **Dark: Stadia** and **Light: Toner** need `STADIA_MAPS_API_KEY`. OSM, Esri, Flat, VFR, and Seamap need no key. VFR and Seamap each have an opacity slider (lower = paler). Cached under `/var/lib/flightscnr/maps/`

<table>
<tr>
<td align="center" width="50%">

**Dark: Carto**

![CARTO dark map](assets/images/features/IMG_3367_carto_darkmap.jpg)

</td>
<td align="center" width="50%">

**Dark: OSM**

![Dark OSM basemap](assets/images/features/IMG_4909_dark_OSM.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Dark: Stadia**

![Dark Stadia basemap](assets/images/features/IMG_4910_dark_stadia.jpg)

</td>
<td align="center" width="50%">

**Dark: Flat**

![Dark Flat basemap](assets/images/features/IMG_4908_dark_flat.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Light: Carto**

![Light Carto basemap](assets/images/features/IMG_4911_light_carto.jpg)

</td>
<td align="center" width="50%">

**Light: Toner**

![Light Toner basemap](assets/images/features/IMG_4912_light_toner.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Light: VFR**

![FAA VFR sectional](assets/images/features/IMG_3411_VFR_map.jpg)

</td>
<td align="center" width="50%">

**Nautical: Seamap**

![Nautical Seamap](assets/images/features/IMG_4917_nautical_seamap.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Street: Esri**

![Street Esri basemap](assets/images/features/IMG_4913_street_ESRI.jpg)

</td>
<td align="center" width="50%">

**Street: Voyager**

![Voyager map](assets/images/features/IMG_3401_voyager_map.jpg)

</td>
</tr>
<tr>
<td align="center" width="50%">

**Satellite: Esri**

![Satellite Esri basemap](assets/images/features/IMG_4914_satellite_ESRI.jpg)

</td>
</tr>
</table>

- Optional **precipitation** overlay (LibreWXR, with RainViewer fallback)

  **Precipitation overlay**

  ![Precipitation overlay](assets/images/features/IMG_4918_precipitation_overlay.jpg)

- Optional **airport centerlines** and **airport icons** (OurAirports; chart style also uses FAA NASR services in the US, with a tower-frequency fallback). Classic pins are the default; sectional-chart symbols are the other style. A **minimum airport size** filter thins the overlay. Icons are skipped on VFR charts. Tap an icon for a METAR card
- Optional **ground vehicles** when ADS-B reports GRND/GVEH/SERV-type codes
- **Aircraft-type icons** (jet, turboprop, helicopter, military, light single/twin props, and more). Helicopter rotors spin while that type is on screen. Tracked and alerted blips get a soft pulsing halo
- **Aircraft ID** on the tag: flight number (default), ATC callsign, tail number, or alternate (cycles the ones that differ, about every 2.5 s). Light and dark flight-number colors are tunable; type and altitude rows stay on the theme
- Optional **tag leaders** (“hockey sticks”) — diagonal leader + underline from the identity line to the blip, same color as the blip; only drawn when traffic labels are on
- Optional **rim targets**: out-of-range aircraft on the bezel as a small plane (default) or a dot
- Aircraft heard on a local dump1090/readsb feed show a `*` before the identity on the tag
- Optional **color by altitude** - ADS-B Exchange–style altitude color gradient

  **Color by altitude**

  ![Color by altitude](assets/images/features/IMG_4926_color_by_altitude.jpg)

- **Minimum altitude floor** / ceiling and min-speed filters to declutter traffic. Optional **Smart AutoFloor** (needs Auto Idle Clock) lowers the saved floor by 500 ft after 5 seconds with no visible aircraft, down to 0 ft, then restores it as traffic climbs back. AIS vessels do not affect AutoFloor
- **Alert mode**: highlight military aircraft, emergency squawks (7700/7600/7500), or a custom watch list; optionally hide non-alerted traffic. Paint priority: emergency solid red → watch aqua → military flash (watchlisted military pulses aqua↔red). A pulsing **alert rim flash** around the bezel signals when an alerted aircraft is in range

  **Alert rim flash**

  ![Alert mode / rim flash](assets/images/features/IMG_4932_alert_rim_flash.jpg)

- **Traffic labels**: choose which tags are drawn - aircraft, marine, both, or off (Settings → Options, or the portal)
- Distance / speed units: nm+kts, mi+mph, km+kph, and mixed options
- **Favorite locations** — save up to 10 radar centers. Open them from the HUD **Home** icon or Settings → Options → Favorite Locations. Saved favorites that duplicate Home are skipped. A short name confirms the new center

  **Favorite locations**

  ![Favorite locations](assets/images/features/IMG_4946_favorite_locations.jpg)

## Language and region

The clock, date, forecast, Tomorrow.io weather descriptions, on-device settings, and the web portal can use **English**, **Nederlands**, **Deutsch**, **Français**, **Español**, or **Magyar**. English is the default and the per-message fallback.

Choose **Language** and **Date order** on the device under **Settings → Display**, or in the portal **Language and Region** card. Saving redraws the display and portal without requesting new weather. **System** language is an explicit choice: it reads `FLIGHTSCNR_SYSTEM_LOCALE`, then the host locale (`LC_ALL`, `LC_MESSAGES`, `LANG`). It is never selected automatically. Date order and the 12/24-hour clock stay independent of language. Provider names, airport codes, route-source identifiers, units, and anything you type stay in English.

A missing or damaged translation falls back to English for that string. New languages ship as firmware files (`flightscnr/i18n/locales/<locale>/`); the portal has no catalog upload. See the [translation guide](https://github.com/yashmulgaonkar/FlightScnr_Pi/blob/main/flightscnr/docs/i18n.md).

## Clock faces and the moon

Swipe down from the radar to the clock you chose for this time of day. **Settings → Layers** (and the portal display card) set a **daytime clock** and a separate **off-hours clock**:

| Face | What it is |
| ---- | ---------- |
| **Digital** | Time, date, and current weather |
| **Analog** | Classic analog dial |
| **Analog (altimeter, night)** | Night altimeter-style face |
| **Flieger chronograph** | Chronograph with weather wells |

Swipe left from the digital clock to walk the other faces, then the **moon** screen (phase, moonrise, moonset). Forecast is a swipe right from the digital clock only.

## Arrivals and departures board

Swipe left on the radar, or tap the board pill on an airport METAR card. The board lists arrivals or departures for airports inside the current radar range, one airport per page. Rows come from aircraft the radar is already tracking, so there is no schedule API and no extra key. The altitude floor does not hide board rows.

- Footer arrows change airport; a tap morphs the flaps between arrivals and departures
- Tap a row for an aircraft tile (identity and photo when one exists)
- **PIN** holds the board open
- The identity control chooses tail number, flight number, or callsign
- Optional **board flip sound** (HUD & Volume, or the portal) plays a split-flap clatter while tiles turn. It follows the master sound switch and off-hours

## LoFi beats

Optional background music under LiveATC. It plays only while ATC audio is on, so it follows ATC quiet hours.

- Portal **LoFi Beats** card, or **Settings → ATC** once tracks are installed
- Download the starter playlist from the portal (about 190 MB, from a GitHub Release pack — the audio is not stored in git). You can turn individual built-in tracks off, preview them, or upload your own MP3s
- Volume, prev/next rim pill, and scrolling track name are separate switches
- Tap the LoFi name on the radar HUD for a play / disable tile

## Smart AutoFloor

**Smart AutoFloor** (portal Radar card, or Settings → Layers) needs **Auto Idle Clock**.

When the radar has no visible aircraft for about five seconds, the floor drops one 500 ft step, repeating down to 0 ft. The saved **Min altitude** stays the standard and is restored as soon as traffic at that floor is back. A higher step is tried only while the current floor already has traffic, and never above the saved standard. Vessels do not count. If the floor reaches 0 ft and the picture is still empty, Auto Idle Clock opens as usual.

## Power menu

The digital clock footer and the About screen show a power icon (the radar rim does not). It opens:

- **Screen off** — backlight off until the next touch. This overrides the off-hours schedule until you wake the panel
- **Reboot**, **Shut down**, and **Restart app** — each confirms before it runs

The same actions are on **Settings → System** and the portal **System** card.

## Radar clock HUD

Optional frosted **clock HUD** on the radar (portal → Display, screens & volume, or on-device Settings):

- Time, weather, wind, and color-coded **US AQI** at a glance. AQI comes from Open-Meteo, needs no API key, and is cached for about 30 minutes
- **Home** icon opens the favorite-location card. A **LoFi** control shows while background beats are enabled
- Position top or bottom; adjustable opacity
- Optional **HUD dark mode** — dark pill with light glyphs (default is light frosted glass)
- Optional **hourly chime**, **tracked-flight enter-range sound**, **military-aircraft sound**, **ISS enter sound**, **earthquake voice alert**, and **board flip sound**, each with its own enable switch and volume. The ISS tone plays once when the station enters the radar disc and the rim flashes white; turning the sound off does not disable that flash
- Tap a HUD audio icon (master, chime, alert, ATC, or LoFi) to open its volume popover; drag the slider to set level. Master volume scales all HUD audio paths
- **Long-press** a HUD audio icon to mute or unmute that channel without changing its saved volume
- Sound alerts respect display off-hours and ATC quiet hours where applicable; preview controls can still be used for testing

![HUD light mode](assets/images/features/IMG_3388_HUD_lightmode.jpg) · ![HUD dark mode](assets/images/features/IMG_3387_HUD_darkmode.jpg)

![HUD audio / detail controls](assets/images/features/HUD_details.jpg)

## Compass facing / orientation

By default the radar is **north-up**. If the display is mounted so the top of the screen does not face north, set a **facing direction** so aircraft and the compass rose match the real world.

**Facing** is the real-world direction at the **top** of the screen: `0` = north, `90` = east, `180` = south, `270` = west (any 0–359° value is allowed).

**On the device**

1. Swipe up → **About** → swipe left → **Settings** → **Display** → tap **Facing**
2. Traffic drawing and ADS-B refresh pause; drag around the screen to rotate the rose, crosshairs, and map
3. **Tap center** to save, or **tap the rim** to cancel

**On the web portal**

- **Radar** → **Facing direction (degrees)** → enter `0`–`359` → **Save radar settings**

Stored in `/var/lib/flightscnr/round_touch_settings.json` and survives updates.

## Tracked flight and Follow

Pick any callsign in the web portal (or swipe right on radar when a track is active). The Tracked display shows:

- Origin → destination, airline / flight id, and aircraft type
- An **aircraft photo** (or airline wordmark) beside the header when one is available
- A **progress bar** with a moving plane icon and live stats (time remaining, distance, vertical speed)
- A compact **great-circle route map** under the stats - flown vs remaining path over the same basemap style as the radar (including long-haul routes). Changing radar map style refreshes the Track map too
- **PIN** to keep the screen open while you leave the portal

Swipe right again, or tap **Follow this Flight** on the detail screen, for **Follow / Live**: a live-centered map for that aircraft. Position fallbacks are ordered under portal → **Position Sources**. The live pin keeps updating while Follow is open (faster poll on that screen). Zoom follows ground speed between portal min/max bounds, and the map can optionally rotate to heading. If the flight disappears, tracking clears and a popup says so. Airport symbols on Follow use the same icon style and minimum size as the radar.

![Follow / Live map](assets/images/features/IMG_4898_follow_live.jpg)

Flights not yet airborne can use **AirLabs** schedule data when configured. Route enrichment order is set under portal → **Route Sources** (or `ROUTE_SOURCE_ORDER`).

## Aircraft photos and marine AIS

Flight detail and the Track screen can show a photo of the aircraft when one is available. Lookup order:

1. Airframe pin (manual / curated)
2. [planespotters.net](https://www.planespotters.net/) by ICAO hex
3. planespotters.net by registration
4. Wikimedia Commons **airline + type** (preferred branded match)
5. Wikimedia Commons generic type (flight detail only)

On the **Track** screen, generic type Commons photos are skipped so you do not get the wrong airline livery; airline+type matches are still allowed. Photographer credit is shown on screen when the source provides it. Balloons do not get an aircraft photo. Inactive airline records are filtered out; military traffic can show its callsign.

![Aircraft / flight detail](assets/images/features/IMG_3375_flightdetails.jpg)

Marine traffic uses live AIS when the radar traffic mode is marine or both. [aisstream.io](https://aisstream.io/) is used when its API key is set. If that key is missing, the socket fails, or the feed stays silent, positions fall back to the anonymous [Open Waters AIS](https://openwaters.io/api/ais/) stream (an optional Open Waters token raises the area cap). Vessels appear on the same radar as aircraft. Vessel detail photos are fetched from [Wikimedia Commons](https://commons.wikimedia.org/) by ship name / IMO when possible. aisstream.io is still often unreliable — see [[Troubleshooting]].

![Marine AIS traffic on radar](assets/images/features/IMG_3391_marinetraffic.jpg)

![Marine vessel photo](assets/images/features/IMG_3393_marinedetails.jpg) · ![Marine vessel photo](assets/images/features/IMG_3396_marinedetails2.jpg)

## ATC audio

Optional **LiveATC** streams play through `mpv` to a **USB** or **Bluetooth** speaker:

- Enable and pick airport/channel in the portal (**ATC Audio**) or on-device (**Settings → ATC**)
- Pair a Bluetooth speaker on the portal (**Bluetooth Speaker**); the on-screen ATC page can reconnect quickly
- Channel lists load from a local seed, then refresh via LiveATC search (`curl-cffi` Cloudflare bypass)
- Playback can resume after reboot when it was left playing; quiet hours block auto-start/resume
- Disabling ATC or changing airport/channel stops the current stream (fixed in **2026.8.3.4**)
- Requires: `sudo apt install mpv bluez libspa-0.2-bluetooth pulseaudio-utils` (also installed by `install-pi.sh` when available)

![ATC settings](assets/images/features/IMG_3385_ATC_menu.jpg) · ![ATC channel picker](assets/images/features/IMG_3386_ATC_menu2.jpg)

By default audio is gated to a USB (or selected Bluetooth) sink so the Pi does not open HDMI/headphone paths with no usable speaker. See `.env.example` (`FLIGHTSCNR_REQUIRE_SPEAKER`, `FLIGHTSCNR_AUDIO_ALLOW_BUILTIN`).

## Safety disclaimer

The safety disclaimer is shown before any operational feature at every boot:

- Tap **Accept** to continue.
- On the physical display only, check **Don't show again** before accepting to remember the current disclaimer version.
- Later boots show **Continuing in 8…1** with no Accept button and unlock automatically when the countdown ends.
- Unchecking the box during that countdown clears the remembered choice for the next boot.
- A disclaimer text/version change invalidates the saved choice.
- The [[web portal|Web Portal]] System card can clear saved acceptance, but cannot enable or restore it.

![Safety disclaimer screen](assets/images/placeholder.png)

## Update-available notices

The display checks for releases about every eight hours. When a newer release is found:

- The splash and About screens show the available version.
- Radar shows a dismissible **Firmware Update Available** bubble opposite the HUD (reappears after reboot until that version is installed or dismissed). Tap it for on-device **What’s Changed** notes and **Update Now**.
- Dismissal lasts for that release; a newer release makes the notice appear again.
- Dismissing also skips **auto-install during off-hours** for that version.
- **Hide update banner** (portal Updates) suppresses the on-screen bubble without turning on auto-install.
- While **Auto-install during off-hours** is on, the banner stays hidden and the install is silent. A dedicated **auto-update time** (HH:MM or HH:MM:SS) runs in a window about an hour after that clock time instead of the Off-Hours window.

![Firmware update available bubble](assets/images/placeholder.png)

Install updates from the portal’s **Updates** card (**Update Now**, **Later tonight**, or off-hours auto-install). See [[Updates]].

## Weather

Tomorrow.io is the preferred source for current conditions and the daily forecast. **Open-Meteo takes over automatically** when the Tomorrow.io key is missing, its portal switch is off, its quota is reached, or a request fails. No Open-Meteo key is required. Tomorrow.io is tried again on the next allowed refresh. If both services fail, the clock and forecast keep the last readings. The on-screen credit names whichever provider supplied the data; Tomorrow.io icon artwork stays credited separately.

## ISS tracker

Swipe left from the arrivals board. The screen shows a flat world map in the tracked-flight map style, the station icon, a solid track behind it, and a dashed future orbit. Telemetry under the map includes position, altitude, speed, how fresh the fix is (**UPDATED**), and the next pass over home. The astronaut button opens **IN SPACE**; the same button, then showing a world map, returns to the ISS map. Pin holds the screen; otherwise it times out like the arrivals board.

When the ISS ground track enters the visible radar disc, the same icon is drawn with the other aircraft. That entry plays Quindar tones once and flashes the rim white. Leave and re-enter to hear it again. The first look after boot does not chime if the station is already overhead. **Settings → HUD** and the portal **Display** card have an **ISS sound** switch, volume slider, and preview.

Position comes from [Where the ISS at?](https://wheretheiss.at/), then [open-notify](http://open-notify.org/) if that fails. The crew list comes from the [international-space-station-APIs](https://corquaid.github.io/international-space-station-APIs/) people-in-space feed. No API key is required.

## Wildfires

Optional **wildfire** markers on the radar:

| Region | Source | API key? |
| ------ | ------ | -------- |
| California | [CAL FIRE](https://www.fire.ca.gov/incidents) | No |
| Rest of USA / Canada | [NIFC WFIGS](https://data-nifc.opendata.arcgis.com/) (AirNow large-fire layer) | No |
| Outside USA / Canada | [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/api/area/) VIIRS NRT | Free [MAP_KEY](https://firms.modaps.eosdis.nasa.gov/api/map_key/) under portal → API Keys |

Fire Details shows name, county, acres, containment, and admin units when the source provides them. Enable **Show wildfires** (Radar card or Settings → Layers). Tap a fire icon for its detail screen. Data refreshes every 15 minutes and immediately after recenter or boot.

<table>
<tr>
<td align="center" width="50%">

**Wildfire marker**

![Wildfires on radar](assets/images/features/wildfire_marker.png)

</td>
<td align="center" width="50%">

**Fire detail**

![Fire detail](assets/images/features/IMG_4905_fire_detail.jpg)

</td>
</tr>
</table>

## Earthquakes

Optional **USGS** earthquake markers on the radar:

- Enable **Show earthquakes** (portal Radar card or Settings → Layers)
- Global **M2.5+** epicenters from the [USGS catalog](https://earthquake.usgs.gov/) — **no API key**
- Tap a marker for magnitude, depth, place, and PAGER / tsunami when present. The count on that screen is the number of [Did You Feel It](https://earthquake.usgs.gov/data/dyfi/) **reports**, not a census of people who felt the shaking. The same row can show estimated intensity (MMI)
- Refresh about every minute and on recenter; events older than about **36 hours** are dropped
- Optional **Earthquake alert** voice (portal Display, screens & volume, or Settings → HUD & Volume): once per new **M3.0+** event in radar range. Not early warning — catalog events can be minutes old. Needs the layer on plus a USB or Bluetooth speaker; silent during quiet hours and display off-hours

<table>
<tr>
<td align="center" width="50%">

**Earthquake marker**

![Earthquakes on radar](assets/images/features/earthquake_marker.png)

</td>
<td align="center" width="50%">

**Earthquake detail**

![Earthquake detail](assets/images/features/IMG_4902_earthquake_detail.jpg)

</td>
</tr>
</table>

## Email alerts (optional)

Set an `EMAIL` address in `/etc/flightscnr.env` to receive email summaries for notable overhead flights (with an optional map link). Sender credentials use `EMAIL_SENDER` / `EMAIL_PASSWORD`; see `.env.example`. Leave `EMAIL` blank to disable.
