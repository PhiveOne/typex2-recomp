# KOF Sky Stage

![KOF Sky Stage, running in taitox2-recomp](images/kofskyst.jpg)

| | |
|---|---|
| Board | Type X (2010, MOSS / SNK Playmore) |
| `games/` id | `kofskyst` |
| Status | **Playable** on Windows: all six characters, two players together and against each other, continue, the test menu |
| Executable | `game.exe` (Ver. 1.00J, in Japanese; data in `rom/`) |
| Tested SHA-256 | `52b31812e28081cbe41583ab339095cb37b326b30c25ef9931cb804c46d16d51` (`game.exe`) |
| Resolutions | 640×480 on a monitor on its side (480×640) |

## Controls

| | Shoot | Special move | Bomb |
|---|---|---|---|
| Keyboard | S | D | F |
| Controller | A | B | X |

Hold shoot for automatic fire. Hold the special move to choose its level, then
let go. Start during a stage is a taunt: it uses up the power gauge and turns
the scenery red.

## What it needed

Very little: it is [Raiden IV](Game-Raiden-IV.md)'s engine, and it ran at once.
- The picture is turned a quarter for the vertical monitor.
- Its three buttons have names of their own, not the KOF fighting games' four.
- Screenshots of vertical games are upright on Vulkan too.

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

- Saving a state pauses the game for about 0.1 s.
- Not reached in tests yet: stage 3 and later, the endings, name entry.
