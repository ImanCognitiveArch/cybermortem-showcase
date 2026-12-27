# CYBERMORTEM v19.6.0 — First-Run Clarity & Combat Flow

This update sharpens the first minutes of a run and makes the interface more reliable across screen sizes.

- **Cover-only Skip:** Skip now appears with the title cover and Audio Signature, not during game loading.
- **Smoother opening combat:** Removed repeated city-object work from the enemy update loop, capped active hostile hazards, and tuned Stage 1 fire with a readable ballistic arc and slower cadence.
- **Daily Challenge:** The current date is shown as YYYY/MM/DD. The result card can restart the same seed and rules, with a separate copy-seed action.
- **Clearer controls:** Exit stays on one line, Enter District and Continue use a consistent cyan treatment, and zoom controls render clean symbols.
- **Reworked upgrades:** Each level offers three readable choices, evolution options are clearly marked, and capped modules are removed from the draft so selections stay useful. The layout adapts to compact mobile screens.
- **Trophy gallery:** Trophy art uses the project’s trophy sprite sheet, with locked and earned states clearly distinguished and no internal vertical scroll.
- **Seasonal atmosphere:** Bounded weather particles follow the in-game season without allowing unbounded particle growth.
- **Share:** A native share action is available where supported, with a clipboard fallback.
- **Audio control:** The redundant Sound on HUD button is removed; music remains configurable in Options.

Tested in Chrome over the local HTTP server at 127.0.0.1:8080, including desktop and mobile viewports, cover Skip placement, daily replay with the same seed, trophy layout, and upgrade layout. Browser console and page errors were clear in the smoke run. Performance sampling after startup showed an 18.2 ms p95 frame interval over 300 frames with 49 enemies; one-off startup spikes remain excluded from that steady-state percentile.
