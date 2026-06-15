## On parity fork

### Player-facing

- Docking bay controls ([docking-bay](https://github.com/oznogon/EmptyEpsilon/tree/docking-bay))
  - Docking bay as ship system, bay reassignment scales to power, heat transfers to the bay
- Split weapons stations into beams and missiles ([split-weapons-screen](https://github.com/oznogon/EmptyEpsilon/tree/split-weapons-screen))
- Utility beam
  - Tractor beam ([utility-beam](https://github.com/oznogon/EmptyEpsilon/tree/utility-beam))
- Sensors as a ship system ([extra-crew-screens](https://github.com/oznogon/EmptyEpsilon/tree/extra-crew-screens))
- Drones/remote-controlled ships (extra-crew-screens)
  - Control distance scales to sensor ship system 
- Multiple waypoint sets ([multiple-waypoint-routes](https://github.com/oznogon/EmptyEpsilon/tree/multiple-waypoint-routes))
- Waypoint routes ([multiple-waypoint-routes](https://github.com/oznogon/EmptyEpsilon/tree/multiple-waypoint-routes))
- Minimizable player comms ([refactor-comms-overlay](https://github.com/oznogon/EmptyEpsilon/tree/refactor-comms-overlay))
- Per-entity scriptable hacking difficulty ([scriptable-hacking-difficulty](https://github.com/oznogon/EmptyEpsilon/tree/scriptable-hacking-difficulty))
- GM timescale ([gm-timescale](https://github.com/oznogon/EmptyEpsilon/tree/gm-timescale))
- Target analysis view, Science link to tactical analysis (extra-crew-screens)
- Faction DB button on science scan results ([faction-db-button](https://github.com/oznogon/EmptyEpsilon/tree/faction-db-button))
- Docking request as a GuiListbox instead of a button when multiple dockable targets are within range ([docking-request-menu](https://github.com/oznogon/EmptyEpsilon/tree/docking-request-menu))
- Mission briefing screen (extra-crew-screens)
- Health bars on GM screen ([gm-screen-short-range](https://github.com/oznogon/EmptyEpsilon/tree/gm-screen-short-range))
- Target's radar signature bands visualized on Science (extra-crew-screens)

## On Oz fork

### Adjacent improvements

- Improved power management layout ([power-management-layout](https://github.com/oznogon/EmptyEpsilon/tree/power-management-layout))
- Functional blinkenlights ([system-status-blinkenlights](https://github.com/oznogon/EmptyEpsilon/tree/system-status-blinkenlights))
- Minesweeper flagging ([minesweeper-flagging](https://github.com/oznogon/EmptyEpsilon/tree/minesweeper-flagging))
- Add search fields to long listboxes in DB, GM screen (search-fields)
- Improve line drawing, add thickness options (new-sp-line-drawing)
- Banking animation on 3D views when turning (171-banking-on-rotation)
- ECS GM tweaks (gm-tweaks-parity-guiscrollcontainer)

## TODO

### Player-facing

- Utility beam ([utility-beam](https://github.com/oznogon/EmptyEpsilon/tree/utility-beam))
  - Separate non-lethal and lethal beams
- Sensors as a ship system ([extra-crew-screens](https://github.com/oznogon/EmptyEpsilon/tree/extra-crew-screens))
  - Sensor range, scanner minigame success window scaling to system effectiveness
- Multitouch pinch/zoom
- Improve nebula rendering
- Custom sector letter/number function (128-square-sector letter/number) ([sector-naming](https://github.com/oznogon/EmptyEpsilon/tree/sector-naming) is incomplete/adjacent)
- Tutorial exit button and timeout

### Adjacent improvements

- Fix science targeting ([fix-targeting](https://github.com/oznogon/EmptyEpsilon/tree/fix-targeting))

### Backend

- Autoconnect cancel
- Collision damage
- Server name as Preferences File option
- Zone points defined in any order
- OSC support

### To test

- GM screen callback state unexpectedly persisting on reset
- Zones being radar-selectable entities

