# Otomedius

![Otomedius, running in taitox2-recomp](images/otomedius.jpg)

| | |
|---|---|
| Board | Konami PC hardware, not a Type X (2007, Konami) |
| `games/` id | `otomedius` |
| Status | **Playable** on Windows: opening, attract loop, mode, character and stage select, play, the test menu |
| Executable | `otomedius.exe` (its `d3dx9_32.dll` is recompiled with it) |
| Tested SHA-256 | `fe01223fb4d4ba8fa0a7dbce2f7a6a1a291dd2476a9e7bd75a3ecff137bb0414` (`otomedius.exe`) |
| Resolutions | 1280×1024 |

## Controls

| | Power up | Shoot | Burst |
|---|---|---|---|
| Keyboard | S | D | F |
| Controller | A | B | X |

The menus are for a touch panel: click them with the left mouse button.

## What it needed

- **Konami's I/O libraries:** credits, buttons, the touch panel and an always
  empty card reader.
- **Touch panel:** the left mouse button.
- **First start.** With no saves the game stopped at "Backup file error". It now
  makes its settings, with the online service off, and goes on.
- **WMV movie** through Windows Media Foundation.
- **Fonts** the game adds from memory.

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

- Offline only: no card, saved progress, rankings or versus modes. The red
  banner in the attract loop is the game's own.
- The test menu's COIN MECH light stays off while Coin is held; coins count.
- Save states do not work while a movie plays.
- Not reached in tests yet: the stages after the first, a game over.
