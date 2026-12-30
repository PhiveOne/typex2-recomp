# Deathsmiles II

![Deathsmiles II, running in taitox2-recomp](images/dsmiles2.jpg)

| | |
|---|---|
| Board | PC hardware with Cave's own I/O board, not a Type X (2009, Cave) |
| `games/` id | `dsmiles2` |
| Status | **Playable** on Windows: attract loop, test menu, all four characters, one and two players |
| Executable | `cvgame.exe` (master version 4.00; its `D3DX9_37.dll` is recompiled with it) |
| Tested SHA-256 | `c58fa3a38eae82263899d96a049fa820acd71d96c6df8ca657212a8fdd258529` (`cvgame.exe`) |
| Resolutions | 640×480, drawn at 1280×960 |

## Controls

| | Shoot left | Shoot right | Bomb |
|---|---|---|---|
| Keyboard | S | D | F |
| Controller | A | B | X |

Hold Test for about two seconds for the test menu.

## What it needed

- **Cave's I/O board** on COM3: a report of the switches for each player, the
  coin count and the test switch.
- **XAudio2 2.0:** voices, buffer queues, loops, volumes and callbacks.
- **Black picture.** The game gives `Lock` the size of its batches in vertices,
  not bytes; Windows ignores the size of a discarding lock.
- **State blocks.** D3DX calls `BeginStateBlock` while one is being recorded.
  Direct3D refuses; here it was granted, and the attract mode drew for ever.
- **A minute of "Now Loading".** The game looks for a USB stick 30 times, two
  seconds apart. It looks once now.
- **Models with bones:** the vertex format with four weights and four bone
  numbers, and shader constants read through an index. Without them the models
  had spikes.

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

- Not reached in tests yet: the later stages, their bosses, name entry.
