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

During some network blocks the game shows the public copy of the tables, up to a day old; your laps are sent when the server is reachable again.

## Discord games

If your community runs Discord games, a game created in the channel gets a card with a Join button. Press it and open the link
you are given: the browser starts OpenGP500 and takes you to the game. If the browser does not open the game, run OpenGP500, go to
Multiplayer > JOIN, type the code of the message in the address box (for example `ABCD-EFGH-2345`) and press CONTINUE. The host
must have the UDP port 27500 open (forwarded in the router) so the others can reach the game.

The first time you open one of these links the game asks once to allow `opengp500://` links (a key written under your own Windows
user, no administrator needed) and, before opening or joining a game, asks for your consent: opening a game sends your IP address to
the server, which keeps it only while the game is open and gives it to the players who join; joining makes the server see your IP
(only a hash of the truncated address is kept, for 30 days, for the limits). No file of your game is sent. You can switch the links
off or on again with the "Discord links" button of WORLD RECORDS (it removes the key). To remove the key by hand delete
`HKEY_CURRENT_USER\Software\Classes\opengp500`. Discord games need the online server; with
`url=off` (see above) they do not exist.

## Updates

From 0.1.3 the game checks for a newer version when it reaches the main menu and, if there is one, asks: UPDATE, LATER or
DON'T REMIND ME ABOUT THIS ONE (LATER asks again at the next start). UPDATE downloads the zip from this repository's release page,
checks it against a signed list of files, closes the game, replaces only the game's own files and starts it again. Your `Imported`,
`Mods`, `Seasons`, `CD` folders, `gp500_paths.txt` and your saved data are never touched. If the update fails or Windows is shut
down half way, the previous files are put back (at the next start, or by running `Update\gp500-swap.exe`). The PREVIOUS VERSION button in About (shown after an update)
goes back to the version before the last update. If the folder cannot be written to (for example Program Files) or this copy is
too old for a direct update, the game only shows the link to the downloads page. Version 0.1.2 and earlier have no updater: download
the zip by hand once.

The check is one anonymous request to the project's server (or to its public release page if the server is down); nothing about you is
sent. To switch it off write `update=off` in `Online\online.txt` (`url=off` switches off the online part as well).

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
  Their lap and top-speed records can be edited too (see below).
- **Seasons** (riders, teams, bikes, menus, sounds) have one more step: choose the season in
  the SEASON row, or the game keeps using the one selected before. A season you added shows
  up in the CONTENT list straight away, but it isn't used until you choose it. The SEASON row
  is in main menu > CONTENT from 0.1.2 (applied when you leave CONTENT), and in Options >
  Difficulty in 0.1.1. "1998 (ORIGINAL)" is always there.
- **Audio packs** and **complete community installs** work too. An install is split into
  its circuits, its season and its sounds.
- **Mod bikes** can be ridden in single race and time trial, on the OPEN BIKES pages
  after the normal teams. Not in the championship, and no records with them.

### Editing a mod circuit's records (Classic)

Every imported mod circuit has a text file `Default_Best_Laps.txt` in its folder,
`Imported\tracks\<circuit>\`. It is the circuit's own file if the mod brought one; if not,
the game leaves a commented template with no records in it. Open it with any text editor:
each block (`[BestLap Official]`, `[BestLap Unofficial]`, `[BestLap RealLife]`, `[TopSpeed Official]`...)
has a `Rider Name` and a `Lap Time` (seconds) or `Speed` (km/h), each value after two TABs. A block with a lap
of 36000 or a speed of 0 means "no record". Lines starting with `#` are ignored.

- The game reads the file every time the circuit loads, so just restart the race. If it has at least
  one valid lap, it is used instead of what the import stored in `records-default.json`.
- The record board in the race, the circuit card and the loading screen all show the **better** of this
  file's record and your own best lap on that circuit. The `[TopSpeed ...]` blocks give the board's top speed.
- Editing it does not freeze the circuit folder, it is not part of what makes two copies of a circuit
  "the same" in a LAN game, and Re-import never overwrites it while the mod's own records do not change.
- If the mod is updated with different records, the mod's new file comes in and your edited one is copied to
  `Imported\tracks\<circuit>\.replaced\<date>\Default_Best_Laps.txt` (CONTENT shows a note). Copy your lines back from
  there if you want them. If that copy cannot be made, your file is kept as it is and the note says so.
  Delete the file to get the mod's again.
- Circuits imported before 0.1.4 get the file on the next Re-import without being converted again (not
  folders you changed by hand and the game kept as they are). Those made from the old `records-default.json` have
  no top-speed blocks; they come back when the circuit is converted again.

### Editing a season's textures (Classic)

The rider, helmet and bike textures of a season you installed live in
`Seasons\<author.name>\Data\Textures\...`, with the same names the mod uses
(`Riders\<folder>\Rider.bmp`, `Riders\<folder>\Helmet.bmp`, `Bikes\...`). Edit or replace a file there.

- .bmp, .tga and (from 0.1.3) .png are accepted. If a texture exists in more than one
  format in the same folder, .bmp wins, then .tga (for the `AL_` ones, .tga first). A .png is used only
  when no .bmp or .tga of that name exists in any folder the game looks in (`Generic` included). The log
  (`Player.log`) tells you which file is used and which is ignored.
- Restart the game to see the change.
- Re-import does not touch your edits while the mod itself does not change. If you update the mod (a different file in `Mods`), or a new
  OpenGP500 version reinstalls it, the new version is installed and the files you edited or added under `Data\` are copied to
  `Seasons\<author.name>\.replaced\<date>\Data\...` (same relative path; earlier `.replaced` folders are carried over). The Content log
  says how many. If those copies cannot be made (a locked file, a path too long), the season is **not** updated this time: the installed
  folder stays exactly as it was, the log says so, and Re-import tries again. Your `season-roster.txt`, `calendar.txt` and `gp500.ini`
  are kept in place as before. To keep an edit, copy it back from `.replaced`.
- In CONTENT, **Season folder** opens the folder of the season selected there, and **Tracks folder** opens `Imported\tracks`.
- The `bike.png` in `Imported\bikes` is for HD / as a template. Classic does not read it.
- A large texture is loaded whole (a .png larger than 4096 pixels on a side is not loaded), but at game
  distance the rider covers few pixels (you notice it in replays and close cameras), so a huge file brings little.

Mods are made by other people and don't come with OpenGP500. Check their licence before
sharing them.

## Split screen

From 0.1.4, 2 to 4 players can ride on the same PC. Press SPLIT SCREEN on the main menu, under MULTIPLAYER (if the menu of a season
mod has no room for it, it is in Options > Graphics). Each player joins with their own device and leaves with the button on
their row. The first one is always the active pilot (change it with PILOT on the main menu); the others can choose theirs
here:

- Join with Enter or Space (keyboard) or Start / A (gamepad). From the third player on, the keyboard joins with Space, or click
  the free row.
- Choose stacked or side-by-side views, accept, and start a session as usual.

**Devices.** Click a player's device (or press Enter / A on it) to go through the free ones: keyboard, Pad 1 to Pad 4.
A gamepad that is already playing only changes its own row. After giving up its seat, a gamepad joins again with
Start. To find out which gamepad is which, press a trigger: its player's row lights up. With split screen set up, every player can also change
device in Options > Controls, from the main or the pause menu, with the button at the top right: keyboard or Pad 1 to
Pad 4. If another player holds that gamepad, the two swap, and the screen says so before you accept.

**Bikes.** Each player picks a team and a bike in turn. A bike that is already taken is greyed out and marked with its
player, and CANCEL returns to the previous player. In LAN games the extra players of a PC can only pick series bikes, and
get the next free one if theirs is taken.

**Controls for each player.** Options > Controls has buttons for PLAYER 1 to 4, also from the pause menu. Each player always
uses the set with their number, whichever key or button they joined with. Everything on the screen belongs to the selected
set, except the CAMERA panel, which is shared. A player who joined with a gamepad uses the gamepad profile of their set.

**Riding aids for each player.** Options > Difficulty, from the main menu, has the same buttons for PLAYER 1 to 4. The three
rows marked P1 to P4 (gears, braking and rider leaning) belong to the selected player; players 2 to 4 follow player 1 until
they choose something. The other rows are shared by everyone. As with one player, set them before the race.

Players 2, 3 and 4 start with these keys, and you can change them:

| Action | Player 2 | Player 3 | Player 4 (numeric keypad) |
|---|---|---|---|
| Throttle / brake | W / S | U / J | 8 / 5 |
| Steer left / right | A / D | H / K | 4 / 6 |
| Gear up / down | E / C | I / comma | 9 / 7 |
| Lean left / right | X / V | O / P | 1 / 3 |
| Lean forward / back | T / Y | 8 / 9 | minus / plus |
| Look back, reverse | B, N | full stop, 0 | 0, decimal point |
| Change camera | F | 7 | * |

Player 4's keys need Num Lock on. When players share the keyboard and use the same key, the one with the higher number keeps
it and the other's is moved to a free key for that race; with several players set up, their sets show which keys move.

Good to know:

- Many keyboards miss keys when several are held down at once, so with 3 or 4 players gamepads work better. If a gamepad goes off in a race on one PC, the game pauses
  until you resume it; plug it back in and it returns to the same player.
- A saved single race is resumed with one player.
- Any player can pause. Options > Controls then opens on the set of the player who paused.
- In a time trial each player can end their own session while the others keep riding. In a race, ending the session ends it
  for everybody, and whoever has not finished is not classified.
- In a single session, if the circuit cannot hold everybody, only the players that fit ride and the game says so.
- The number of players of a championship is set when you create it. If a circuit's grid cannot hold everybody, or the riders
  of a round do not match the championship's, player 1 rides that round alone.
- The weekly challenge is for one player, and nothing from a split-screen session is sent online.
- Each view is drawn separately, so on a slow PC lower the graphics level with 3 or 4 players.

## LAN

With the stock content, LAN works like the original. With mods, the host can also tick
mod circuits (up to 50), pick a custom calendar, and anyone can change bike in the room.
If a player doesn't have something, the game asks them once and downloads it from the
room. In 0.1.1 everybody needs the same season. From 0.1.2 a player with another season can
join: they see the host's bikes they can load, with riders and helmets from their own season.

Every PC needs the same OpenGP500 version and its own copy of the game (installed, or put there
with "Install from the CD / image...", see [INSTALL.md](INSTALL.md)). Allow
`OpenGP500.exe` in the Windows firewall (private networks).

### Playing over the Internet

You do not need a VPN tool. The host opens (forwards) **UDP port 27500** in the router to the
local IP of their PC, and allows `OpenGP500.exe` in the Windows firewall (private networks and, if it
still does not work, public ones). Guests type the host's public IP (or `ip:27500`, or a host name) in the
address field of the multiplayer screen. Guests do not need to open anything. Mod content the room shares
is sent over the same UDP port, so nothing else has to be opened.

Nothing from the original game goes over the network: each PC uses its own copy.

I've tested it with two PCs. If you play with more, tell me how it goes.

## HD mode

Not in this version.
