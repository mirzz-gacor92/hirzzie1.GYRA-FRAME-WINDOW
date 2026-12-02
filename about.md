# GYRA Frame Window

**A Geometry Dash input recording and timestamp-based frame analysis mod.**

## Project information

- **Project:** GYRA Frame Window
- **Developer:** hirzze
- **Version:** 1.0.0
- **Target game:** Geometry Dash Android 2.2081
- **Geode metadata:** v5.11.2
- **Mod ID:** `mirza.gyra_frame_window`

## Included source modules

- Player 1 / Player 2 input recording
- CSV macro import and recorder CSV export API
- Input and timestamp analysis
- Frame interval categories and Frame Perfect candidate counter
- HUD label with visibility, position, and scale settings
- GYRA popup opened from the in-level Pause Menu
- Macro playback scheduler
- Click Editor and Counts data modules

## Limitations

- Frame Perfect values are timestamp-based candidates, not confirmed in-game Frame Perfects.
- Macro playback currently schedules events only; it does not inject inputs into Geometry Dash.
- Click Editor and Counts have data modules, but their full interactive screens are not connected.
- The Settings button currently toggles HUD visibility. Position, scale, and target FPS are configured in `src/ui/Settings.hpp`; full in-game controls are not yet implemented.
- The source has not been built against the exact Geode SDK and Android toolchain in this environment.

## Build

On a configured Geode build machine, install Android NDK and set `ANDROID_NDK_ROOT`, then run:

```bash
geode sdk install-binaries -p android64
geode build -p android64
```

## Development status

This is an in-development source project. Compatibility with other Geometry Dash versions is not guaranteed.
