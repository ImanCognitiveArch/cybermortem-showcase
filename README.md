# CYBERMORTEM · Version 19.5.0

**A neon survival story of memory, resilience, and a changing year inside Neo-Eden.**

[Play on itch.io](https://imancognitivearch.itch.io/cybermortem) · [Release notes](RELEASE_NOTES_v19.5.0.md)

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
  <img src="screenshots/v19.5.0-menu.png" alt="Character and district selection in the current version" width="49%">
  <img src="screenshots/v19.5.0-daily.png" alt="Daily Challenge during a run" width="49%">
  <img src="screenshots/v19.5.0-help.png" alt="Hero stories and district scenes in HELP" width="49%">
  <img src="screenshots/v19.5.0-trophies.png" alt="Trophy artwork and score thresholds" width="49%">
  <img src="screenshots/v19.5.0-mobile-exit.png" alt="Mobile story ending with the full hero group visible" width="49%">
</div>

## Goals we’re measuring

Our first targets are **65% visitor-to-gameplay conversion** and **five minutes average play time**. These are goals, not reported results. We will use platform analytics and real play sessions to measure them; this repository does not claim fabricated player counts.

<!-- release:start -->
## Latest Release & Version Log

**v19.5.0**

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
<!-- release:end -->

Share today’s seed, invite a friend, and tell us what made Neo-Eden feel worth saving.
