## Version 17.0.0\n\n- Seasonal 30 × 8 city atlas and 8-frame UFO sheet.\n- Lossless Easter egg animation and permanent sprite sheet contract.\n- Hero action-sheet authoring and full enemy runtime migration remain follow-up work.\n\n# Changelog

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