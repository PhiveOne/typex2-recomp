# Raiden III

![Raiden III, running in taitox2-recomp](images/raiden3.jpg)

| | |
|---|---|
| Board | Type X (2005, MOSS) |
| `games/` id | `raiden3` |
| Status | **Playable** on Windows: attract mode with its movie, ship select and stages |
| Executable | `game.exe` (data in `data/`) |
| Tested SHA-256 | `9c69f043d4db4c17c58aa8005037e88f91be6574acb9fe89c3e37061cb83d533` (`game.exe`) |
| Resolutions | 640×480 on a monitor on its side (480×640) |

## Controls

| | Fire | Bomb |
|---|---|---|
| Keyboard | S | D |
| Controller | A | B |

## What it needed

The first game of the Windows ports.
- **Vertical games.** The picture is turned a quarter and the window opens 3:4;
  screenshots are saved upright.
- **A texture stage without a texture** passes the previous stage's colour
  through, as on Windows. It was sampled as black, and so was the whole attract
  mode.
- **Movies:** uncompressed AVI through DirectShow's multimedia streams.
- **Lighting and fog:** the game lights its 3D models and has a yellow fog; both
  are drawn as Direct3D does.
- **Recompiler:** `pcmpeqw`, `pcmpgtd` and `packsswb`, in D3DX's MMX and SSE2
  code.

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
