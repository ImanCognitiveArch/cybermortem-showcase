# Version 18.0.0 — Golden Master

## Work completed in this version

- Validated all 5 stage enemy atlases against the 2px horizontal/vertical gutter and 4px safe-box protocol. All 30 rows per stage passed; the existing frames already fit, so no enemy pixels were altered or cropped. Manifests now record the validation results and bottom-center anchor requirement.
- Fixed desktop hero sprite rendering so the atlas animation is used in performance mode as well as quality mode. Walk and Shift-sprint rows advance with the gameplay clock.
- Added localization for HELP, its story/mechanics/NEURAL ARCHIVES views, all 50 enemy aliases, and all four hero names across the 10 supported languages.
- Added the reusable CYBERMORTEM lore lexicon with 50 original enemy names across five districts and ten enemy roles.
- Added four original multi-layer hero themes with bass/percussion, atmospheric pads, arpeggio, and distinct lead motifs. Hero themes alternate with the adaptive stage score using four-second gain crossfades.
- Kept first-gesture AudioContext resume and confirmed the Audio Signature fires on desktop.
- Fixed an optional missing guardian attack hook so gameplay no longer emits a runtime ReferenceError when that legacy helper is absent.
- Updated the service-worker cache to v18.0.0.

## Current game status

- Chrome checks passed for desktop and mobile emulation on file:// and HTTP: no console, page, or HTTP errors; all five enemy atlases and four hero atlases loaded.
- HELP and localized hero names passed on English, Chinese, Hindi, Spanish, Arabic, Bengali, Portuguese, Russian, Japanese, and Persian.
- Desktop keyboard movement and Shift sprint were separately confirmed; the Audio Signature ran after a desktop user gesture, and the hero score crossfade path was exercised.
- Poki packaging and the release/poki branch remain paused.

## Next step

- Review the Golden Master package on itch.io and collect player feedback for the next content update.
