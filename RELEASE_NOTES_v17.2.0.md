# Version 17.2.0

## Work completed in this version
- Fixed the JavaScript syntax error that prevented the gameplay renderer from loading after district entry.
- Added four 10-row hero atlases with 18 frames per row, 150×150 cells, 2px gutters, lossless WebP, and action manifests. Existing poses are retained; skill rows use character-specific pixel effects, while Hurt and Death rows are derived from existing poses.
- Kept atlas manifest data embedded in JavaScript so both file:// and HTTP paths avoid blocked JSON fetches.
- Built the Itch package only.

## Current game status
- The extracted Itch package entered a district in local file mode and on a local HTTP server.
- Canvas, city atlas, four enemy atlases, and player movement were present; no browser runtime errors or failed asset requests were recorded.
- Poki build and release/poki push are paused.

## Next step
- Review the expanded hero actions and confirm before resuming Poki work.
