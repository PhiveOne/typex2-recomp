# Dariusburst: Another Chronicle EX

![Dariusburst: Another Chronicle EX, running in taitox2-recomp](images/dariusburst.jpg)

| | |
|---|---|
| Board | Type X2 (2011, Taito) |
| `games/` id | `dariusburst` |
| Status | **Playable** on Windows: attract loop, Original mode with one to four players, continue, the test menu |
| Executable | `game.exe` (v1.16 ENG, 2014; its `FIO.dll` is recompiled with it) |
| Tested SHA-256 | `ffb0813fa9758a92f53f75eafd248c7adef48aa91f3f7a8674418b24a6349200` (`game.exe`) |
| Resolutions | 2720×768 (two 1360×768 screens side by side) |

## Controls

| | Shoot | Burst | Turn round |
|---|---|---|---|
| Keyboard | S | D | F |
| Controller | A | B | X |

A credit is two coins. Players 3 and 4 play on the third and fourth controller.

## What it needed

- **The right screen** is upside down on the cabinet, which shows it in a
  mirror. The recompiler leaves it upright.
- **Four players:** the panel has two on each I/O node.
- **HLSL that returns a structure:** structures become plain variables in the
  shader translation.
- **The volume knob** reads fully up; at 0 the game is silent.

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

- The English is partial: mode descriptions, how-to-play and the test menu are
  in Japanese.
- A white square on the how-to-play panels comes from the English data of the
  copy tested, not from the port.
- Late frames where a scene loads, up to 0.3 s.
- No network, so no online rankings or events.
- Not reached in tests yet: a boss, the ending, and the Original EX, Chronicle
  and Event modes.
