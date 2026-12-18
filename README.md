# Cockpit Companion: downloads

A second screen for Star Citizen. It shows your ship's MFDs, an on-foot HUD and a mobiGlas-style panel
on a phone, tablet or second monitor, using the game's official telemetry service.

**[Download the latest installer](https://github.com/clem176/sc-cockpit-companion-releases/releases/latest)**
(the `Cockpit-Companion-Setup-x.y.z.exe` file).

The app updates itself from this page, so you only need to install it once.

## Quick start

1. Run the installer. If Windows SmartScreen warns, choose **More info > Run anyway** (it isn't code-signed yet).
2. Add these lines to `user.cfg` in your `StarCitizen\LIVE` folder and restart the game:
   ```
   server.game.telemetry.enabled = 1
   server.game.telemetry.trigger.actions.enabled = 1
   server.game.telemetry.debug.displayinfo = 1
   ```
3. Copy the telemetry passphrase in game from **Options > Comms, FOIP, VR & Head Tracking** and paste it
   into **Settings** in Cockpit Companion.
4. Scan the QR code with your phone, or open the cockpit window on a second monitor.

The app runs in the system tray. Everything stays on your PC and home network.

Free and non-commercial. Not affiliated with Cloud Imperium Games.
