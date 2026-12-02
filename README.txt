GYRA FRAME WINDOW
=================

Project target
- Geometry Dash Android 2.2081
- Geode metadata: v5.11.2
- Mod ID: mirza.gyra_frame_window

Current source modules
- Input recording from PlayerObject press/release hooks
- CSV macro import/export
- Macro analysis and timestamp-based frame interval analysis
- Frame Perfect candidate HUD with configurable visibility, position and scale
- Pause Menu entry button for opening the GYRA menu
- Macro playback scheduler (does NOT inject input into the game yet)
- Counts and Click Editor data modules (their full interactive UI is not yet connected)

Important limitations
- Frame Perfect values are timestamp-based candidates, not verified in-game Frame Perfects.
- Playback currently schedules macro events only; live input injection is not implemented.
- Settings panel currently displays values; interactive setting controls are not implemented.
- Click Editor is a data module; an editing UI is not implemented.
- The source has not been built against the user's exact Geode SDK/toolchain in this environment.

Build for Android 64-bit (on a configured Geode build machine)
1. Install Android NDK and configure ANDROID_NDK_ROOT.
2. Install Geode Android binaries: geode sdk install-binaries -p android64
3. Build: geode build -p android64
