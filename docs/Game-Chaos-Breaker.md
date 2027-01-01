# Chaos Breaker

![Chaos Breaker, running in typex2-recomp](images/chaosbreaker-title.jpg)

| | |
|---|---|
| Board | Type X (Taito, 2004; this build: version 2.02A, 2004/12/07) |
| `games/` id | `chaosbreaker` |
| Status | **Playable** on macOS and in the Android app: attract mode, coin / start, How to Play, character and order select, fights, the test menu. Fights run at 60 fps on the test tablet (about 2.5 ms of game work a frame); RetroArch not tested yet. **Playable** on Windows. |
| Executable | `game.exe` (the `dinput8.dll` and `Detoured.dll` some dumps carry are ignored) |
| Tested SHA-256 | `9623289839f6a558fa3c8d904107600da7c4440867065c99e24bbb9db51194b1` (`game.exe`, Windows port) |
| Resolutions | 640×480 |

## Controls

Four buttons, A B C D (weak, medium and strong attack, blow), on cabinet
SHOT1-4 in a row: the same panel as BlazBlue, so pads get BlazBlue's layout and
`X2_PAD` uses the button numbers 1-4. Helper attacks are A+B and B+C, items C+D.
The test menu opens with the test switch (F2, or hold Select).
[Controls](Controls.md).

## What it needed

Very little: the first game from Taito's own engine, and the oldest one here.

- **Direct3D 8**, as KOF Maximum Impact Regulation A: the D3D8 interfaces run
  over the D3D9 ones.
- **JVS on COM2**: a SEGA-type I/O board, as the other Type X games.
- **Two Win32 calls:** `SystemParametersInfoA` (the desktop work area) and
  `SearchPathA` (finding its own files).
- **DirectMusic for the music.** The background music is 38 MIDI files
  (`sound/midi`), played through DirectMusic's performance, loader and
  segments; Windows synthesizes them with its GS sound set (`gm.dls`), which
  can't be redistributed. `hle/dmusic.c` plays them with TinySoundFont and
  GeneralUser GS, a free General MIDI SoundFont embedded in the game's build
  (32 MB), so the instruments sound close to the cabinet's but not the same.
  The game rebuilds DirectMusic for every track change, sets a master volume
  and fades it. Until this was added the game had no music at all.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.

| Extra | What it does |
|---|---|
| **Language** | Japanese or English, with the overseas versions of some fighters |

**In every Windows port**, on the other pages of the Esc menu:
- **SYSTEM:** save states, nine slots with a picture of each (F7). They load
  until the game is closed, on the screen they were saved on. Also rewind (F8;
  off by default).
- **CHEATS:** cheats from `.cht` files.
- **CONTROLS:** rebindable keys and controllers, and rapid fire.
- **GRAPHICS:** display shaders: sharp, CRT, smooth, LCD and monochrome (Vulkan
  only).
- Fast forward: hold Tab.

## Known issues

- The music's instruments can differ from the cabinet's: they come from a free
  SoundFont.
- Windows: after loading a save state the music goes on where it was, but notes
  held at that moment stay silent until the next ones.
