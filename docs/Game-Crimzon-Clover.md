# Crimzon Clover

![Crimzon Clover, running in taitox2-recomp](images/crimzon.jpg)

| | |
|---|---|
| Board | Type X2, NESiCAxLive (2013, Yotsubane / Adventure Planning Service) |
| `games/` id | `crimzon` |
| Status | **Playable** on Windows: attract loop, test menu, one and two players, game over and name entry |
| Executable | `game.exe` (for NESiCAxLive, ver 1.03) |
| Tested SHA-256 | `47c02fad36e6d7aa6429e2fde2105811620f10cb27e2ea1c194ea3374dde7989` (`game.exe`) |
| Resolutions | 640×480, with a vertical play field |

## Controls

| | Shoot | Lock on | Break |
|---|---|---|---|
| Keyboard | S | D | F |
| Controller | A | B | X |

Hold lock on, then let go. The game's key assignment screen can change them.
Leaving the test menu starts the game again, as on the cabinet; changes are
only saved there (EXIT, right, button 1).

## What it needed

The engine is DxLib 3.08.
- **`pushaw` and `popaw`** in the recompiler, for DxLib's assembly.
- **`ResumeThread`** read the suspend count before taking the lock, and the game
  hung while loading now and then.
- **Flat shading.** DxLib colours only the first vertex of each triangle, and
  everything faded to black across its quads.
- **Fonts:** the game's own `.otf` files, with the line metrics Windows' GDI
  gives. Without them the text was 19 times too large.
- **MP3** through Windows' own codec.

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

- Offline only: no online ranking or card saves. Local rankings and settings
  are kept.
- Not reached in tests yet: a boss, the later stages, the ending, and the Boost,
  Unlimited and Time Attack modes.
