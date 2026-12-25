# Changelog

## v16.6.0

## Work completed in this version
- Rebuilt the guardian atlas with a distinct faceted ward/parry row; preserved the original sword-action row and exported lossless transparent WebP.
- Repacked enemy-rim and enemy-walk sheets into strict 100 × 100 px cells with 1 px transparent gutters. Kept the already compliant enemy-standard atlas after its grid, gutter, VP8L and row-uniqueness checks passed.
- Replaced the active city atlas with 30 distinct isometric landmarks, each in one 8-cell row ordered OFF Spring/Summer/Fall/Winter then ON Spring/Summer/Fall/Winter. Added deterministic runtime selection from the game's season and day/night cycle, with subtle powered-state glow.
- Kept the existing room layout and room path/spawn exclusions in place; city artwork changes only affect exterior landmarks.
- Added the persistent sprite-sheet standard, reusable Pillow builder/validator and a 30-object state manifest to the Research-Portfolio.

## Current game status
- Source version: 16.6.0. Itch and Poki archives are generated from the same working tree and receive archive-integrity and asset-grid checks before delivery.
- The active hero atlases already use 150 × 150 px cells with 1 px gutters. Older hero atlas URLs were removed from the active menu animation source.
- The private GitHub checkout and requested release/poki branch still require a repository sync; the showcase repository is a separate public checkout. No remote branch or tag is recorded as complete until its push is confirmed.

## Next planned step
- Review the desktop and Poki builds in-browser for city scale, season/power transitions, guardian defense animation and mobile performance. Then sync the same verified files to private main, release/poki and cybermortem-showcase, and create tag v16.6.0 on each requested repository.

## v16.5.1

The v16.5.0 package included the new city atlas, but a later seasonal-renderer override still drew the older landmark sheets. This hotfix routes the final draw pass to the new isometric atlas so parks, charging platforms, flying taxis, substations, waterworks, apartments, and estates appear in gameplay.

The background was also still using the old dense procedural markings. v16.5.1 replaces them with a cleaner wet-asphalt ground pattern and sparse, longer neon reflections. Procedural rooms and path exclusions remain unchanged.

Packages: CyberMortem-v16.5.1-itch.zip and CyberMortem-Poki-v16.5.1.zip.

## v16.5.0

- Published new isometric city landmark and sword-guardian artwork to the promotional gallery.
- Updated the showcase release version to 16.5.0.