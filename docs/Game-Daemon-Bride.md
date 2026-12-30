# Daemon Bride

![Daemon Bride, running in taitox2-recomp](images/dbride.jpg)

| | |
|---|---|
| Board | eX-BOARD, not a Type X (2009, Examu) |
| `games/` id | `dbride` |
| Status | **Playable** on Windows: opening movie, test menu, story mode, one and two players |
| Executable | `DB1.exe` (in Japanese) |
| Tested SHA-256 | `b5d800f9f94cef9895ea09daf7d6885987a3b120ec22e96bc41eda1f82642779` (`DB1.exe`) |
| Resolutions | 640×480 |

## Controls

Four buttons, A B C D, placed as in [Arcana Heart 2](Game-Arcana-Heart-2.md).

| | A | B | C | D |
|---|---|---|---|---|
| Keyboard | S | D | F | E |
| Controller | X | Y | B | A |

"Exit to save changings" in the test menu closes the port: start it again.

## What it needed

Little of its own: it runs on what the three Arcana Heart games added.
- **The opening movie was black.** Its texture is X1R5G5B5, stored as A1R5G5B5
  with the unused bit at 0, and the game's alpha test dropped every pixel. The
  bit is set now.
- **No sound effects.** XACT cue numbers are 16 bits, and the game leaves other
  data in the upper half of the argument; all 32 were read.
- **One thread at a time** in the function that reads the I/O board, as in
  [Arcana Heart 3](Game-Arcana-Heart-3.md).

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

- Save states are large, about 230 MB in a fight.
- Not reached in tests yet: the later stages, the boss, the endings.
