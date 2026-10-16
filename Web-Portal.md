# Web Portal

Open from any device on your LAN:

`http://<hostname>.local` (default port **80**; change with `WEB_PORT` in `/etc/flightscnr.env`)

Portal preferences are stored on the Pi in `/var/lib/flightscnr/` and apply without wiping on update. Settings sections start collapsed; expand a card to edit. The search box at the top jumps to a matching control. The portal uses the same language catalog as the round display.

![Web portal home](assets/images/placeholder.png)

## Main sections

| Section | Purpose |
| ------- | ------- |
| **Language and Region** | Display language (English, Dutch, German, French, Spanish, Hungarian, or **System**) and date order (month-day or day-month), with a localized date preview. Saving redraws the display and portal and does not fetch weather. Clock format and measurement units stay in their own sections |
| **Radar** | Center (lat/lon), range, distance/speed units, altitude floor/ceiling, **Smart AutoFloor** (needs Auto Idle Clock), accent and runway colors (dark and light maps), flight-number colors (dark and light maps), **map style** (Carto / OSM / Stadia / Flat / Toner / VFR / **Seamap** / Esri / Voyager / satellite) with **VFR** and **Seamap opacity**, compass, range rings, **color by altitude**, **tag leaders**, facing direction, sweep, precipitation, wildfires, **earthquakes**, airport overlays (style and minimum size), arrivals-board identity, ground vehicles, traffic mode (aircraft / marine / both), **traffic labels**, **aircraft ID** (flight number, callsign, tail, alternate), min speeds |
| **Favorite Locations** | Save up to 10 radar centers; search by ICAO; select / update / delete. On the radar, open them from the HUD **Home** icon, or Settings → Options → Favorite Locations |
| **Local ADS-B** | dump1090 / readsb / tar1090 URL and enable (off by default on fresh installs). The card shows reachability, aircraft in the feed, and feed errors. Local tracks are marked with `*` on the radar tag |
| **Route Sources** | Edit / save `ROUTE_SOURCE_ORDER` (`airlabs`, `flightaware`, `opensky`); omit a source to disable it; leave blank for default |
| **Position Sources** | Drag-reorder fallbacks for the Follow / Live map; optional rotate-map-to-heading; speed-based zoom bounds; reset to default order |
| **Alerts** | Military, emergency squawk, flight-number / registration / aircraft-type watch lists, hide non-alerted aircraft |
| **Tracking** | Follow one flight number or registration worldwide; **route search** (origin + destination) for live flights |
| **Display, screens & volume** | Brightness, rotation, flight-detail and clock timeouts, auto-return to clock, daytime and off-hours **clock faces**, 12-hour clock, **radar clock HUD** (on/off, position, opacity, **dark mode**), hourly chime, tracked enter-range and military sounds, **ISS sound**, **earthquake voice**, **board flip sound**, each with enable, volume, and preview |
| **LoFi Beats** | Background music under LiveATC: enable, volume, prev/next pill, scrolling title, starter-playlist download, per-track preview and disable, MP3 upload |
| **Off-Hours** | Night schedule — **dim** (slider) or **turn off** display; optional **Show clock during off-hours** (can combine with dim/off). Also the default night window for [[Updates|Updates]] auto-install |
| **Targets** | Color, size, and symbol for planes, helicopters, drones, and vessels, plus compass rose and blip styling. Matches Settings → Targets. **Auto** keeps the default look |
| **Weather** | °C / °F. Tomorrow.io is preferred when enabled. Open-Meteo supplies weather automatically when Tomorrow.io is off, missing, or failing. Manual fetch bypasses the local cache, clears the Tomorrow.io backoff, and still falls back to Open-Meteo. Scheduled refresh is :01 / :31 |
| **ATC Audio** | Enable LiveATC, airport/channel, volume, quiet hours |
| **Bluetooth Speaker** | Scan, pair, select, and **Forget** a speaker for ATC, LoFi, and chime; switch USB vs Bluetooth output |
| **API keys** | FR24, Tomorrow.io, AirLabs, FlightAware / OpenSky (route fallback), ADS-B Exchange (optional position fallback), aisstream.io, optional **Open Waters AIS** token, NASA FIRMS, **CARTO basemaps**, **Stadia Maps** — save or save & restart. Per-source **enable toggles** turn a source off without deleting its key |
| **Updates** | Check GitHub; **Update Now**; **Later tonight**; **Auto-install during off-hours**; optional **auto-update time**; **Hide update banner**; **Finish install**; **Repair & Update** when needed |
| **System** | **Automatic Wi‑Fi setup hotspot** (default on) and **Start Wi‑Fi setup**; **Download settings** / **Upload & apply**; **Download diagnostics** (keys redacted); view and **clear saved disclaimer acceptance**; **Relaunch app**, **Reboot**, or **Shutdown** |
| **Master Caution** | **Wipe & reinstall** (two confirms) — deletes checkout, settings, keys, watch lists, and maps, then reinstalls from GitHub and reboots. Does **not** touch Wi‑Fi or dump1090. Download settings first if you want a backup. If the button fails with a sudo error, run **Update Now** or **Finish install** once so sudoers is updated |

![Route Sources card](assets/images/placeholder.png) · ![Position Sources card](assets/images/placeholder.png)

![Updates card](assets/images/placeholder.png) · ![Master Caution wipe](assets/images/placeholder.png)

## Additional pages

| URL | Purpose |
| --- | ------- |
| `/stats` | Overhead statistics: daily counts, daily average, busiest day, peak hour / day-of-week, and hour / day / airline / local-vs-flyover charts, plus a clickable daily log |
| `/stats/<date>` | Per-day drill-down for a single date (from the `/stats` daily log) |
| `/closest`, `/farthest` | Maps and logs for the closest / farthest aircraft seen |
| `/counter` | Raw flight counter JSON |
| `/wifi` | Captive Wi‑Fi setup page (scan, connect, try saved) shown on the setup hotspot |

## Settings backup

**System → Download settings** exports portal preferences (radar, display, alerts, weather, off-hours, favourites, location, ATC, language, and API keys) as a `.config` file. The file includes secrets — keep it private. It does **not** include map caches, photos, LoFi uploads, or `/etc/flightscnr.env`.

**Upload & apply** restores a previous export and relaunches the app. Remembered safety-disclaimer acceptance is intentionally not restored from backups. `display_language` and date order are kept across a normal update.

**Download diagnostics** builds a zip for support (Pi model, OS, disk, recent logs). API keys are redacted. Attach it on Discord or a GitHub issue.

## Safety disclaimer reset

The System card reports whether the current disclaimer version is remembered. **Clear saved disclaimer acceptance** makes the next boot wait for a physical touchscreen Accept.

For safety, the portal cannot enable or restore **Don't show again**. That choice can only be made on the device.

## Related

- [[Features]] - on-device screens and gestures
- [[Data Sources]] - which keys power which features
- [[Updates]] - updating from the portal
- [[Troubleshooting]] - stuck updates and touch issues
