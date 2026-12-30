# Suggoi! Arcana Heart 2

![Suggoi! Arcana Heart 2, running in taitox2-recomp](images/arcana2s.jpg)

| | |
|---|---|
| Board | eX-BOARD, not a Type X (2009, Examu) |
| `games/` id | `arcana2s` |
| Status | **Playable** on Windows: opening movie, attract loop, test menu, story and versus fights |
| Executable | `AH25.exe` (Ver. 2.6, in Japanese; data in `flashrom/`) |
| Tested SHA-256 | `26fcbc424df61ea3af65a79b9112ca865779090810cd7d792da80507de46da89` (`AH25.exe`) |
| Resolutions | 640×480 |

## Controls

Same buttons and default layout as [Arcana Heart 2](Game-Arcana-Heart-2.md),
and the same test menu.

## What it needed

The 2009 update of Arcana Heart 2, on what that game added: Direct3D 7, the I/O
board and the movie decoder. What differs:
- **Sound:** no DirectMusic. Music and effects come out of
  `flashrom/snd/bgm.pk3` and `se.pk3` and play as DirectSound buffers at
  22050 Hz, their own rate.
- **Loading:** it starts in seconds, so it has no Fast start.
- `SetSystemTime` (the test menu's clock setting) does nothing: the PC's clock
  is not the game's to set.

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

- Save states are large, about 520 MB in a fight.
- Not reached in tests yet: the later matches, the bosses, the endings,
  training mode.
