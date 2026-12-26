# CYBERMORTEM Version 18.2.0

## City atlas cleanup
- Cleared faint, low-alpha neutral-gray matte pixels across all 240 city atlas cells while preserving opaque sprite artwork.
- Cleaned residual gray flecks below the fashion boutique in atlas row 27.
- Removed a narrow right-edge fragment beside the residential tower in atlas row 29.
- Preserved the 256×224 cell size, 2px gutters, 4px safe padding, and lossless RGBA WebP encoding.

## Validation
- Atlas decoded losslessly as RGBA WebP at 2062×6778.
- The local HTTP server and atlas asset returned HTTP 200 on the Windows project device.
- Cloud Chrome could not access that device's loopback URL, so no browser-console or visual pass is claimed.
- Poki distribution remains paused.
