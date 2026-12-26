# CYBERMORTEM — Version 19.0.0

## Runtime and combat
- Raised the hero's base movement speed by 25%; kept Easy unchanged and increased Normal and Hard pressure.
- Added a per-enemy 5–15% render scale, scale-aware collision radius, population adjustment, and soft separation.
- Added MORTEM behavior tracking with a rolling 20-second observation window, short counter-tactic windows, player-velocity lead, and a three-attacker melee cap.
- Added five stage-colored projectile families, including ricochet, slowing, splitting, fan-spread, and delayed laser telegraphs.
- Added the Rook-7 memory hook, a late-run ECHO encounter hook, and a seed/survival/run-memory end card.

## Player feedback
- Replaced selected menu-card borders with a stronger cyan inner highlight.
- Easter Egg pickups now announce their named effect and a short localized affirmation.
- Power-slot activation invokes one of five MORTEM counterplay tools: decoy, neural wipe, ghost trail, mind hack, or silent step.
- Added MORTEM discovery feedback and enemy markers.

## Verification
- Served the build at http://127.0.0.1:8080 on the Windows host.
- Chrome headless session selected a language, entered the district, moved the player, loaded enemies, and reported no console errors or uncaught exceptions.
- JavaScript syntax checks passed.
- Poki packaging and the release/poki branch remain paused.
