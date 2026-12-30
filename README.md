# Garmin Venu 2 — Watchface + Home Assistant Control App

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z3Z12C0H1I)

Two Connect IQ projects for the Garmin Venu 2, talking to Home Assistant through the phone:

- **WatchFace/**: 24-hour face with heart rate, steps, stairs, weather, compass, battery, date
  and Home Assistant status
- **App/**: control Home Assistant devices (garage door, lights) from your wrist

## Setup

Needs VS Code with the Monkey C extension, the Connect IQ SDK with the Venu 2 device, and Java 8+.

1. **Signing key:** run "Monkey C: Generate Developer Key", save it in `keys/` (gitignored) and set
   `monkeyC.developerKeyPath` to `${workspaceFolder}/keys/developer_key.der`.
2. **Settings:** in each project copy `resources/settings/settings.xml.template` to
   `settings.xml` (gitignored) and fill in `ha_url`, `ha_token` (a Home Assistant long-lived
   access token) and, for the App, `ha_garage_entity` and `ha_light_entity`. They can also be
   changed later in Garmin Connect Mobile > App Settings.
3. **Build:** "Monkey C: Build for Device" (or Run for the simulator), target `venu2`.

To install a built `.prg`, copy it to `GARMIN/APPS` on the watch over USB (it shows up as a
media device, not a drive), then disconnect so it registers.
