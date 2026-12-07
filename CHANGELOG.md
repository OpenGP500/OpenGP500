# Changelog

## 0.1.1 - fixes and install from the CD

Release date: 2026-12-08.

- Install from the original CD or from an ISO/BIN image, without its old installer (it doesn't
  run on current Windows): "Install from the CD / image..." on the "game copy is missing"
  screen. Nothing is written to the disc or the registry.
- WORLD RECORDS button in the main menu, and the challenge ranking is always in the
  challenge dialog.
- Online names: your rider name (or a short code added to it), instead of `Rider-xxxx`.
  WORLD RECORDS shows "You appear as...".
- New "Minimum" graphics level for slow PCs.
- Correct starting grid with season mods: bikes, marks, lights and scenery props.
- Mod skins in BMP or TGA that came out blank now load.
- A season present both as an archive and as a folder is used once, with a notice. Long
  paths work, and unreadable files are named in the Content screen.
- "Preparing game data" no longer repeats after a temporary failure.
- Fixed: a lap made against a downloaded ghost was not sent to the records (0.1.0 bug).
- Exporting a challenge picks the right circuit.
- The CD install and the rider fit retry when Windows locks a file for a moment.
- Braking now makes the bike fall like in the original: soft or warm tyres no longer stop a
  leaned bike from falling under hard braking. This changes the physics, so the world records
  start again from empty tables (the old ones are archived) and there is a new challenge.
  Your old local ghosts are kept (moved aside) and don't stop your new laps from being sent.
- RUN button in the challenge section of WORLD RECORDS: it picks the challenge bike and circuit
  and takes you to the bike and setup screen.
- Season mod bikes that showed only wheels and rider at medium or low detail are drawn whole,
  like in the original.
- The "500 2T 2026" engine sound no longer goes up in steps on some sound cards.
- Text boxes no longer let text run outside them. The multiplayer host address takes only
  address characters, keeps up to 259 of them (an IP with :port or a long machine name) and,
  like the chat line, scrolls inside its box.
- Options > Difficulty, SEASON row: shows the position (for example SEASON 2/6), and long
  season names are cut in the middle so similar ones stay different. "1998 (ORIGINAL)" fits.

The release notes are in `CHANGELOG.txt`, inside the zip.

## 0.1.0 - first public release

Release date: 2026-12-05.

The first public version. The release notes are in `CHANGELOG.txt`, inside the zip.
