# Changelog

## 2.0.1 — Audio and Impact Update

- Replaced all 44 wrestler entrance themes and refreshed the crowd ambience and reaction sounds. (Original game theme song wasn't changed)
- Standardized the theme library to 44.1 kHz.
- Added a distinct ring-mat impact sound for wrestler landings in the ring while preserving fall and thud sounds for landings outside it.
- Removed slap sounds from grapping moves (Original game reproduced slaps during slam/grappling moves)
- Wooden table and Metal ladder now have their own break sound effect
- Added randomized break sounds for wooden tables and a distinct break sound for metal ladders.
- Music normalized to -12LUFS (Audio won't clip)
- Standardized the default entrance-theme pitch and removed obsolete sample-rate assumptions.
- Changing an entrance theme now has a consistent career cost.


### Existing character data

Characters keep their saved theme pitch. If a theme sounds unusually high or low, adjust its **Theme Pitch** in the character editor.

## 2.0.0 — Modernized Edition

- Migrated the game to the BlitzX3D engine and added support for Windows 10 and Windows 11.
- Added HD display modes and interface scaling for modern resolutions, including 1080p, 1440p, and 4K.
- Expanded gamepad support, including configurable directional controls and support for up to 16 buttons.
- Updated portraits and interface visuals with higher-resolution assets.
- Refined report layouts, stat-change highlighting, and career-calendar scrolling.
