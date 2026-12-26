# CYBERMORTEM — Version 17.5.0

## Work completed in this version
- Rebuilt the 30 × 8 city atlas with transparent 2 px gutters, a 4 px safe box, proportional nearest-neighbor fitting and shared bottom-center anchoring.
- Added the Safe-Box Auto-Fit & Zero-Overflow protocol to the permanent sprite sheet standard.
- Corrected enemy orientation so stage sprites face the player.
- Froze visual time, enemy animation frames and camera motion while paused.
- Made ordinary shots stop after the first enemy hit; Titan-X piercing fire remains explicit.

## Current game status
- Chrome checks passed on both `file://` and local HTTP. The city and enemy atlas loaded; facing, pause freeze and single-target shot behavior passed.
- No console, page or HTTP errors were recorded.
- The Itch archive passed CRC and required-file checks.
- Poki packaging and the `release/poki` push remain paused.

## Next planned step
- Continue asset and gameplay review under the safe-box standard.
