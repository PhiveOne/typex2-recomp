# Arcana Heart 3

![Arcana Heart 3, running in taitox2-recomp](images/arcana3.jpg)

| | |
|---|---|
| Board | eX-BOARD, not a Type X (2010, Examu) |
| `games/` id | `arcana3` |
| Status | **Playable** on Windows: opening movie, test menu, character and arcana select, story and versus fights |
| Executable | `AH30.exe` (Ver. 3.01, in Japanese) |
| Tested SHA-256 | `ae77509ca9122a9049ba64092334d5555999fce31b0f7af74a26df68c0b76b2f` (`AH30.exe`) |
| Resolutions | 640×480 |

## Controls

Same buttons and default layout as [Arcana Heart 2](Game-Arcana-Heart-2.md).
"Exit to save changings" in its test menu closes the port in the same way.

## What it needed

- **XACT 3.0 sound:** 4028 MS-ADPCM effects, decoded as they play, and 36 music
  tracks through `CreateStreamingWaveBank`.
- **`SuspendThread` on another thread.** A helper thread polls the I/O board
  during loads and is suspended otherwise. It was never stopped, so two threads
  ran the same unlocked function: a crash in about one run in seven, and lost
  button presses. It is suspended now, and the function takes a lock.
- **DXT1 textures refilled with transparent texels.** The game fills the same
  192 background tiles for every stage; the open parts of a tile that was
  opaque in the first stage were black. Such a texture now moves to RGBA8.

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

- Pauses of up to 0.3 s at screen changes, where the game waits for its own
  loader.
- Not reached in tests yet: the last matches of story mode, the endings.
