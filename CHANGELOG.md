## Version 20.0.0

- Added recurring Daily Challenge Convergence Rifts that bring together all five enemy families and activate hero-specific abilities.
- Kept selected-hero music across menu visits, fixed language navigation, localized hero prompts, and capped Rival Intel at one display per 30 seconds.
- Rebuilt main menu action rows and added current v20 screenshots.
- Added result card previews and share actions in Signal Lost and Score.
- Cached world-object and collision work; local 48-enemy stress run averaged about 59 FPS with one 100 ms frame outlier.
- Fixed the Itch archive manifest to include every runtime file required by the loader. Archive contents and service-worker version are 20.0.0.
- Poki remains paused.

## Version 18.0.0

### Work completed in this version
- Validated all five enemy atlases against the 2px gutter and 4px safe-box protocol; manifests record passing validation and bottom-center anchoring.
- Enabled animated hero sheets in desktop performance mode, including gameplay-timed Walk and Shift-sprint rows.
- Localized HELP, all internal guidance, all four hero names, and original names for all 50 enemies across ten supported languages.
- Added the CYBERMORTEM lore lexicon and four distinct layered procedural hero themes with a four-second crossfade to adaptive stage music.
- Fixed the optional guardian attack callback that could raise a runtime ReferenceError.
- Updated the service-worker cache and game version to 18.0.0.

### Current game status
- Chrome desktop/mobile-emulation checks passed on file:// and HTTP with no console, page, or HTTP errors. Enemy and hero atlases loaded; HELP localization passed in all ten supported languages.
- Desktop keyboard movement and Shift sprint were separately exercised. Desktop Audio Signature and hero-theme transition paths passed.
- Poki package and release/poki remain paused.

### Next step
- Review the Golden Master package on itch.io and gather player feedback.

## Version 17.7.0

### Work completed in this version
- Restored and Safe-Box checked all 240 city cells from the complete source; no building pixels were cropped or erased.
- Removed ground confetti pixels and decorative seasonal flecks.
- Added Shift and touch sprint with 5-second capacity, 10-second cooldown, and 10-second linear recharge, including partial use.
- Updated HELP and NEURAL ARCHIVES, softened and unlocked the Audio Signature on first interaction, and updated the service-worker cache.

### Current game status
- Chrome checks passed on file://, HTTP, and iPhone emulation with no console errors.
- Itch archive verification is in progress. Poki remains paused.

### Next step
- Review release screenshots and continue the next approved art and gameplay pass.
# Changelog

## Version 19.5.0

CYBERMORTEM v19.5.0 — Clearer Choices, Smarter Crowds

A focused polish release for Neo-Eden: clearer menus, a shared daily run, readable trophies, and lighter combat.

- Daily Challenge uses the current local date as a shared deterministic seed. Entering it shows a dedicated in-run banner; HELP explains the 15-minute year and same-seed rematches.
- Enemy population is capped 20% lower on desktop and touch. Role-weighted pursuit and formation behavior keep pressure up while reducing crowd-update work.
- Standard shots consume on the first enemy hit. Piercing remains tied to the explicit Bore evolution.
- District cards now keep their artwork clear, align captions consistently, and place bright lock icons over the artwork instead of over labels.
- Removed the redundant Sound on overlay; the music control remains in Options. Restored visible plus/minus zoom symbols.
- Gave the affirmation its own cyan frame and kept Rival Intel in a separate dark red lane.
- The season calendar now appears only for brief day/night and season changes during gameplay.
- HELP now includes district scenes, four hero stories, and a Daily Challenge visual guide. Score & Trophies cards now show clear trophy artwork.
- Reframed the mobile exit artwork to show the full group and made its copy panel more transparent. Exit controls and behavior are unchanged.
- Updated the showcase with current screenshots and a high-level enemy movement explanation.
- Fixed the public-notes GitHub Action so unapproved/lightweight tags skip cleanly; approved notes are checked before they reach the showcase.

Enemy groups use role-weighted steering with predicted pursuit, nearby-body separation, and obstacle-aware positioning. This is a custom formation model rather than textbook Boids; no game source is included in the showcase.
## Version 17.6.0

### Work completed in this version
- Corrected hero Walk/Run animation timing to a one-second 8 FPS cycle, driven by actual movement and frozen by gameplay pause.
- Removed disconnected roof fragments from all 240 seasonal city cells; transparent two-pixel gutters verified.
- Kept menu rain moving independently of gameplay pause and removed the full-page exit backdrop.
- Added first-interaction audio resume, visible Sound On/Off state, and the intro signature cue.
- Added Story, Controls & Mechanics, and five-district Neural Archives views with 50 real enemy thumbnails.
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
- Passed 10 Chrome gameplay entries across stages 1Ã¢â‚¬â€œ5 on `file://` and local HTTP with zero console, page, or HTTP errors.
- Built and CRC-verified the Itch archive.

### Current game status
- Version 17.4.0 is ready for Itch distribution.
- Poki packaging and `release/poki` remain paused.

### Next planned step
- Review the screenshots and complete longer device play sessions before resuming Poki work.

## Version 17.2.0

### Work completed in this version
- Fixed the syntax error that stopped the gameplay draw loop after entering a district.
- Added four 10-row hero atlases with lossless WebP, 150Ãƒâ€”150 cells, 2 px gutters, and row manifests.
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

- Seasonal 30 Ãƒâ€” 8 city atlas and 8-frame UFO sheet.
- Lossless Easter egg animation and permanent sprite sheet contract.
- Hero action-sheet authoring and full enemy runtime migration remained follow-up work.

## v16.6.0

- Adopted the permanent sprite-sheet standard and reusable build/validation toolkit.
- Rebuilt guardian cells to 240 Ãƒâ€” 240 px and enemy-rim/enemy-walk to 100 Ãƒâ€” 100 px, all with transparent 1 px gutters and lossless WebP.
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


## Version 18.1.0

### Work completed
- Rebuilt the city atlas from fresh source art: 30 objects, eight distinct states, 2px transparent gutters and a 4px safe box.
- Restored desktop Walk/Run row selection, reduced egg and flower drop rates by half, and audited all 50 egg effect mappings.
- Added five rendered multilayer PCM themes and four-second crossfades on hero selection.
- Updated non-gameplay rain, HELP icon positioning, selection highlights, lock art and sprint HUD placement.
- Bumped the game and service-worker cache to 18.1.0; added audio/UI precache.

### Current status
- City atlas passed scripted transparency, safe-box, distinct-state and lossless WebP checks. Itch archive CRC passed.
- Browser cloud policy blocked file:// navigation; no browser workaround was used. Poki remains paused.

### Next step
- Review the Itch package in Windows Chrome and gather player feedback.

## Version 18.2.0
- Cleaned faint low-alpha gray matte pixels across all 240 city atlas cells.
- Removed the boutique base specks and narrow residential tower edge fragment.
- Preserved lossless RGBA WebP, 2px atlas gutters and the city object layout.
- Local HTTP checks returned 200 for the game metadata and city atlas. Cloud Chrome could not access the Windows device loopback, so browser-console/visual verification is outstanding.
- Poki release remains paused.



## Version 19.6.0

- Moved Skip to the title cover so it is absent during game loading.
- Removed repeated city-object work from enemy updates, bounded hostile projectiles, and tuned Stage 1 ballistic shots.
- Added a readable YYYY/MM/DD daily challenge date and a functional same-seed rematch action with separate seed copying.
- Kept Exit on one line, corrected cyan navigation/continue styling, and fixed zoom control glyphs.
- Reworked upgrade cards for compact mobile readability and displayed earned/locked trophy sprite art without internal scroll.
- Connected bounded seasonal weather particles to the in-game season.
- Added a share action and removed the redundant Sound on overlay while retaining audio controls in Options.
- Chrome HTTP smoke checks covered desktop and mobile layouts, same-seed replay, trophies, upgrades, and clean browser errors.
