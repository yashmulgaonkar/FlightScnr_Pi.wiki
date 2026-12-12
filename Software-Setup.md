# Software Setup

Software and firmware setup after you have the [[parts|Hardware]]. For physical build steps, see [[Hardware Assembly]].

## Video walkthrough

[![FlightScnrPi - Flashing Raspberry Pi OS & Setup Guide](https://i.ytimg.com/vi/Vo4P6Pkn6P8/hqdefault.jpg)](https://youtu.be/Vo4P6Pkn6P8)

**[Watch on YouTube — Flashing Raspberry Pi OS & Setup Guide](https://youtu.be/Vo4P6Pkn6P8)**

## 1. Flash Raspberry Pi OS

1. Download **Raspberry Pi OS (64-bit)** with desktop from [raspberrypi.com/software](https://www.raspberrypi.com/software/).
2. Flash to the microSD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
3. In Imager **OS customisation** (recommended for first install): set hostname, enable SSH, set locale/time zone, and optionally configure Wi‑Fi so the Pi can download packages during install. You can also use Ethernet for the install step.
4. Insert the card and boot. Confirm you can reach the Pi (SSH or desktop) before mounting the display.

<details>
<summary><strong>Step-by-step: flashing with Raspberry Pi Imager (screenshots)</strong></summary>

![Raspberry Pi Imager step 1](assets/rpi_flashing/rpi_sd_1.png)

![Raspberry Pi Imager step 2](assets/rpi_flashing/rpi_sd_2.png)

![Raspberry Pi Imager step 3](assets/rpi_flashing/rpi_sd_3.png)

![Raspberry Pi Imager step 4](assets/rpi_flashing/rpi_sd_4.png)

![Raspberry Pi Imager step 5](assets/rpi_flashing/rpi_sd_5.png)

![Raspberry Pi Imager step 6](assets/rpi_flashing/rpi_sd_6.png)

![Raspberry Pi Imager step 7](assets/rpi_flashing/rpi_sd_7.png)

![Raspberry Pi Imager step 8](assets/rpi_flashing/rpi_sd_8.png)

![Raspberry Pi Imager step 9](assets/rpi_flashing/rpi_sd_9.png)

![Raspberry Pi Imager step 10](assets/rpi_flashing/rpi_sd_10.png)

![Raspberry Pi Imager step 11](assets/rpi_flashing/rpi_sd_11.png)

</details>

## 2. Mount the display

1. **Power off** the Pi and disconnect USB-C power.
2. Secure the display to the Pi with the **included standoffs and screws**.
3. Connect the **DSI ribbon cable** between the round display board and the Pi’s **DSI port** (on Pi 4, the DSI connector above the micro SD card).
4. If your board has an **I2C address DIP switch**, leave it in the factory position.

Full enclosure steps are on [[Hardware Assembly]]. The newer **4-DSI-TOUCH-C** panel uses the same housing but a different overlay and a mandatory power cable — see the next section.

**7″ 1080×1080 panel:** this one connects over **HDMI**, not DSI. Plug it into the Pi's HDMI port (HDMI0 on Pi 4 / Pi 5), then follow [7″ 1080×1080 HDMI panel](#7-inch-1080x1080-HDMI-panel) below instead of the DSI overlay steps.

## 3. Enable the panel in firmware

On the Pi, edit the boot `config.txt` (not in the FlightScnr repo):

| Raspberry Pi OS | Path |
| --------------- | ---- |
| Older releases | `/boot/config.txt` |
| Bookworm+ | typically `/boot/firmware/config.txt` |

Add `dtoverlay=vc4-kms-v3d`, then **one** panel overlay:

| Panel | Product page | Overlay (DSI1 / typical Pi 4) |
| ----- | ------------ | ----------------------------- |
| **4inch DSI LCD (C)** (original) | [waveshare.com/4inch-dsi-lcd-c.htm](https://www.waveshare.com/4inch-dsi-lcd-c.htm?&aff_id=108718) | `dtoverlay=vc4-kms-dsi-waveshare-panel,4_0_inchC` |
| **4-DSI-TOUCH-C** (newer look; same housing) | [waveshare.com/4-dsi-touch-c.htm](https://www.waveshare.com/4-dsi-touch-c.htm?&aff_id=108718) | `dtoverlay=vc4-kms-dsi-waveshare-panel-v2,4_0_inch_c` |

Example for the original panel:

```ini
dtoverlay=vc4-kms-v3d
#DSI1 Use
dtoverlay=vc4-kms-dsi-waveshare-panel,4_0_inchC
#DSI0 Use
#dtoverlay=vc4-kms-dsi-waveshare-panel,4_0_inchC,dsi0
```

On **Pi 4**, use the **DSI1** line. On **Pi 5 / Compute Module**, if the screen stays blank, use the DSI0 form of the **same** overlay (for the v2 panel, the DSI0 variant of `vc4-kms-dsi-waveshare-panel-v2`). On **4-DSI-TOUCH-C**, connect the display **power cable** — the panel will not run from the DSI ribbon alone. Thanks to [@Matzebhv](https://github.com/Matzebhv) for the newer-panel overlay in [#207](https://github.com/yashmulgaonkar/FlightScnr_Pi/issues/207).

### 7-inch 1080x1080 HDMI panel

The [Waveshare 7inch 1080×1080 LCD](https://www.waveshare.com/7inch-1080x1080-lcd.htm?&aff_id=108718) is HDMI, so it needs **no panel overlay** (keep `dtoverlay=vc4-kms-v3d`). Instead, add its HDMI timings to `config.txt` (this block is from a working Pi 5):

```ini
hdmi_force_hotplug=1
hdmi_group=2
hdmi_mode=87
hdmi_pixel_freq_limit=200000000
hdmi_timings=1080 0 80 20 80 1080 0 10 10 14 0 0 0 60 0 84210000 0
```

After installing FlightScnr (step 4), tell it the panel resolution. Add these lines to `/etc/flightscnr.env` (or `.env` for local dev), then restart with `sudo systemctl restart flightscnr`:

```ini
DISPLAY_WIDTH=1080
DISPLAY_HEIGHT=1080
```

**Panel profile.** FlightScnr picks a profile from the connected display: a DSI panel → `4in`, an HDMI output offering 1080×1080 → `7in`. Each profile keeps its own radar HUD layout in `round_touch_settings.json` (the 7″ starts from the 4″ layout scaled ×1.5), so moving an SD card between panels keeps both arrangements. To skip detection, set `DISPLAY_PROFILE=4in` or `DISPLAY_PROFILE=7in` in `/etc/flightscnr.env` (default `auto`).

Reboot and confirm the desktop fills the round panel and touch works:

```bash
sudo reboot
```

## 4. Install FlightScnr Pi

```bash
git clone https://github.com/yashmulgaonkar/FlightScnr_Pi.git ~/FlightScnr_Pi
cd ~/FlightScnr_Pi
sudo bash install-pi.sh
```

This installs system packages, creates `flightscnr-venv/`, downloads UI assets (fonts, weather icons, aircraft icons), extracts airline logos from `logo.zip`, creates `config.h` from `config.h.example`, creates `/var/lib/flightscnr/`, writes `/etc/flightscnr.env`, and registers the `flightscnr` systemd service.

**What the installer also does (current builds):**

- Forces the desktop to **X11** (LightDM Pi X11 session) so pinch-to-zoom can receive multi-touch; **reboots automatically** when that switch is pending
- Hides Openbox title / menu chrome for an edge-to-edge round kiosk UI
- Forces the Waveshare 4″ DSI panel to **720×720** (DSI outputs only; the 7″ HDMI panel uses the `config.txt` timings above)
- Enables the enclosure cooling fan via the kernel `gpio-fan` overlay (**GPIO 14**, on at **60°C**)
- Disables Wi‑Fi IEEE 802.11 **power save** on NetworkManager profiles (wall-powered kiosk / hotspot reliability)
- Enables **Bluetooth** (`rfkill` unblock + `bluetooth.service`) for speaker pairing
- Leaves **local dump1090** disabled by default (`DUMP1090_ENABLED=False`) until you turn it on in the portal
- Works for non-`pi` usernames on install / OTA

For optional **ATC audio** / Bluetooth speakers it also pulls in packages such as `mpv`, `bluez`, `libspa-0.2-bluetooth`, and `pulseaudio-utils` when available. The service is configured to use the desktop user’s `pipewire-pulse` session even though FlightScnr runs as root.

The installer also suppresses Raspberry Pi OS Bluetooth popups that can steal fullscreen focus. On Wayland it explicitly removes the `wf-panel-pi` Bluetooth widget and disables panel notifications; on older desktops it removes the lxpanel Bluetooth plugin. An unwritable legacy panel config now produces a warning instead of aborting installation. You can install the audio packages manually with:

```bash
sudo apt install mpv bluez libspa-0.2-bluetooth pulseaudio-utils
```

**Upgrading from older builds:** one portal **Update Now** is usually enough. If an OTA pulled a newer installer but did not finish, use **Finish install** (or let auto-resync run after reboot). If stuck on `2026.8.5.x`, see [[Updates]] and [[Troubleshooting]].

## 5. First-time Wi‑Fi setup (QR + captive portal)

FlightScnr can bring up its own setup hotspot when the Pi has **no Ethernet** and **no usable client Wi‑Fi** (no saved profiles, or a saved SSID that never connects - e.g. you moved the Pi to a new network). The round display shows a **FlightScnr Pi** QR screen.

1. On the display, scan the QR code with your phone (or join the `FlightScnr-Setup-XXXX` network and enter the on-screen password).
2. Your phone should open the captive portal automatically; if not, go to `http://10.42.0.1/wifi` (NetworkManager’s default hotspot gateway).
3. Pick your home Wi‑Fi, enter the password, and tap **Connect**.
4. The setup hotspot turns off and the display leaves the QR screen for the normal radar UI.

**Notes**

- Installing FlightScnr the first time still needs network access (apt / pip / git) - use Imager Wi‑Fi or Ethernet for `install-pi.sh`, then use the QR flow later if you change networks.
- To force the QR screen for testing: add `FLIGHTSCNR_FORCE_WIFI_SETUP=1` to `/etc/flightscnr.env` and restart (`sudo systemctl restart flightscnr`). Remove that line when finished.
- To skip setup entirely: `FLIGHTSCNR_SKIP_WIFI_SETUP=1`.

## 6. Verify

| Check | How |
| ----- | --- |
| Radar fills the circle | Display should show the radar UI on boot |
| Touch | Tap an aircraft → flight detail; swipe down → clock |
| Pinch zoom | Two-finger pinch on radar changes range |
| Web portal | Open `http://raspberrypi.local` from another device on the LAN |
| Wi‑Fi setup (optional) | With no client Wi‑Fi, display shows QR; phone joins and configures home network |
| Logs | `sudo journalctl -u flightscnr -f` (display); `sudo journalctl -u flightscnr-portal -f` (web portal, 2026.12.11.5+) |

If touch or pinch-zoom misbehaves, see [[Troubleshooting]].

## 7. Configure

**Easiest:** open the [[web portal|Web Portal]] → **API Keys** → enter `FR24_API_KEY` and `TOMORROW_API_KEY` → **Save & restart**.

**Or edit** `config.h` in the project folder:

```bash
nano ~/FlightScnr_Pi/config.h
sudo systemctl restart flightscnr
sudo systemctl try-restart flightscnr-portal   # 2026.12.11.5+: the portal is its own service
```

Without `FR24_API_KEY`, the app still runs using **adsb.fi only** (radar positions and basic tags - no routes or rich detail screens). Set `ADSB_ENABLED=True` and your home location. See `config.h.example` and `.env.example` for all options.

Optional next steps in the [[web portal|Web Portal]]:

- **Favorite Locations** - save common radar centers (HUD **Home** icon on the radar, or Settings → Options)
- **ATC Audio** / **Bluetooth Speaker** - LiveATC to USB or BT
- **Language and Region** - display language and date order
- **Display, screens & volume** - clock face, radar clock HUD, chime, board flip sound, and optional earthquake voice
- **LoFi Beats** - background music under LiveATC (download the starter playlist first)
- **Radar** - map style (including Dark Flat and Seamap), Smart AutoFloor, wildfires, earthquakes, tag leaders
- **Route Sources** / **Position Sources** - enrichment and Follow / Live fallbacks
- **System → Download settings** - backup preferences (includes API keys). **Download diagnostics** if you need a support bundle

English is used until you pick another language. **System** is opt-in and is never the automatic default. See [[Features#Language-and-region]].

API and feed details: [[Data Sources]].
