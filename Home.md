# FlightScnr Pi Wiki

A round [**4″**](https://www.waveshare.com/4inch-dsi-lcd-c.htm?&aff_id=108718) or [**7″**](https://www.waveshare.com/7inch-1080x1080-lcd.htm?&aff_id=108718) **touch display** flight (and marine) tracker for Raspberry Pi. Dark radar UI, animated sweep, map tiles, gesture navigation, LiveATC audio, and a local **web portal** for setup - no SSH required for day-to-day use.

Synced with firmware **2026.10.15.2** on `main`.

![FlightScnr Pi on a round display](assets/images/features/IMG_3336_hero.jpg)

<p align="center">
  <a href="https://buymeacoffee.com/yashmulgaonkar" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="35">
  </a>
</p>

## Quick start

1. [[Gather parts|Hardware]] (bill of materials)
2. [[Assemble the hardware|Hardware Assembly]] — [assembly video](https://youtu.be/EPVG67AKtqQ)
3. [[Install software & configure|Software Setup]] — [OS flash & setup video](https://youtu.be/Vo4P6Pkn6P8)
4. Open the [[web portal|Web Portal]] and add API keys

## Wiki pages

| Page | Contents |
| ---- | -------- |
| [[Features]] | Screens and gestures, languages, clocks and moon, arrivals board, ISS tracker, radar/HUD, Track / Follow, marine AIS, LoFi, ATC, wildfires, earthquakes |
| [[Hardware]] | Bill of materials (Waveshare 4″ panels and the 7″ 1080×1080) · [[Hardware Assembly]] (with / without USB speaker) |
| [[Software Setup]] | OS, panel overlay (LCD C and 4-DSI-TOUCH-C), 7″ HDMI timings, install script, X11 / fan, Wi‑Fi, first config |
| [[Web Portal]] | Language, radar, LoFi, Targets, favorites, ATC, Bluetooth, route/position sources, OTA, backup, diagnostics |
| [[Data Sources]] | FR24, adsb.fi, dump1090, weather (Tomorrow.io and Open-Meteo), METAR, AIS, ISS, USGS, maps including Seamap |
| [[Troubleshooting]] | Touch, pinch-zoom (X11), blank newer panel, language fallback, AIS, stuck updates |
| [[Updates]] | Update Now, Later tonight, dedicated auto-update time, hide banner, Finish install, repair |
| [[Credits and License]] | Credits, translations, firmware license (NOTICE), asset attributions, enclosure license |

## Community

Join the [FlightScnrPi community on **Discord**](https://discord.gg/wjqgUjv8Re) for questions or troubleshooting help.

## Contributing

Contributions are welcome. Open a [pull request](https://github.com/yashmulgaonkar/FlightScnr_Pi/pulls), or an [issue](https://github.com/yashmulgaonkar/FlightScnr_Pi/issues) first for larger changes.

Thank you to the people who have contributed code, translations, and fixes.

<table>
<tr>
<td><a href="https://github.com/canuk"><strong>canuk</strong></a><br>Reuben Thiessen</td>
<td><a href="https://github.com/jmwijnholds"><strong>jmwijnholds</strong></a><br>Jan-Martijn Wijnholds</td>
<td><a href="https://github.com/hallard"><strong>hallard</strong></a><br>Charles</td>
<td><a href="https://github.com/trickily459"><strong>trickily459</strong></a></td>
</tr>
<tr>
<td><a href="https://github.com/stewartallen"><strong>stewartallen</strong></a><br>Stewart Allen</td>
<td><a href="https://github.com/IronIBot"><strong>IronIBot</strong></a><br>Tobias Jödicke</td>
<td><a href="https://github.com/RussP1953"><strong>RussP1953</strong></a></td>
<td><a href="https://github.com/dsayed"><strong>dsayed</strong></a></td>
</tr>
<tr>
<td><a href="https://github.com/ajanvier"><strong>ajanvier</strong></a><br>Aurélien</td>
<td><a href="https://github.com/cscsanaki"><strong>cscsanaki</strong></a><br>Csaba Csanaki</td>
<td><a href="https://github.com/Matzebhv"><strong>Matzebhv</strong></a></td>
<td><a href="https://github.com/mattbaylisFL"><strong>mattbaylisFL</strong></a><br>Matt Baylis</td>
</tr>
</table>

Source code: [yashmulgaonkar/FlightScnr_Pi](https://github.com/yashmulgaonkar/FlightScnr_Pi) · Related desktop project: [FlightScnr](https://github.com/yashmulgaonkar/FlightScnr)
