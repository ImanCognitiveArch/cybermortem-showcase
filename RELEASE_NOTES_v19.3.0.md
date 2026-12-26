# CYBERMORTEM Version 19.3.0

## Release summary
A rendering stability update for dense combat.

## Changes
- Fixed the MORTEM hazard damage call that stopped the animation loop and guarded the recovery UI.
- Reduced AI separation cost with spatial hashing and bounded, lower-frequency tactical inference.
- Capped particles, loose XP, and enemy count to keep combat work bounded while preserving XP value.
- Added three weapon evolutions and a reproducible daily seeded run.
- Added a display-sized Canvas pixel budget. Normal and quality modes now scale backing resolution to the screen pixel count while retaining nearest-neighbor pixel art.

## Verification
- Chrome local HTTP run crossed the original ten-second failure point, passed level-ups, and recorded no uncaught errors or lost Canvas context.
- A 25-second render profile at roughly 58–59 enemies showed the late-run rolling frame time improving from about 20 ms to about 12 ms after the Canvas pixel-budget change.
- Smoke-tested the daily UTC seed and Prism Lattice, Chrome Bore, and Aegis Nova effects.
- Itch ZIP archive integrity verified; no WAV assets included.
