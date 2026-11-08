# Hardware

![Hardware assembly](https://raw.githubusercontent.com/yashmulgaonkar/FlightScnr_Pi/main/docs/images/assembly.jpg)

**Pages in this section**

- **Hardware** (this page) - bill of materials and links
- [[Assembly|Hardware Assembly]] - physical build with or without USB speaker

For OS install, display overlay, and software setup, see [[Software Setup]].

## Bill of materials

| Qty | Item | Notes | Link |
| --- | ---- | ----- | ---- |
| 1 | **Raspberry Pi 4 Model B** (2 GB or 4 GB RAM) | Tested on Pi 4; Pi 3B+/Pi 5 also work with the Waveshare panel. Needs desktop OS for pygame/X11. | [raspberrypi.com](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) |
| 1 | **Waveshare 4″ round DSI panel** | 720×720, capacitive touch. Either the original [4inch DSI LCD (C)](https://www.waveshare.com/4inch-dsi-lcd-c.htm?&aff_id=108718) or the newer [4-DSI-TOUCH-C](https://www.waveshare.com/4-dsi-touch-c.htm?&aff_id=108718) (different bezel, same housing). Not the 480×800 or HDMI round variants. The newer panel needs a different boot overlay and its **power cable is mandatory**. See [[Software Setup#3-Enable-the-panel-in-firmware]]. **Or** use the 7″ panel below instead. | [LCD (C)](https://www.waveshare.com/4inch-dsi-lcd-c.htm?&aff_id=108718) · [4-DSI-TOUCH-C](https://www.waveshare.com/4-dsi-touch-c.htm?&aff_id=108718) |
| 0–1 | **Waveshare 7″ round 1080×1080 LCD** (alternative to the 4″ panel) | 1080×1080 round touch display over **HDMI** (no DSI overlay). Needs HDMI timings in `config.txt` and `DISPLAY_WIDTH` / `DISPLAY_HEIGHT` set to 1080. The 4″ enclosure does not fit this panel. See [[Software Setup#7-inch-1080x1080-HDMI-panel]]. | [Waveshare](https://www.waveshare.com/7inch-1080x1080-lcd.htm?&aff_id=108718) |
| 1 | **microSD card** (32 GB+, A2 recommended) | Flash **Raspberry Pi OS (64-bit) with desktop**. | |
| 1 | **USB-C power supply** (5 V, **3 A** minimum) | Official Pi 4 PSU or equivalent. Plugs into the cable on the display USB-C pigtail to power the **entire device**. | |
| 1 | **Enclosure / Stand** (no speaker) | 3D-printed desktop enclosure **without** USB-speaker bay. | [MakerWorld](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104) |
| 0–1 | **Enclosure / Stand** (with speaker) | Alternate print profile **with** USB-speaker bay - use instead of the no-speaker enclosure for Option B. | [MakerWorld](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792) |
| 4 | M4×8mm button head screws | Attach screen to the enclosure | |
| 2 | M2.5×10mm button head screws | Attach the fan heat sink to the Raspberry Pi | |
| 0–1 | **Heatsink + fan** (optional) | Recommended for 24/7 operation on Pi 4. Bore out the screw holes on the heat sink with a 3 mm drill bit to convert them into clearance holes for the M2.5 screws. After install, `install-pi.sh` enables `gpio-fan` on **GPIO 14** (on at **60°C**). | [Waveshare](https://www.waveshare.com/pi4-fan-pwm.htm?&aff_id=108718) |
| 1 | 90° USB-C connector | Onto the **USB-C port on the display backpanel PCBA** - device power input. | [Amazon](https://www.amazon.com/dp/B07JK2PM7B) or [Amazon](https://www.amazon.com/CableCreation-Degree-Adapter-Compatible-Notebook/dp/B0DCFTSKM4) |
| 1 | USB A-C or USB C-C cable | From the 90° USB-C adapter to the **5 V / 3 A** power supply (powers the entire device). | |
| 0–1 | **USB speaker** (optional) | For built-in ATC / hourly chime with the speaker enclosure. Tested: [HONKYOB USB Mini Speaker](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1). See [Hardware Assembly - Option B](Hardware-Assembly#Option-B---With-USB-speaker). Bluetooth is an alternative without a wired speaker. | [Amazon](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1) |
| 0–1 | **180° USB-A adapter** (Option B only) | Male-to-female Type-A, 180° up-angled - connects the **USB speaker** to a Pi USB-A port. Not used for device power. | [Amazon B0C2CBZ28B](https://www.amazon.com/dp/B0C2CBZ28B) |

## Build options

See [[Hardware Assembly]] for two paths:

- **Without USB speaker** - print the [no-speaker enclosure](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104); optional Bluetooth audio later
- **With USB speaker** - print the [speaker enclosure](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792) and install a USB speaker (e.g. [HONKYOB](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1)) before closing the case

## Enclosure license note

The 3D-printed enclosure is **not** part of the firmware repository. See [[Credits and License]] and the license on the MakerWorld model page (both print profiles) before downloading, printing, or sharing.
