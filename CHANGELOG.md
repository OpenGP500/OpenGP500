# Changelog

## 0.1.4 - Split screen, menu music and pilots

Release date: 2026-12-24.

**New**

- **Split screen for 2 to 4 players on one PC**: single races, practice, qualifying, time trial,
  championships and LAN games, with season mods and mod circuits too. Each player has their own
  pilot, team, bike, camera, pits, results, records and ghost.
- **Controls for each player**: four sets, for the keyboard or a specific gamepad (Pad 1 to 4).
  Up to four players can share one keyboard.
- **Riding aids for each player**: gears, braking and rider leaning, each manual or automatic.
- **Menu music from your own game CD**, or from a `Music` folder with your own files.
- **Pilots**: several people can share the PC, each with their own settings, controls, records,
  saved games and online identity. Your current data stays as the first pilot.
- **Portable mode**: keep all the data next to the game.
- **STOCK COLLISION**: bikes touch again with season mods that ship a broken collision shape.
- The numeric keypad digits and the extra `<` `>` key can be bound in Controls, and the M key is
  free (it used to mute the sound).
- TV caption in replays: OFF, ALWAYS or 5 S, and T shows or hides it.

**Mods**

- Season mods made for a modified game exe show their own menus, with their films and sound.
- Fixed mod riders whose head sank between the shoulders.
- Four-stroke sound for the bikes that a season's sound pack does not cover.
- The race board shows the default record of mod circuits, and you can edit it.
- The files you edit in an installed season are kept, and editing its `GPParticipants.txt` now
  changes the riders. CONTENT has buttons that open the season and circuit folders.
- Fixed blue edges on fences and nets of community circuits (the first start converts your mod
  circuits again, which takes a while).
- WORLD RECORDS is reachable with mod menu skins too.

**Fixes**

- Replays recorded on mod circuits, or with a season that has no rider number 1, load again.
- Replay bar: no longer in screenshots, and no more 4:3 view with black bars on wide screens.
- The penalty message in replays shows the rider's name and the seconds.
- Possible fix for races with no engine sound.
- Long names are no longer cut in the lists added by OpenGP500: the selected row shows them whole.
- Installing from a CD image that contains links is refused with a clear message.

**Online and LAN**

- 0.1.4 can only join 0.1.4 rooms, in LAN and in Discord races.
- Discord races show the host's season and circuit, and tell you when the host runs another version.

The full release notes are in `CHANGELOG.txt`, inside the zip.

## 0.1.3 - Discord races, records fallback and mod fixes

Release date: 2026-12-15.

- In-game updater: from this version on, the game offers new versions itself and checks the
  download against a signed list before touching anything. Your Imported, Mods, Seasons and
  saved data are never replaced, and PREVIOUS VERSION in About goes back. 0.1.2 users update
  by hand one last time.
- Network races created from the community Discord with `/partida`: the bot posts a card with
  a Join button that opens the game and joins the host, with no IP to type.
- WORLD RECORDS: when the server can't be reached, the public copy of the tables (up to a day
  old) is shown and your laps are sent later. The title shows the circuit name, and each past challenge
  in HISTORY opens with its final table and your position.
- Fixed parts of the bikes looking see-through with some season mods.
- Fixed flickering trees on community circuits (the first start converts your mod circuits
  again, which takes a while).
- CONTENT is always reachable with mod menu skins.
- Time trial: G hides or shows the ghost (and silences it).
- Season textures can be .png files.
- Replays are saved on their own when a session ends, as in the original, and now also on mod
  circuits and with mod bikes. Optional TV caption in replays.
- Gamepad right stick turns your head in the onboard views; optional HUD gear in the cockpit.

The release notes are in `CHANGELOG.txt`, inside the zip.

## 0.1.2 - CONTENT screen, camera settings and mod fixes

Release date: 2026-12-11.

- SEASON, ROSTER and SEASON LOOK moved from Options > Difficulty to main menu > CONTENT.
  A season mod you add is used only after you choose it in SEASON.
- ADD MOD button in CONTENT: pick the mod files or a folder and the game copies and imports them.
- New CAMERA panel (Options > Controls, also in the pause menu): field of view for each view,
  distance, height and look-at height for the chase views, tilt and eye position for the onboard
  views. ORIGINAL, the default, keeps the original views.
- Classic LAN: a player with another season can join the room (both on 0.1.2) and race the
  host's field; riders and helmets stay those of their own season.
  Rooms allow AI when every circuit has AI data, even unverified.
- Time trial: BEST LAP / SAME BIKE switch under GHOST, to race against your best lap with the
  same bike.
- The replay keeps the whole race from the start.
- Fixed the starting grid shifted with a season mod when the copy has loose track files.
- More community circuits load: decimal commas in trackdata.txt, more than 64 TV cameras,
  bright sun colours and some RAR archives no longer stop them. The AI rides circuits with
  rough AI data far better.
- Textures of the series circuits and of mod circuits can be replaced with your own files.
- Practice and qualifying HUD, time trial HUD and grandstands like the original.
- WORLD RECORDS: the scrollbar works with the mouse. A lap that doesn't count because of the
  gp500.ini rules now says which rule.
- The weekly challenge stays armed between sessions.
- Fixed stutter in time trial that grew with the number of mods, and the mouse arrow staying
  on screen during the race.
- Missing characters in the Classic menus no longer show as '#'.

The release notes are in `CHANGELOG.txt`, inside the zip.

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
