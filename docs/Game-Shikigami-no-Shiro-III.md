# Shikigami no Shiro III

![Shikigami no Shiro III, running in taitox2-recomp](images/shikigami3.jpg)

| | |
|---|---|
| Board | Type X (2006, Alfa System / Skonec) |
| `games/` id | `shikigami3` |
| Status | **Playable** on Windows: title, attract demo, menus and stages |
| Executable | `Game.exe` (data in `Data/Root/`) |
| Tested SHA-256 | `e7404f84f015942adb0fa76cf55c902993cec98a7ff91883cc06e1924b4384a3` (`Game.exe`) |
| Resolutions | 640×480 on a monitor on its side (480×640) |

## Controls

Buttons 1 to 3 are S, D and F on the keyboard; A, B and X on the controller.

## What it needed

- **Direct3D 8**, and the picture turned a quarter for the vertical monitor.
- **Ogg Vorbis music.** The game plays it through its own `vorbisfile.dll`. The
  runtime answers the six calls it uses with stb_vorbis, and save states keep
  the position in the music.
- **Loading a state** saved on the title screen could crash; fixed.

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

- Rare: a crash in the game's music thread, seen once in about 40 unattended
  runs and not reproduced.
- Rare: "I/O ERROR" and a crash on OpenGL with several ports running at the same
  time.
