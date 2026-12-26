# CYBERMORTEM Version 19.1.0

## Release summary
A stability and asset pass focused on clean startup, a smaller playable build, and completing the active MORTEM systems.

## Changes
- Regenerated city-atlas rows 11, 14–19, and 26–29 from original artwork with transparent 2px gutters, 4px safe padding, nearest-neighbor fit, and bottom-center alignment.
- Hardened new-run resets when switching heroes.
- Removed rendered WAVs from the game package and restored live procedural WebAudio hero themes.
- Connected MORTEM's senses to the game's real season and day/night clock; completed Rook-7 memory and ECHO's weapon-mirroring attacks.
- Changed enemy projectiles to clean pixel-art shapes.
- Archived unused legacy assets and old packages without deleting them.

## Verification
- Chrome over http://127.0.0.1:8080: four fresh runs initialized; no console exceptions; canvas rendered; no WAV requests.
- Target city cells passed safe-box and transparent-gutter checks.
- Itch package integrity passed: 112 files, no WAVs; runtime-loaded files are included.
