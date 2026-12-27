# CYBERMORTEM · Version 20.0.0

**A neon survival story of memory, resilience, and a changing year inside Neo-Eden.**

[Play on itch.io](https://imancognitivearch.itch.io/cybermortem) · [Release notes](RELEASE_NOTES_v20.0.0.md)

## One run. One year. Fifteen minutes.

Each run carries Neo-Eden through four seasons. Day and night turn every two minutes. Weapons evolve, five districts reveal distinct enemy factions, and MORTEM adapts to habits shown during a run. The final stretch brings the story to peace: unstable forces fade, the city rests, and every hero chooses what to become after the fight.

## Daily Challenge — same date, same seed

**Every player gets the same daily starting world.** Survive the 15-minute year, compare scores, share the result card, and replay that seed to improve your route.

![Daily Challenge run in Neo-Eden](screenshots/v20.0.0-daily.png)

## Four heroes. Four ways to change.

Titan-X learns that strength can become shelter. Walkyrie-09 pairs precision with care. Old Man Chrome turns experience into wisdom he can pass on. Byte-Kid builds the future with friends instead of carrying it alone.

## Enemy groups

Groups use role-weighted steering: predicted pursuit, local separation, and obstacle-aware movement. Close fighters take turns pressing in while ranged enemies support from behind. It is a high-level design summary, not a source-code release.

## What’s in the game

- Four playable heroes with distinct weapons and themes.
- Five districts and 50 original enemies.
- Four seasons, day/night shifts, evolving weapons, and a story finale.
- Daily seeded runs with shareable results and same-seed rematches.
- Desktop and touch controls, difficulty choices, HELP, and trophy goals.

## Current game captures

<div align="center">
  <img src="screenshots/v20.0.0-menu.png" alt="Character and district selection in the current version" width="49%">
  <img src="screenshots/v20.0.0-daily.png" alt="Daily Challenge during a run" width="49%">
  <img src="screenshots/v20.0.0-help.png" alt="Hero stories and district scenes in HELP" width="49%">
  <img src="screenshots/v20.0.0-score.png" alt="Trophy artwork and score thresholds" width="49%">
</div>

## Goals we’re measuring

Our first targets are **65% visitor-to-gameplay conversion** and **five minutes average play time**. These are goals, not reported results. We will use platform analytics and real play sessions to measure them; this repository does not claim fabricated player counts.

<!-- release:start -->
## Latest Release & Version Log

**v20.0.0**

CYBERMORTEM v20.0.0 — Convergence Rifts

This release fixes the missing runtime file in the Itch package and brings five enemy families together in the Daily Challenge.

- Daily Challenge now opens recurring Convergence Rifts with all five factions, their stage attack patterns, an aerial rival, and the selected hero's signature ability.
- Kept the selected hero's music across menu visits, returned the language picker to Options, localized the hero prompts, and limited Rival Intel to once every 30 seconds.
- Reorganized the main menu and clarified the YYYY/MM/DD daily date.
- Added a share card preview with run details and original hero or rival artwork to Signal Lost and Score.
- Cached repeated world-object and collision work. A local 48-enemy browser stress run averaged 16.9 ms per frame after warm-up (about 59 FPS); the 95th-percentile frame was 16.8 ms. One 100 ms outlier occurred in the 10-second run. No browser errors or failed asset requests were recorded.
- Corrected the Itch build manifest so it contains every runtime script and stylesheet required by the loader. The extracted archive passed its required-file and CRC/read checks.
- Added current v20.0.0 Chrome captures for the menu, Daily Challenge, HELP, and Score.

Enemy groups continue to use role-weighted steering with predicted pursuit, nearby-body separation, and obstacle-aware positioning. This is a custom formation model rather than textbook Boids; no game source is included in the showcase. Poki remains paused.
<!-- release:end -->

Share today’s seed, invite a friend, and tell us what made Neo-Eden feel worth saving.
