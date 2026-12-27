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
