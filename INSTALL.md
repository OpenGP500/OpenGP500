# Installing OpenGP500

## Before you start

- Windows, 64-bit.
- The original game installed on your PC. If yours is a minimal install, the CD (or an
  image of it) fills in the rest.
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

## Only have the CD?

Make an image of it (`.iso`, or `.cue` + `.bin`), put it in the `CD` folder next to
OpenGP500 and start again. OpenGP500 copies what it needs from the image once, into its
own folder.

You still need at least a minimal installation of the game. An image alone isn't
enough.

OpenGP500 never changes your copy of the game.

## Known problems

- Some installations of the original game can't be used fully yet. If yours is one of
  them, the game tells you what won't work: saved games, Continue, the ghost lap and, on
  a new installation, racing. Menus, options and circuits still work. I want to support
  more editions of the game in the next versions.
- A CD image alone isn't enough (see above).
- If you see "Failed to initialize IL2CPP", the extraction is incomplete: extract the whole
  zip again into an empty folder.

## Uninstall

Delete the OpenGP500 folder. Your game isn't touched.

Your settings, ghosts and calendars are in `%USERPROFILE%\AppData\LocalLow\OpenGP500\`.
Delete that folder too if you want everything gone. If you shared laps online, use
DELETE MY DATA in the WORLD RECORDS screen first (it also removes the laps kept unsent on your PC).
