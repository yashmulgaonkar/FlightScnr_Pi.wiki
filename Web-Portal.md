# Web Portal

Open from any device on your LAN:

`http://<hostname>.local` (default port **80**; change with `WEB_PORT` in `/etc/flightscnr.env`)

Portal preferences are stored on the Pi in `/var/lib/flightscnr/` and apply without wiping on update. Settings sections start collapsed; expand a card to edit.

## Main sections

| Section | Purpose |
| ------- | ------- |
| **Radar** | Center (lat/lon), range, distance/speed units, altitude floor/ceiling, custom accent color, runway centerline color, map style (dark / light / Voyager / VFR), compass, range rings, facing direction, sweep, precipitation, wildfires, airport overlays, ground vehicles, traffic mode (aircraft / marine / both), min speeds |
| **Favorite Locations** | Save up to 10 radar centers; search by ICAO; select / update / delete. Cycle on-device under Settings → Options → Favorite Locations |
| **Local ADS-B** | dump1090 / readsb / tar1090 URL and enable |
| **Alerts** | Military, emergency squawk, watch list, hide non-alerted aircraft |
| **Tracking** | Track a callsign; **route search** (origin + destination) for live flights |
| **Display & screens** | Brightness, rotation, flight-detail and clock timeouts, auto-return to clock, 12-hour clock, **radar clock HUD** (on/off, position, opacity, **dark mode**), **hourly chime** |
| **Off-Hours** | Night schedule - dim (slider 1–100) or turn off display |
| **Weather** | °C / °F; manual weather fetch |
| **ATC Audio** | Enable LiveATC, airport/channel, volume, quiet hours |
| **Bluetooth Speaker** | Scan, pair, and select a speaker for ATC and chime; switch USB vs Bluetooth output |
| **API keys** | FR24, Tomorrow.io, AirLabs, FlightAware / OpenSky (route fallback), aisstream.io, NASA FIRMS - save or save & restart |
| **Updates** | Check GitHub for new releases; **Update Now** runs `git pull` and re-syncs (git checkout required) |
| **System** | **Download settings** / **Upload & apply** backup; **Relaunch app**, **Reboot**, or **Shutdown** |

## Additional pages

| URL | Purpose |
| --- | ------- |
| `/stats` | Daily overhead flight counts and charts |
| `/closest`, `/farthest` | Maps and logs for closest / farthest aircraft seen |
| `/counter` | Raw flight counter JSON |

## Settings backup

**System → Download settings** exports portal preferences (radar, display, alerts, weather, off-hours, favourites, location, ATC, and API keys) as a `.config` file. The file includes secrets — keep it private. It does **not** include map caches, photos, or `/etc/flightscnr.env`.

**Upload & apply** restores a previous export and relaunches the app.

## Related

- [[Features]] - on-device screens and gestures
- [[Data Sources]] - which keys power which features
- [[Updates]] - updating from the portal
- [[Troubleshooting]] - stuck updates and touch issues
