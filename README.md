# CYBERMORTEM · Version 19.6.0

**A neon survival story of memory, resilience, and a changing year inside Neo-Eden.**

[Play on itch.io](https://imancognitivearch.itch.io/cybermortem) · [Release notes](RELEASE_NOTES_v19.6.0.md)

## One run. One year. Fifteen minutes.

Each run carries Neo-Eden through four seasons. Day and night turn every two minutes. Weapons evolve, five districts reveal distinct enemy factions, and MORTEM adapts to habits shown during a run. The final stretch brings the story to peace: unstable forces fade, the city rests, and every hero chooses what to become after the fight.

## Daily Challenge — same date, same seed

**Every player gets the same daily starting world.** Survive the 15-minute year, compare scores, share the result card, and replay that seed to improve your route.

![Daily Challenge run in Neo-Eden](screenshots/v19.5.0-daily.png)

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
  <img src="screenshots/v19.6.0-menu.png" alt="Character and district selection in the current version" width="49%">
  <img src="screenshots/v19.5.0-daily.png" alt="Daily Challenge during a run" width="49%">
  <img src="screenshots/v19.6.0-help.png" alt="Hero stories and district scenes in HELP" width="49%">
  <img src="screenshots/v19.6.0-trophies.png" alt="Trophy artwork and score thresholds" width="49%">
  <img src="screenshots/v19.5.0-mobile-exit.png" alt="Mobile story ending with the full hero group visible" width="49%">
</div>

## Goals we’re measuring

Our first targets are **65% visitor-to-gameplay conversion** and **five minutes average play time**. These are goals, not reported results. We will use platform analytics and real play sessions to measure them; this repository does not claim fabricated player counts.

<!-- release:start -->
## Latest Release & Version Log

**v19.6.0**

CYBERMORTEM v19.6.0 — First-Run Clarity & Combat Flow

A focused release for smoother opening combat, clearer navigation, and reliable daily rematches.

- Skip appears with the title cover rather than during game loading. Exit stays on one line; Enter District, Continue, and zoom controls have consistent, legible styling.
- Removed repeated city-object work from the enemy update loop, capped active hostile hazards, and tuned Stage 1 shots with a readable ballistic arc and slower cadence.
- Daily Challenge shows the date as YYYY/MM/DD. Result cards can replay the same seed and rules or copy the seed separately.
- Upgrade choices use a compact mobile layout. Trophy art now uses the trophy sprite sheet and fits without an internal vertical scrollbar.
- Bounded seasonal weather follows the in-game calendar. A share action uses the device share sheet where available and clipboard fallback elsewhere.
- Removed the redundant Sound on overlay; audio remains configurable in Options.
- Replaced the menu, Daily Challenge, HELP, and trophy gallery captures with fresh v19.6.0 Chrome screenshots.

Enemy groups continue to use role-weighted steering with predicted pursuit, nearby-body separation, and obstacle-aware positioning. This is a custom formation model rather than textbook Boids; no game source is included in the showcase.
<!-- release:end -->

Share today’s seed, invite a friend, and tell us what made Neo-Eden feel worth saving.
