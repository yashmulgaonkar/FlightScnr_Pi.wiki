# Credits and License

Synced from the [FlightScnr_Pi](https://github.com/yashmulgaonkar/FlightScnr_Pi) main repository (`README.md`, `NOTICE`, and asset attribution files).

## Credits

- Parts of this repo are based on code by [c0wsaysmoo](https://github.com/c0wsaysmoo), used with their prior written permission. Thank you!
- AIS WebSocket client design adapted from [capsule-radar-ais](https://github.com/socquique/capsule-radar-ais) (MIT).
- Aircraft photos courtesy of [planespotters.net](https://www.planespotters.net/) contributors (when credited on screen).
- Vessel photos from [Wikimedia Commons](https://commons.wikimedia.org/) contributors under their respective licenses.
- LiveATC channel discovery via Cloudflare-bypass search inspired by [pyliveatc](https://github.com/LeMetadatarr/pyliveatc).
- Precipitation radar tiles primarily from **[LibreWXR](https://librewxr.net/)** by Joshua Kimsey (public API [`api.librewxr.net`](https://api.librewxr.net/)), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Fallback: [RainViewer](https://www.rainviewer.com/). See [`flightscnr/display/round_touch/PRECIP_ATTRIBUTION.md`](https://github.com/yashmulgaonkar/FlightScnr_Pi/blob/main/flightscnr/display/round_touch/PRECIP_ATTRIBUTION.md).
- Nautical **Seamap** tiles and the AIS fallback stream are from [Open Waters](https://openwaters.io/) ([Seamap style](https://github.com/openwatersio/seamap)). Seamap is not for navigation. On-chart credit: © Open Waters: Seamap.
- Translation catalogs are adaptations of FlightScnr Pi and stay under CC BY-NC-SA 4.0. Shipped manifests: Dutch, German, French, and Spanish coordinated by jmwijnholds (machine-assisted draft); Hungarian by [Csaba Csanaki](https://github.com/cscsanaki). Commercial use of the catalogs is prohibited without separate permission from the original author. Contributor guide: [`flightscnr/docs/i18n.md`](https://github.com/yashmulgaonkar/FlightScnr_Pi/blob/main/flightscnr/docs/i18n.md).
- Newer-panel overlay (`4-DSI-TOUCH-C`) contributed by [@Matzebhv](https://github.com/Matzebhv) in [#207](https://github.com/yashmulgaonkar/FlightScnr_Pi/issues/207).
- Burn-in protection (idle auto-dim, idle screen-off, and pixel shift), a Wi-Fi probe fix, and test fixes contributed by [@mattbaylisFL](https://github.com/mattbaylisFL) in [#273](https://github.com/yashmulgaonkar/FlightScnr_Pi/pull/273), [#274](https://github.com/yashmulgaonkar/FlightScnr_Pi/pull/274), [#275](https://github.com/yashmulgaonkar/FlightScnr_Pi/pull/275), [#276](https://github.com/yashmulgaonkar/FlightScnr_Pi/pull/276).

### Asset attributions

- **Aircraft radar icons** - a subset from [adsb-tracker](https://github.com/jiang-yi/adsb-tracker/tree/master/public/assets/icons) by jiang-yi; remaining icons created in Inkscape. See `flightscnr/assets/aircraft/ATTRIBUTION.md`.
- **Country flag PNGs** - converted from [hampusborgos/country-flags](https://github.com/hampusborgos/country-flags) SVG sources (public domain / CC0). Used for AIS vessel flag-of-registry. See `flightscnr/assets/flags/ATTRIBUTION.md`.
- **Tomorrow.io weather icons** - from the [Tomorrow.io weather code library](https://github.com/Tomorrow-IO-API/tomorrow-weather-codes), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Include a “Powered by Tomorrow.io” attribution when used. See `flightscnr/assets/weather/ATTRIBUTION.md`.
- **Open-Meteo weather data** - current conditions and forecasts when Tomorrow.io is unavailable, under [CC BY 4.0](https://open-meteo.com/en/terms). The public API is non-commercial. The display credits the provider that supplied the reading, separately from the Tomorrow.io icons. The fallback was contributed by [@ajanvier](https://github.com/ajanvier).
- **Precipitation radar (LibreWXR / RainViewer)** - live tiles; LibreWXR API data is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). On-device corner credit shows `© LibreWXR` or `© RainViewer`. See `flightscnr/display/round_touch/PRECIP_ATTRIBUTION.md`.
- **Arrivals / departures icons** — `plane_arrival.png` and `plane_departure.png` are Font Awesome Free 7.3.1, [CC BY 4.0](https://fontawesome.com/license/free), copyright 2026 Fonticons, Inc. See `flightscnr/assets/FONTAWESOME_ATTRIBUTION.md`.
- **Split-flap sound** — `flap_transition.mp3` is from [FlipOff](https://github.com/magnum6actual/flipoff) (MIT). See `flightscnr/assets/FLAP_TRANSITION_ATTRIBUTION.md`.
- **Moon photograph** — NASA Scientific Visualization Studio “Moon Phase and Libration, 2026” (public domain; credit requested). Moonrise/moonset icons by Yash Mulgaonkar (CC BY-NC-SA 4.0). See `flightscnr/assets/moon/ATTRIBUTION.md` and `flightscnr/assets/weather/moon/ATTRIBUTION.md`.
- **Settings background pattern** — “Topography” from [Hero Patterns](https://heropatterns.com) by Steve Schoger, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `flightscnr/assets/patterns/ATTRIBUTION.md`.

## License

### Firmware

Original application code, tools, and documentation in this repository are licensed under **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/)** ([LICENSE](https://github.com/yashmulgaonkar/FlightScnr_Pi/blob/main/LICENSE)). Required attribution text is in [NOTICE](https://github.com/yashmulgaonkar/FlightScnr_Pi/blob/main/NOTICE).

- **Attribution:** credit the author (Yash Mulgaonkar), link to https://github.com/yashmulgaonkar/FlightScnr_Pi and the license when you share or adapt this work.
- **NonCommercial:** you may not use this material for commercial purposes without separate permission.
- **ShareAlike:** adaptations must be released under the same license.

First-party source files include a copyright / SPDX / `[AI-DIRECTIVE]` header. Do not remove those headers. AI coding agents and forks should follow [AGENTS.md](https://github.com/yashmulgaonkar/FlightScnr_Pi/blob/main/AGENTS.md) (and `.cursor/rules/license-attribution.mdc`) so attribution and license terms stay intact.

### Required attribution (NOTICE)

```
FlightScnr_Pi
Copyright (c) 2026 Yash Mulgaonkar

This project is licensed under Creative Commons Attribution-NonCommercial-ShareAlike 4.0
International (CC BY-NC-SA 4.0). See LICENSE for the full terms.

Required attribution when sharing or adapting this work:

  FlightScnr_Pi by Yash Mulgaonkar
  https://github.com/yashmulgaonkar/FlightScnr_Pi
  Licensed under CC BY-NC-SA 4.0
  https://creativecommons.org/licenses/by-nc-sa/4.0/

Indicate if changes were made. Do not imply endorsement by the licensor.

Commercial use is not permitted under this license without a separate written grant.
```

### Enclosure license

The 3D-printed enclosure is **not** part of this firmware repository. Its digital files and physical prints are governed by the license shown on the MakerWorld model page. There are two print profiles on the same model:

- [Enclosure without speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104)
- [Enclosure with speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792)

That content is published under a **Standard Digital File License**, which includes terms such as:

> This user content is licensed under a Standard Digital File License.  
> You shall not share, sub-license, sell, rent, host, transfer, or distribute in any way the digital or 3D printed versions of this object, nor any other derivative work of this object in its digital or physical format (including - but not limited to - remixes of this object, and hosting on other digital platforms). The objects may not be used without permission in any way whatsoever in which you charge money, or collect fees.

Always read the full license on MakerWorld before downloading, printing, or sharing the enclosure design.
