# CYBERMORTEM

A browser-based cyberpunk survival experience with four survivors, five districts, adaptive procedural music and pixel-art combat.

## Project overview

CYBERMORTEM explores how rhythmic interaction, feedback and focused attention can shape the experience of cognitive load. Its design draws inspiration from active meditation and human–AI interaction. These are design themes, not claims of clinical benefit or validated treatment.

## Play & Distribution

- [Play on itch.io](https://imancognitivearch.itch.io/cybermortem)
- Poki — planned submission; link to be added if accepted.

<!-- release:start -->
## Latest Release & Version Log

**v8.1.2**

- Rare collectible flowers, 50 randomized pickup effects and character-specific abilities.
- Stage reports with symbolic satisfaction charts and local save/resume.
- Character themes, cinematic score transitions and multilingual affirmations.
<!-- release:end -->

[Full changelog](CHANGELOG.md)

## Visual Showcase

### Neon Slums · Titan
![Titan in Neon Slums](screenshots/neon-slums-titan.webp)

### Neon Slums · Valkyrie
![Valkyrie in Neon Slums](screenshots/neon-slums-valkyrie.webp)

### Bio-Lab 09
![Bio-Lab gameplay](screenshots/bio-lab.webp)

### Sky-Rail Express
![Sky-Rail battle](screenshots/sky-rail-battle.webp)

## Architecture & Privacy-by-Design

The game runs in a browser using HTML Canvas and JavaScript. Web Audio API synthesis produces the adaptive score and sound effects locally. Language preferences, unlocks and saved runs use browser localStorage.

The game contains no analytics or player tracking. The optional creator feedback form sends the supplied message, optional name, language and game version to Supabase only when submitted. The database uses row-level security and permits anonymous inserts without public message reads. Network services may process ordinary connection metadata.

## Controls

WASD / arrow keys to move. Drag on touch screens. Attacks are automatic. Press Esc or MENU to pause.

Created by [Iman Khorami](https://github.com/ImanCognitiveArch/).
