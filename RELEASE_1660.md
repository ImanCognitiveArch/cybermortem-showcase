# CYBERMORTEM v16.6.0

## Work completed in this version
- Established the permanent sprite-sheet standard: one unique action per horizontal row, strict cell grids, transparent gutters, lossless WebP and documented playback rates.
- Rebuilt the guardian atlas with a distinct defense/parry action row and 240 × 240 px cells; rebuilt enemy-rim and enemy-walk sheets with 100 × 100 px cells.
- Added 30 distinct isometric city objects. Each uses eight cells in this order: Power OFF—Spring, Summer, Fall, Winter; Power ON—Spring, Summer, Fall, Winter.
- Connected city object season and power state to the in-game calendar and day/night cycle. Kept procedural rooms and their path/spawn exclusions.
- Regenerated and checked the Itch and Poki v16.6.0 archives.

## Current game status
- The source is version 16.6.0. The guardian atlas uses a 15 × 2 grid of lossless transparent 240 × 240 px cells with 1 px gutters.
- Private `main` and `release/poki` contain the v16.6.0 source and regenerated Poki build.
- Desktop gameplay and the hosted Poki build still need a visual browser review.

## Next planned step
- Review city scale, seasonal/powered transitions, guardian defense timing and mobile behavior in the browser, then make the next gameplay polish pass.
