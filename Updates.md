# Updates

## From the web portal (recommended)

If the Pi was installed from a **git clone**, open **Updates** in the [[Web Portal|web portal]] → **Check Updates** → **Update Now**.

That runs `git pull`, refreshes Python dependencies, re-syncs assets, and restarts the service. Settings and API keys are preserved.

On phones, confirm with the in-page **Install & Restart** row (native browser `confirm()` dialogs are unreliable on mobile).

## Notes

- A normal git checkout under `~/FlightScnr_Pi` (or wherever you cloned) is required for portal updates to work.
- Portal preferences live under `/var/lib/flightscnr/` and are not wiped by updates.
- Facing direction, ATC prefs, favorites, HUD dark mode, and other on-device settings in `round_touch_settings.json` also survive updates.
- Before a major change you can **System → Download settings** for a backup (includes API keys — keep private).

## Recent firmware (for wiki sync)

| Version | Highlights |
| ------- | ---------- |
| **2026.8.3.4** | ATC stops cleanly when disabled or when airport/channel changes |
| **2026.8.3.3** | Track screen great-circle route map + aircraft photo; radar map style shared with Track; airline-preferring photo lookup; radar traffic freeze fix; radar clock **HUD dark mode** |

## Stuck “Update in progress…”

See [[Troubleshooting]].
