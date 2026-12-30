# Trouble Witches AC

![Trouble Witches AC, running in taitox2-recomp](images/twitches.jpg)

| | |
|---|---|
| Board | Type X (2009, Studio SiestA / Adventure Planning Service) |
| `games/` id | `twitches` |
| Status | **Playable** on Windows: attract loop, character select, play, the shop, a second player joining, continue, the test menu |
| Executable | `game.exe` (Ver 1.00J; `Rainlily.dll` and `SeleneSSE.dll` are recompiled with it) |
| Tested SHA-256 | `7fffddd99c69f839c52583250a3d5785e91e27482f2cdca35cfa2eddc5100cc8` (`game.exe`) |
| Resolutions | 640×480 |

## Controls

Three buttons: S, D and F on the keyboard; A, B and X on the controller.

## What it needed

- **An engine in DLLs.** `game.exe` imports no Direct3D itself: its engine is two
  DLLs beside it. The recompiler gained `--dll`, which links a game's own DLLs
  into the image and recompiles them with it.
- **Coins:** the game reads the first coin chute only, so both players' Coin go
  there.
- Some small Windows calls, for the Selene library.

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

- Selene's fibers have no implementation. The game has not been seen to use
  them.
- Not reached in tests yet: the stages after the first.
