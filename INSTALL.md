# Installing OpenGP500

## Before you start

- Windows, 64-bit.
- The original game installed on your PC, or the original CD (or an image of it): OpenGP500
  can install from the CD by itself, without the old installer.
- Unzip OpenGP500 in a folder you can write to, not in Program Files. It creates a few
  folders next to the program (`Imported`, `Seasons`, `CD`...). Leave them alone.

## First start

1. Run `OpenGP500.exe`.
2. It looks for your copy for a few seconds: the Windows registry, the usual install
   folders, your CD drives and the `CD` folder of OpenGP500.
3. If it doesn't find it, you get a folder picker. Choose the folder where the game is
   installed, the one with `gp-data.dkz` inside. It remembers it.
4. "Preparing the game data", circuit by circuit. Under a minute on most PCs, and only
   the first time. Better not to close it, but if you do, it carries on next time.
5. Then the usual intro and the main menu.

The game starts in English. You can change the language in Options > Graphics
(LANGUAGE).

If something looks wrong after you change or move your game, press Re-import in the
main menu > Content.

## Mods

1. Put the mod in the `Mods` folder next to `OpenGP500.exe`, as you downloaded it (zip, rar,
   7z, ace or a folder). For a season mod, the archive OR the folder, not both. From 0.1.2
   you can also use ADD MOD in main menu > CONTENT.
2. Start the game (or press Re-import in main menu > CONTENT). The CONTENT screen lists what
   came in, and why if something didn't.
3. Circuits show up in the circuit list by themselves. **A season mod has one more step**:
   choose it in the SEASON row, or the game keeps using the season selected before.
   - 0.1.2 and later: main menu > CONTENT > SEASON (applied when you leave CONTENT).
   - 0.1.1: Options > Difficulty > SEASON.

More in [GUIDE.md](GUIDE.md), section Mods.

## No installer? Install from the CD or an image

The original installer from 1999 doesn't start on current Windows. You don't need it:
OpenGP500 can install the game by itself from the CD or from an image of it.

1. Start OpenGP500. If it doesn't find a copy of the game, you get the "game copy is
   missing" screen.
2. Press "Install from the CD / image...".
3. Put the CD in the drive. If OpenGP500 finds exactly one disc or image, it reads it by
   itself; if it finds several, choose one; if none, type the path. If you have an image instead,
   type the path of the file (`.iso`, `.bin`, `.img` or `.cue`) in the box, or put the image in the
   `CD` folder next to OpenGP500 and it is offered for you. You can also type the folder with the
   contents of the CD.
4. It shows how much space it needs (about 420 MB) and where it will put the game:
   `%USERPROFILE%\AppData\LocalLow\OpenGP500\Game` (or `Game-2`, `Game-3`... if that
   name is already taken). Press "Install". You see the progress and
   you can cancel; nothing is left behind if you do. If the disc is damaged and stops
   answering, OpenGP500 gives up after a few seconds and the half-done temporary folder is
   removed the next time OpenGP500 starts.
5. When it ends, press "Continue" (or Esc). If you close the game before that, next time it
   offers "Use the existing installation" instead of copying again.
   The game starts as with any installed copy.

If some of the intro films can't be read (a scratched disc), the game says so and works
without them. OpenGP500 never runs anything from the disc, never writes to it and doesn't touch
the Windows registry (the only exception is the optional Discord links: if you allow them the game writes
`HKEY_CURRENT_USER\Software\Classes\opengp500`, see GUIDE.md; delete that key to remove them). To remove the installed game, delete that `Game` folder.

## Only have an image and an installed copy that lacks files?

If your installation of the original game is a minimal one, put an image of the CD in the `CD`
folder next to OpenGP500 and start again. OpenGP500 copies what it needs from the image once,
into its own folder.

OpenGP500 never changes your copy of the game.

## Known problems

- Some installations of the original game can't be used fully yet. If yours is one of
  them, the game tells you what won't work: saved games, Continue, the ghost lap and, on
  a new installation, racing. Menus, options and circuits still work. I want to support
  more editions of the game in the next versions.
- If you see "Failed to initialize IL2CPP", the extraction is incomplete: extract the whole
  zip again into an empty folder.

## Uninstall

Delete the OpenGP500 folder. Your game isn't touched.

Your settings, ghosts and calendars are in `%USERPROFILE%\AppData\LocalLow\OpenGP500\`.
Delete that folder too if you want everything gone. If you shared laps online, use
DELETE MY DATA in the WORLD RECORDS screen first (it also removes the laps kept unsent on your PC).
