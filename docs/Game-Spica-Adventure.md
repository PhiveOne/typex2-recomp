# Spica Adventure

![Spica Adventure, running in taitox2-recomp](images/spica.jpg)

| | |
|---|---|
| Board | Type X (2005, Taito) |
| `games/` id | `spica` |
| Status | **Playable** on Windows: title, attract loop, area select, how to play, stages, the test menu |
| Executable | `game.exe` (Version 2.03JPN) |
| Tested SHA-256 | `2bea195f50d4f54d65a3bc84bbb3c602aa1e5367ff308daa06969f2175d1f741` (`game.exe`) |
| Resolutions | 640×480 |

## Controls

Two buttons, for one player: S and D on the keyboard, A and B on the controller.

## What it needed

- **DirectX check.** The game tells the version by which DLLs load, and stopped
  with "Installed DirectX version smaller than ver8.1".
- **"NOW LOADING" for ever**, about one start in seven: the game's saved-data
  thread has no lock, and a request could be overwritten. Five byte patches in
  `lift.rs` put its steps in a safe order; 40 starts of 40 got past loading.
- **Rendered at 640×480**, not twice that: the linear filter read past the edges
  of the tiles and left dark lines in the sky and along the sprites.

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

- Loud moments pass full scale in the sound mix and are clipped.
- Not reached in tests yet: the later stages, the bosses, the ending.
