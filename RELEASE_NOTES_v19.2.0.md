# CYBERMORTEM Version 19.2.0

## Release summary
A runtime stability and gameplay-depth update.

## Changes
- Fixed MORTEM hazard collisions to pass the player state to damage handling, eliminating the uncaught `Cannot create property \"hp\" on number` crash that stopped the animation loop.
- Added a guarded animation-frame recovery screen so an unexpected gameplay error cannot silently kill rendering.
- Reduced MORTEM inference cost with a spatial separation grid, bounded movement samples, and a 15 Hz tactical update cadence.
- Capped enemy density, transient particles, and loose XP crystals; excess XP is merged into nearby crystals rather than discarded.
- Added three build-gated weapon evolutions: Prism Lattice, Chrome Bore, and Aegis Nova.
- Added a visible daily seeded run; its UTC date seed is reproducible and included in the run report. The menu binds this entry safely after returning from a run.

## Verification
- Chrome over local HTTP: 60-second monitored run crossed the ten-second failure window, continued through level-ups, returned to the end screen, and recorded no uncaught errors. Canvas context remained available.
- Smoke-tested the daily seed against the current UTC date and exercised Prism Lattice, Chrome Bore, and Aegis Nova selection/effects.
- Verified ZIP integrity with 112 files and no bundled WAV files.
