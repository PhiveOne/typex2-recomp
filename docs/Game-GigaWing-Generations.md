# Giga Wing Generations

![Giga Wing Generations, running in taitox2-recomp](images/gigawingg.jpg)

| | |
|---|---|
| Board | Type X (2004, Takumi) |
| `games/` id | `gigawingg` |
| Status | **Playable** on Windows: attract movie, stage select and play |
| Executable | `game.exe` |
| Tested SHA-256 | `b24c41a16293230e815e05f3f2cc15fd1940074cc8023144c5143aaad37cfedc` (`game.exe`) |
| Resolutions | 640×480 on a monitor on its side (480×640) |

## Controls

Buttons 1 to 3 are S, D and F on the keyboard; A, B and X on the controller.

## What it needed

- **Direct3D 8**, and the picture turned a quarter for the vertical monitor.
- **A 16-bit display mode.** The game looks for one, and without it asked for a
  32767×32767 back buffer.
- **Bullets that could not be seen.** The game makes a vertex buffer for each
  batch of sprites, draws and releases it. Direct3D keeps a buffer that is still
  bound alive; here the next one got the same address and the batch drew
  nothing. The device now holds a reference.
- **MPEG-1 movies** through DirectShow.
- Window properties, window timers and some twenty small Windows calls.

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
