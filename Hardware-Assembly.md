# Hardware Assembly

Physical build for the [[Hardware|bill of materials]] enclosure. Software setup is on [[Software Setup]].

![Assembled FlightScnr Pi](assets/images/features/IMG_3336_hero.jpg)

Choose a build path before you print and close the case:

| Option | Best for | Audio | Print profile |
| ------ | -------- | ----- | ------------- |
| [[#Option-A-without-USB-speaker\|A — Without USB speaker]] | Compact build; quieter desk | No onboard speaker. Use [[Web Portal\|Bluetooth Speaker]] later for ATC / chime, or skip audio. | [MakerWorld — no speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104) |
| [[#Option-B-with-USB-speaker\|B — With USB speaker]] | Built-in ATC and hourly chime | Plug a compact **USB audio** speaker into the Pi before closing the enclosure. | [MakerWorld — with speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792) |

Both options share the same Pi + Waveshare display stack. Print the matching enclosure profile before you close the case.

---

## Shared: prepare the Pi and display

Do this for **either** option. Work with power disconnected.

### 1. Flash the OS first

Flash **Raspberry Pi OS (64-bit) with desktop**, then confirm you can reach the Pi (SSH or desktop) **before** you bury the board in the enclosure. Full steps: [[Software Setup]].

### 2. Optional heatsink + fan

Recommended for 24/7 Pi 4 use.

1. Bore out the heatsink screw holes with a **3 mm** drill bit so they clear **M2.5** screws.

   ![Drill heatsink clearance holes](assets/images/assembly/IMG_3154_drill_heatsink.jpg)

2. Mount the [Waveshare Pi 4 fan heatsink](https://www.waveshare.com/pi4-fan-pwm.htm?&aff_id=108718) with the **2× M2.5×10mm** button-head screws.

   ![Heatsink screw mount](assets/images/assembly/IMG_3236_heatsink_screw.jpg)

3. Connect the fan power lead per the heatsink instructions (GPIO / fan header as supplied).

   ![Fan connections](assets/images/assembly/IMG_3230_fan_connections.jpg)

### 3. Mount the Waveshare display to the Pi

1. **Power off** and unplug USB-C power.
2. Secure the display to the Pi with the **standoffs and screws included with the Waveshare kit**.

   ![Pi / display screw stack](assets/images/assembly/IMG_2952_rpi_screw.jpg)

3. Connect the **DSI ribbon** between the round display board and the Pi’s **DSI port** (on Pi 4: connector above the microSD slot).

   ![DSI ribbon](assets/images/assembly/IMG_2969_DSI_cable.jpg) · ![DSI ribbon seated](assets/images/assembly/IMG_3237_DSI_cable2.jpg)

4. Leave any **I2C address DIP switch** in the factory position.

   Spring contacts / pogo pins on the board face (for reference):

   ![Display pogo contacts](assets/images/assembly/pogos.jpg)

### 4. LCD power pigtail

1. Fit the **90° USB-C adapter** onto the USB-C connector on the LCD backpanel.

   ![90° USB-C adapter on LCD](assets/images/assembly/IMG_2958_usbc_adapter.jpg)

2. Attach a **USB A–C or C–C** cable from that adapter to a free **USB-A** port on the Pi (or to a powered hub if your layout needs it). This powers the panel from the Pi.

   ![USB-C cable to LCD](assets/images/assembly/IMG_2969_USBC_cable.jpg) · ![USB-A end on Pi](assets/images/assembly/IMG_3239_USBA_adapter.jpg)

Do **not** power the Pi yet if you still need to install the USB speaker (Option B).

### 5. Print the enclosure

Choose the MakerWorld print profile that matches your build (same model page, different profiles). Read the model page for the current file set and print settings. Enclosure files are under a separate license — see [[Credits and License]].

| Build | Print profile |
| ----- | ------------- |
| Option A — without USB speaker | [MakerWorld — no speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104) |
| Option B — with USB speaker | [MakerWorld — with speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792) |

---

## Option A — Without USB speaker

Use when you do not want a wired speaker in the case. ATC / hourly chime can still use a **Bluetooth** speaker later via the portal, or you can leave audio disabled.

Print the **[enclosure without speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3399104)** profile.

### Extra parts

None beyond the base [[Hardware|BOM]] (no-speaker enclosure).

### Assembly

1. Complete [[#Shared-prepare-the-Pi-and-display|shared steps]] 1–5.
2. Seat the Pi + display stack into the printed enclosure so the round panel sits flush in the bezel.

   ![Seat stack / screw shell](assets/images/assembly/IMG_2970_screwshell.jpg)

3. Route the **Pi USB-C power** cable (and Ethernet if used) out the rear opening. Leave USB ports free if you might add a speaker or dongle later.
4. Fasten the display / front to the enclosure with the **4× M4×8mm** button-head screws.
5. Close any rear / bottom cover the print provides. Do not pinch the DSI ribbon or fan wires.
6. Power the Pi with a **5 V / 3 A** USB-C supply and continue with [[Software Setup]] (panel overlay, `install-pi.sh`, Wi‑Fi, API keys).

### Audio later (optional)

After software install: portal → **Bluetooth Speaker** to pair a BT speaker for LiveATC and the hourly chime. See [[Features#ATC-audio|ATC audio]] and [[Troubleshooting#ATC--chime-has-no-sound|Troubleshooting]].

---

## Option B — With USB speaker

Use when you want ATC and the hourly chime through a **USB** speaker that the app can detect as an ALSA playback device (preferred default for the speaker gate).

Print the **[enclosure with speaker](https://makerworld.com/en/models/3024952-flightscnrpi-large-ads-b-traffic-sweeping-radar#profileId-3532792)** profile (speaker bay / baffle in the print files).

### Extra parts

| Qty | Item | Notes | Link |
| --- | ---- | ----- | ---- |
| 1 | Compact **USB speaker** | Must enumerate as a USB sound device on the Pi. Fits the speaker enclosure cavity. | [HONKYOB USB Mini Speaker](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1) |
| — | Short USB-A cable or the speaker’s captive plug | Must reach a free **USB-A** port on the Pi without stressing the DSI cable. | |

### Assembly

1. Complete [[#Shared-prepare-the-Pi-and-display|shared steps]] 1–5.
2. **Before** closing the case, plug the USB speaker into a free **USB-A** port on the Pi (not the port used only for the LCD pigtail if that would block the speaker).

   ![USB speaker insert](assets/images/assembly/IMG_3228_speaker_insert.jpg)

3. Seat the Pi + display stack in the enclosure. Route speaker cable so it cannot pull on the DSI ribbon.

   ![Speaker cable routing](assets/images/assembly/IMG_3251_speaker_cable_routing.jpg)

4. If the print has a speaker grille or pocket, align the speaker to it; otherwise position it where it will not rattle against the Pi or heatsink.

   ![Speaker outside / grille](assets/images/assembly/IMG_3241_speaker_outside.jpg) · ![Speaker installed](assets/images/assembly/IMG_3295_speaker_outside.jpg)

5. Route **Pi USB-C power** (and Ethernet if used) out the rear. Keep the speaker cable from being crushed by the cover.
6. Fasten with the **4× M4×8mm** button-head screws and close the cover.
7. Power with a **5 V / 3 A** USB-C supply (budget headroom for panel + USB speaker).
8. Continue with [[Software Setup]]. After boot, confirm the speaker appears to the OS (`aplay -l` or portal audio status). Enable **ATC Audio** / chime on the [[Web Portal|web portal]].

### Notes

- Firmware prefers a USB (or selected Bluetooth) sink for ATC / chime. See `.env.example` (`FLIGHTSCNR_REQUIRE_SPEAKER`, `FLIGHTSCNR_AUDIO_ALLOW_BUILTIN`).
- You can still switch to Bluetooth later from the portal; use **Use USB** to return to the wired speaker.
- If sound is missing after reconnect, see [[Troubleshooting#ATC--chime-has-no-sound|Troubleshooting]].

---

## After assembly

1. Enable the Waveshare overlay and reboot — [[Software Setup#3-Enable-the-panel-in-firmware]].
2. Run `sudo bash install-pi.sh`.
3. Open the portal, set location and API keys, and (Option B) verify ATC / chime playback.

## Related

- [[Hardware]] — full BOM and links
- [[Software Setup]] — OS, overlay, software
- [[Web Portal]] — ATC, Bluetooth, favorites
- [[Credits and License]] — enclosure license

<p align="center">
  <a href="https://buymeacoffee.com/yashmulgaonkar" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 35px;">
  </a>
</p>
