# Battle Fantasia

![Battle Fantasia, running in taitox2-recomp](images/bfantasia.jpg)

| | |
|---|---|
| Board | Type X2 (2007, Arc System Works) |
| `games/` id | `bfantasia` |
| Status | **Playable** on Windows: opening movie, test menu, character select, fights, a second player joining |
| Executable | `game.exe` (Ver. 2.05, in Japanese; its `d3dx9_27.dll` is recompiled with it) |
| Tested SHA-256 | `184aad6037d3c7803b645cb17186ce922d575e56866571b24b16f2c7adaae00c` (`game.exe`) |
| Resolutions | 1280×768 |

## Controls

Five buttons, A B C D and G. On the cabinet they are buttons 1 (A), 4 (B),
2 (C), 5 (D) and 3 (G), wired as in the KOF games.

| | A | B | C | D | G |
|---|---|---|---|---|---|
| Keyboard | S | D | F | E | R |
| Controller | X | A | Y | B | RB |

EXIT (RESET) in the test menu closes the port: start it again.

## What it needed

- **D3DX as a DLL of the game's own.** It compiles its HLSL effects when it
  starts, so `d3dx9_27.dll` is linked into the image and recompiled too.
- **Pre-transformed vertices bypass a vertex shader** that is set. Without it
  the logos, the menus and the life bars were missing.
- **Relative addressing in vs_1_x** reads `a0.x`. It read `a0.w`, so the
  characters' ink outlines stood beside them in the rest pose.
- **Wave volume.** The game sets it to 50 % at start, and all its sounds are
  recorded at full scale: the mixer follows that setting.
- **Save states across stages.** A stage change releases and makes about 2000
  Direct3D objects; those an earlier state needs are kept.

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
- Not reached in tests yet: the later stages, the last boss, the endings.
