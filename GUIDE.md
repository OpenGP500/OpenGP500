# How OpenGP500 works

With the default season, "1998 (ORIGINAL)", this is the original game: same rules,
circuits, bikes, riders, AI, championship and saved games, all read from your copy.
Everything else is new, and you can use it or not.

## New in the menus

- **Main menu**: new rows CUSTOM CHAMPIONSHIP, CONTENT and WORLD RECORDS. CONTENT shows your
  mods and, from 0.1.2, is where you choose the SEASON, ROSTER and SEASON LOOK (see Mods).
- **Options > Graphics**: Classic or Modern look, widescreen resolutions, a "Minimum"
  level for slow PCs, an "Extreme" level with a longer draw distance, VSync and the menu language.
- **Options > Difficulty**: opposition strength up to 180 % and show or hide the ghost (in
  0.1.1 also the season rows).
- **Options > Controls**: force feedback strength, invert steering (for handlebar
  setups) and the adaptive triggers of a DualSense. Any gamepad works in the menus. From
  0.1.2, the CAMERA panel sets the field of view, distance, height and tilt of each view
  (also in the pause menu); ORIGINAL keeps the original views.

## Custom championship

Make your own calendar: 1 to 64 rounds, in any order, with the stock circuits and the
mod circuits that have AI data. Save it with a name and use it again whenever you want.

It shares the saved games with the normal championship, so there is only one
championship in progress at a time.

## World records and the weekly challenge

The main menu and the time trial circuit selection have a WORLD RECORDS button. There you see the full
list of each stock circuit and the table of the weekly challenge. The challenge ranking is also always in the challenge dialog.

- Only laps with the stock 1998 season and bikes, without assists and with the normal
  game rules, count for the world records.
- The weekly challenge sets the circuit, the bike and the weather. The CHALLENGE button
  (WEEKLY CHALLENGE in 0.1.1) gets it. One row per player, your best lap.
- GET GHOST loads someone's lap as your ghost.

The first time you reach the main menu the game asks once whether to share your laps
(ACCEPT is selected; NO, THANKS sends nothing). Your laps are only sent if you accept
"Share my laps"; until you answer, or if you say no, they are kept only on your PC (never sent), and if you accept later the
best lap of each circuit is sent then. You can change your answer in WORLD RECORDS. What goes to the server: your
rider name (as your public alias), the lap with its ghost and a fingerprint to
check it, and the game version. No email and no files of your game. STOP SHARING stops it (the laps
stay on your PC, unsent), and DELETE MY DATA (also offered if you said no) removes your alias, laps and ghosts from the
server and the unsent laps from your PC.

The tables are public, with a daily public copy. The server keeps your IP only truncated
and hashed, for 30 days.

The alias shown in the tables is your rider name, the one you type when you choose a
team (letters, digits, space and `_ - .`, 3 to 20 characters; accents are written without
them). If someone already has it, a short code is added to it. If you change your name, the
alias follows it the next time the menus run (it is the last name you accepted, whichever season
you were in). A name of one or two characters, such as `RE`, is shown with a short code (`RE-k3f9`).
The name your PC came with in the box is not used unless you type it yourself; until you have
chosen a name, a generated alias (`Rider-xxxx`) is used. WORLD RECORDS shows "You appear as ...", with the reason
when the alias is the generated one. If you accepted an earlier version of the question (which said the alias was anonymous),
the game asks once more, and keeps your alias as it was until you answer.

To switch the online part off, write `url=off` in
`%USERPROFILE%\AppData\LocalLow\OpenGP500\OpenGP500\Online\online.txt`.
To use another alias instead of your rider name, write `alias=...` in that same file.

## Mods

Drop the mod in the `Mods` folder as you downloaded it (zip, rar, 7z, ace or a folder)
and start the game. The CONTENT screen shows what came in, and why if something didn't.
You never have to edit a mod's files.

From 0.1.2 you can also use the ADD MOD button in CONTENT: choose the files (or a folder) and the game copies
them to `Mods` and imports them. If a file with that name is already there, the new one is copied
as `name (2)` and the old one is not touched.

Put a season mod in `Mods` as the archive OR as the folder, not both. If both are there, the
game uses one season and tells you.

- **Circuits** show up in the circuit list. If their AI data is good you can race
  against the AI. If not, time trial and practice. Their records are kept apart.
  From 0.1.2, their textures are also written as PNG files in `Imported\tracks\<circuit>\model\textures`:
  put a .bmp, .tga or edited .png with the same name there to replace one (Classic). Re-import never overwrites it.
- **Seasons** (riders, teams, bikes, menus, sounds) have one more step: choose the season in
  the SEASON row, or the game keeps using the one selected before. A season you added shows
  up in the CONTENT list straight away, but it isn't used until you choose it. The SEASON row
  is in main menu > CONTENT from 0.1.2 (applied when you leave CONTENT), and in Options >
  Difficulty in 0.1.1. "1998 (ORIGINAL)" is always there.
- **Audio packs** and **complete community installs** work too. An install is split into
  its circuits, its season and its sounds.
- **Mod bikes** can be ridden in single race and time trial, on the OPEN BIKES pages
  after the normal teams. Not in the championship, and no records with them.

Mods are made by other people and don't come with OpenGP500. Check their licence before
sharing them.

## LAN

With the stock content, LAN works like the original. With mods, the host can also tick
mod circuits (up to 50), pick a custom calendar, and anyone can change bike in the room.
If a player doesn't have something, the game asks them once and downloads it from the
room. In 0.1.1 everybody needs the same season. From 0.1.2 a player with another season can
join: they see the host's bikes they can load, with riders and helmets from their own season.

Every PC needs the same OpenGP500 version and its own copy of the game (installed, or put there
with "Install from the CD / image...", see [INSTALL.md](INSTALL.md)). Allow
`OpenGP500.exe` in the Windows firewall (private networks).

Nothing from the original game goes over the network: each PC uses its own copy.

I've tested it with two PCs. If you play with more, tell me how it goes.

## HD mode

Not in this version.
