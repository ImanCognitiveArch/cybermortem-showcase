# Changelog

## Version 17.6.0

### Work completed in this version
- Corrected hero Walk/Run animation timing to a one-second 8 FPS cycle, driven by actual movement and frozen by gameplay pause.
- Removed disconnected roof fragments from all 240 seasonal city cells; transparent two-pixel gutters verified.
- Kept menu rain moving independently of gameplay pause and removed the full-page exit backdrop.
- Added first-interaction audio resume, visible Sound On/Off state, and the intro signature cue.
- Added Story, Controls & Mechanics, and five-district Enemy Codex views with 50 real enemy thumbnails.
- Enlarged locked-stage icons and randomized enemy animation phase on spawn.

### Current game status
- Chrome checks passed on direct file launch and local HTTP with no console, page, or HTTP errors.
- Poki packaging and release/poki remain paused.

### Next step
- Review the screenshots and continue the next approved art and gameplay pass.

## Version 17.4.0

### Work completed in this version
- Finalized five stage-specific atlases with 50 original models, 30 animation rows per stage, eight frames at 8 FPS, and transparent 2 px gutters.
- Updated runtime routing and Service Worker cache for all five atlases and manifests.
- Passed 10 Chrome gameplay entries across stages 1–5 on `file://` and local HTTP with zero console, page, or HTTP errors.
- Built and CRC-verified the Itch archive.

### Current game status
- Version 17.4.0 is ready for Itch distribution.
- Poki packaging and `release/poki` remain paused.

### Next planned step
- Review the screenshots and complete longer device play sessions before resuming Poki work.

## Version 17.2.0

### Work completed in this version
- Fixed the syntax error that stopped the gameplay draw loop after entering a district.
- Added four 10-row hero atlases with lossless WebP, 150×150 cells, 2 px gutters, and row manifests.
- Kept manifest data in JavaScript for local-file and HTTP runtime compatibility.
- Built and verified the Itch package only.

### Current game status
- Extracted package entered a district in file and HTTP runs; canvas, city, enemies, and player movement rendered with no browser runtime errors or failed asset requests.
- Poki build and release/poki push are paused.

### Next step
- Review the added hero action rows before resuming Poki work.

## Version 17.1.0

- Added a strict 2 px transparent gutter protocol, exact crop math, nearest-neighbor drawing, and rounded positions.
- Repacked the city and enemy atlases; stage-based enemy rendering now uses all stage rows.
- Rebuilt the 50 pickup cells with distinct transparent icons and connected walk/run movement.
- Chromium and both ZIP integrity checks passed.
- The four hero sources still contain six rows; the full ten-action hero artwork remains unfinished.

## Version 17.0.0

- Seasonal 30 × 8 city atlas and 8-frame UFO sheet.
- Lossless Easter egg animation and permanent sprite sheet contract.
- Hero action-sheet authoring and full enemy runtime migration remained follow-up work.

## v16.6.0

- Adopted the permanent sprite-sheet standard and reusable build/validation toolkit.
- Rebuilt guardian cells to 240 × 240 px and enemy-rim/enemy-walk to 100 × 100 px, all with transparent 1 px gutters and lossless WebP.
- Added 30 city objects with eight seasonal and powered states each, connected to the game clock.
- Preserved procedural room generation and exclusions.
- Regenerated and checked the Itch and Poki archives.

## v16.5.1

The v16.5.0 package included the new city atlas, but a later seasonal-renderer override still drew the older landmark sheets. This hotfix routes the final draw pass to the new isometric atlas so parks, charging platforms, flying taxis, substations, waterworks, apartments, and estates appear in gameplay.

The background was also still using the old dense procedural markings. v16.5.1 replaces them with a cleaner wet-asphalt ground pattern and sparse, longer neon reflections. Procedural rooms and path exclusions remain unchanged.

Packages: CyberMortem-v16.5.1-itch.zip and CyberMortem-Poki-v16.5.1.zip.

## v16.5.0

- Published new isometric city landmark and sword-guardian artwork to the promotional gallery.
- Updated the showcase release version to 16.5.0.

## Version 17.5.0

- Rebuilt the city atlas using safe-box auto-fit, 4 px inner padding, 2 px transparent gutters and bottom-center anchors.
- Fixed enemy facing, pause-time animation freeze and standard projectile consumption after the first hit.
- Verified Chrome gameplay on local file and HTTP with no console, page or HTTP errors.
- Poki remains paused.
