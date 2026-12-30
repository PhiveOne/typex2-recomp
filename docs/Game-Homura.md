# Homura

![Homura, running in taitox2-recomp](images/homura.jpg)

| | |
|---|---|
| Board | Type X (2005, Skonec) |
| `games/` id | `homura` |
| Status | **Playable** on Windows: tutorial, opening and stages |
| Executable | `game.exe` |
| Tested SHA-256 | `83f8bce73da3ce8a16987726fce18c94ae007361d1170b4c89927efc0bbeb9cd` (`game.exe`) |
| Resolutions | 640×480 on a monitor on its side (480×640) |

## Controls

Buttons 1 to 3 are S, D and F on the keyboard; A, B and X on the controller.

## What it needed

- **Direct3D 8**, and the picture turned a quarter for the vertical monitor.
- **Fixed-function lighting.** The models are lit by a directional light:
  point, spot and directional lights, ambient light and the material's colour
  sources are now computed as Direct3D does.
- **Fog.** The stages lie under linear fog, the orange haze of the game. It was
  not drawn, and the backgrounds looked flat.
- **Save states** are restored only into threads stopped in the same place;
  on Windows the check now uses the unwind tables. A load could crash before.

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

None open.
