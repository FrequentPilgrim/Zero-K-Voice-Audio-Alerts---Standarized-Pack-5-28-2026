[README.md](https://github.com/user-attachments/files/28365892/README.md)
# Zero-K Voiced Audio Alerts – Standardized Pack for general use and testing 5-28-2026

This is a cleaned and standardized set of voice alert widgets for Zero-K.

## Installation

1. Extract the contents of this zip.
2. Copy the contents of the `LuaUI/widgets` folder into `Zero-K/LuaUI/widgets`, create the `widgets` folder if it does not already exist.
3. Copy the contents of the `LuaUI/sounds` folder into `Zero-K/LuaUI/sounds`,  create the `sounds` folder if it does not already exist.


   **Example path:**
   `C:\SteamLibrary\steamapps\common\Zero-K\`

   After copying, your folder structure should look like this:

   ```
   Zero-K/
   └── LuaUI/
       ├── Widgets/
       │   ├── audio_alert_bus.lua
       │   ├── audio_alert_starting_beat.lua
       │   ├── audio_alert_energy_reserves_are_low.lua
       │   └── ... (all other audio alert .lua widgets)
       └── Sounds/
           ├── starting_beat.ogg
           ├── energy_reserves_are_low.ogg
           ├── metal_capacity_reached.ogg
           └── ... (all required .ogg files)
   ```

4. Start (or restart) Zero-K.
5. Start a singleplayer skirmish. Pause the game once it has started.
6. Enter the pause menu with ESC. and go to Settings → Misc.
7. Click on 'Show Advanced Settings'
8. Navigate to Settings → Misc. → 'Local Widget Config' . Make sure both options for 'Enable Local Widgets' and 'Load Local Widgets first' are checked.
9. Type "/Luaui reload" into the chat OR start a new skirmish (this allows the settings to refresh).
10. Go to **Settings → Audio → Audio Alerts** to enable the alerts you want (they should be on by default).

## Notes

- These widgets use a central bus for queuing so alerts do not overlap.
- All options are under **Settings → Audio → Audio Alerts**.
- The sound files (.ogg) must be placed in `LuaUI/Sounds/` (not in a subfolder).
- The widget files (.lua) must be placed in `LuaUI/Widgets/` (not in a subfolder)

## AI-Generated Content

Some audio assets in this pack were generated using machine learning / AI (ElevenLabs text-to-speech).

## Included Widgets

- Voice Alert Bus (required)
- Starting Beat
- Battle Begins Countdown
- Victory / Defeat / Draw
- Commander Taking Fire
- Commander Chassis Destroyed + Upgrade Complete
- Factory Under Attack
- Nuclear Launch Detected
- Economy Sustaining Damage
- Energy Reserves Are Low
- Metal Capacity Reached

## Credits

- Original widget development and standardization by FrequentPilgrim
- Sound design by FrequentPilgrim
- Voice generation via ElevenLabs. All audio owned by FrequentPilgrim and given freely to the Zero-K project without limit or protection.
