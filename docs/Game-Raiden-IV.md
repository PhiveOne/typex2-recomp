# Raiden IV

![Raiden IV, running in taitox2-recomp](images/raiden4.jpg)

| | |
|---|---|
| Board | Type X (2007, MOSS) |
| `games/` id | `raiden4` |
| Status | **Playable** on Windows: opening movie, attract mode, difficulty and weapon select, stages, continue |
| Executable | `game.exe` (data in `rom/`) |
| Tested SHA-256 | `7ba5236d67cefca46a7774aa0233f10b7bb15b027b62eaf5aac8e1c6e0a0b0ea` (`game.exe`) |
| Resolutions | 640×480 on a monitor on its side (480×640) |

## Controls

Buttons 1 to 3 are S, D and F on the keyboard; A, B and X on the controller.

## What it needed

- **"I/O ERROR".** The game's JVS library resets the bus and sleeps a second
  while the game counts down 60 frames. The emulated board is ready at once, so
  that sleep is cut to 20 ms.
- **White screens.** Its sprites are pre-transformed, with a depth far outside
  0..1. Direct3D 9 clamps it; here every sprite was clipped.
- **A hang when a coin went in.** The game stops its music thread with a posted
  message, which was dropped.
- **Vertex shaders:** `expp` in vs_1_x, with which the shaders pick a matrix.
  Without it there was no ground and there were no large ships.
- **State blocks, DirectInput 7, memory files** and text drawn through GDI.
- **Movies:** MPEG-1 through DirectShow.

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

- Save states do not work while a movie plays.
