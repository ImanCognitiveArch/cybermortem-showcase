# CYBERMORTEM v20.0.0 — Convergence Rifts

v20.0.0 fixes the missing release file that stopped the game loader and adds a new mixed-faction Daily Challenge experience.

- Added the missing v19.9 and v20 runtime files to the Itch release archive. The browser loader now completes with all requested files available.
- Daily Challenge brings five enemy families together in recurring Convergence Rifts. Each faction keeps its own attack pattern, an aerial rival uses a distinct flight motion, and the selected hero's daily ability can affect the fight.
- Hero music remains attached to the chosen hero when returning to the menu. The Options language picker returns to Options, hero prompts follow the selected language, and Rival Intel appears no more than once every 30 seconds.
- Reorganized the main menu into clear primary and run-action rows; the date is shown as YYYY/MM/DD.
- Signal Lost and Score include a share card preview with run details and original character or rival artwork.
- Short-lived scenery and collision caches reduce repeated work during combat. In a local 10-second browser stress run with the game's 48-enemy cap, the warmed sample averaged 16.9 ms per frame (about 59 FPS), with a 16.8 ms 95th-percentile frame and one 100 ms outlier. The run had no browser errors or failed asset requests. This is a desktop browser measurement, not a device-wide guarantee.
- District 1 uses a readable lower-speed ballistic shot.

Poki packaging and release remain paused.