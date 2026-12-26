# CYBERMORTEM — Version 18.1.0

## Work completed in this version
- Rebuilt the 30-object city atlas from fresh generated source artwork, with eight seasonal/off-on states, 2px transparent gutters, 4px safe padding, nearest-neighbor fit, bottom-center anchors, lossless WebP and a validation manifest.
- Restored desktop hero Walk/Run row selection from keyboard movement and Shift sprint.
- Halved egg and flower drop rates and limited visible egg/flower pickups; audited all 50 egg entries against gameplay effect channels and the HUD notice path.
- Rendered the main theme and four hero themes as stereo PCM WAV files from the project's layered procedural synth. Hero selection starts its matching theme with a 4-second audio crossfade.
- Kept menu rain moving across non-gameplay screens; corrected HELP egg sprite positions; strengthened selected hero/district cards, added a crisp white lock icon and raised the sprint meter.
- Updated version and service-worker cache to 18.1.0 and precached the new UI and audio assets.

## Current game status
- Version 18.1.0 source and Itch package prepared; Poki remains paused.
- The city atlas passes scripted checks for 30 objects × 8 distinct states, transparent gutters, safe-box bounds and lossless WebP output.
- The cloud Chrome browser rejected file:// navigation by its security policy. No alternate browser path was used; Windows file inspection and static checks were completed.

## Next step
- Review the Itch package in Windows Chrome and continue Poki only after separate approval.
