# Arcana Heart 2

![Arcana Heart 2, running in taitox2-recomp](images/arcana2.jpg)

| | |
|---|---|
| Board | eX-BOARD, not a Type X (2008, Examu) |
| `games/` id | `arcana2` |
| Status | **Playable** on Windows: opening movie, attract loop, test menu, story, arcade and versus fights |
| Executable | `AH2.exe` (Ver. 2.1, in Japanese) |
| Tested SHA-256 | `b7157884484f21dd9d7c988fc4593f75b28cf3d5813f511282adabf3f15ff6d4` (`AH2.exe`) |
| Resolutions | 640×480 |

## Controls

Five buttons, A B C D E: weak, medium and strong attack, homing and arcana.

| | A | B | C | D | E |
|---|---|---|---|---|---|
| Keyboard | S | D | F | E | R |
| Controller | X | Y | B | A | RB |

"Exit to save changings" in the test menu restarts the board, which closes the
port: start it again.

## What it needed

The first game here that is not from a Type X: the eX-BOARD is a Windows PC
with an I/O board of its own.
- **Direct3D 7:** DirectDraw 7 surfaces with colour keys, drawn with the
  fixed-function shaders the Direct3D 8 and 9 games use.
- **The I/O board** on COM1: switches, coins and 4 KB of backup memory for the
  settings and records.
- **DirectMusic with WAVE files** for the music, looped whole.
- **The opening movie:** AVIFile with a Microsoft Video 1 decoder.
- **Sound effects at their own rate.** The primary buffer's `GetFrequency`
  answered 44100 where DirectSound refuses, and the 16 kHz effects played 2.76
  times too fast.
- **Fast start.** The game loads its 2154 sounds one a frame, about 40 seconds
  on the board and about 5 here. Esc menu, Game options > Fast start turns that off for
  the board's own pace.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it.

| Extra | What it does |
|---|---|
| **Fast start** | The sounds load in about 5 seconds instead of the board's 40. On by default |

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

- The opening movie's picture ends about 0.7 s ahead of its music: the game
  steps it every 33 ms, not 33.3.
- Save states are large, about 445 MB in a fight.
- Not reached in tests yet: the later matches, the bosses, the endings.
