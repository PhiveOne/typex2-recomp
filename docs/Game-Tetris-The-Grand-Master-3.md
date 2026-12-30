# Tetris The Grand Master 3: Terror Instinct

![Tetris The Grand Master 3: Terror Instinct, running in taitox2-recomp](images/tgm3.jpg)

| | |
|---|---|
| Board | Type X (2005, Arika) |
| `games/` id | `tgm3` |
| Status | **Playable** on Windows: all four modes, a second player joining, player names and records, the test menu |
| Executable | `game.exe` (Ver. 2.01J) |
| Tested SHA-256 | `c22fda14dedef6bb570843e7db52c14d7410f40c258a263920fedf68bfe76882` (`game.exe`) |
| Resolutions | 640×448 |

## Controls

| | Rotate left | Rotate right | Rotate left | Hold |
|---|---|---|---|---|
| Keyboard | S | D | F | E |
| Controller | A | B | X | Y |

Left and right choose letters in the name entry.

## What it needed

- **OpenGL.** The first game here that draws with OpenGL 1.x. `opengl32.c`
  does what this game uses on the runtime's own renderer, so it runs on Vulkan
  too, at twice the cabinet's resolution and with save states.
- **One coin counted as two.** The game resumes its I/O thread once a frame and
  could read a report twice; on the cabinet's one processor the thread always
  ran first. `ResumeThread` waits for it in this game.
- **Picture shape:** 448 of a 4:3 monitor's 480 lines, so it is not stretched
  to 4:3.

## Extras

Features not normally available in the arcade game, added by the Windows port.

**In every Windows port**, in the Esc menu:
- **SYSTEM:** save states, nine slots with a picture of each (F7). They load
  until the game is closed, on the screen they were saved on. Also rewind (F8;
  off by default).
- **CHEATS:** cheats from `.cht` files.
- **CONTROLS:** rebindable keys and controllers, and rapid fire.
- **GRAPHICS:** display shaders: sharp, CRT, smooth, LCD and monochrome (Vulkan
  only).
- Fast forward: hold Tab.

## Known issues

- The name "AAA" is not accepted for a new player; taken for the game's own
  rule.
- Not reached in tests yet: the later levels, the Shirase and Master endings, a
  versus match.
