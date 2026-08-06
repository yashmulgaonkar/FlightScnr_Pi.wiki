# Hardware

![Hardware assembly](https://raw.githubusercontent.com/yashmulgaonkar/FlightScnr_Pi/main/docs/images/assembly.jpg)

For physical build steps, see [[Hardware Assembly]]. For OS install, display overlay, and software setup, see [[Software Setup]].

## Bill of materials

| Qty | Item | Notes | Link |
| --- | ---- | ----- | ---- |
| 1 | **Raspberry Pi 4 Model B** (2 GB or 4 GB RAM) | Tested on Pi 4; Pi 3B+/Pi 5 also work with the Waveshare panel. Needs desktop OS for pygame/X11. | [raspberrypi.com](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) |
| 1 | **Waveshare 4″ DSI LCD (C)** | 720×720 round IPS, **10-point capacitive** touch, DSI + I2C. Part of Waveshare “4inch DSI LCD (C)” line - not the 480×800 or HDMI round variants. | [Waveshare](https://www.waveshare.com/4inch-dsi-lcd-c.htm?&aff_id=108718) |
| 1 | **microSD card** (32 GB+, A2 recommended) | Flash **Raspberry Pi OS (64-bit) with desktop**. | |
| 1 | **USB-C power supply** (5 V, **3 A** minimum) | Official Pi 4 PSU or equivalent. Budget headroom for the DSI panel. | |
| 1 | **Enclosure / Stand** (no speaker) | 3D-printed desktop enclosure **without** USB-speaker bay. | [MakerWorld](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104) |
| 0–1 | **Enclosure / Stand** (with speaker) | Alternate print profile **with** USB-speaker bay — use instead of the no-speaker enclosure for Option B. | [MakerWorld](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792) |
| 4 | M4×8mm button head screws | Attach screen to the enclosure | |
| 2 | M2.5×10mm button head screws | Attach the fan heat sink to the Raspberry Pi | |
| 0–1 | **Heatsink + fan** (optional) | Recommended for 24/7 operation on Pi 4. Bore out the screw holes on the heat sink with a 3 mm drill bit to convert them into clearance holes for the M2.5 screws. | [Waveshare](https://www.waveshare.com/pi4-fan-pwm.htm?&aff_id=108718) |
| 1 | 90° USB-C connector | Connect to the USB-C connector on the LCD backpanel. | [Amazon](https://www.amazon.com/dp/B07JK2PM7B) |
| 1 | USB A–C or USB C–C cable | Any generic cable will work. | |
| 0–1 | **USB speaker** (optional) | For built-in ATC / hourly chime with the speaker enclosure. Tested: [HONKYOB USB Mini Speaker](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1). See [[Hardware Assembly#Option-B-with-USB-speaker\|Hardware Assembly — Option B]]. Bluetooth is an alternative without a wired speaker. | [Amazon](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1) |

## Build options

See [[Hardware Assembly]] for two paths:

- **Without USB speaker** — print the [no-speaker enclosure](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104); optional Bluetooth audio later
- **With USB speaker** — print the [speaker enclosure](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792) and install a USB speaker (e.g. [HONKYOB](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1)) before closing the case

## Enclosure license note

The 3D-printed enclosure is **not** part of the firmware repository. See [[Credits and License]] and the license on the MakerWorld model page (both print profiles) before downloading, printing, or sharing.

<p align="center">
  <a href="https://buymeacoffee.com/yashmulgaonkar" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 35px;">
  </a>
</p>
