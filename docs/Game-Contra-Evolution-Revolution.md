# Contra: Evolution Revolution

![Contra: Evolution Revolution, running in taitox2-recomp](images/contra.jpg)

| | |
|---|---|
| Board | Konami PC hardware, not a Type X (2011, Konami) |
| `games/` id | `contra` |
| Status | **Playable** on Windows: attract loop, test menu, one and two players |
| Executable | `AMContra.exe` (the build sold in China, in Chinese; its `libavs-win32.dll` is recompiled with it) |
| Tested SHA-256 | `7524d74367c88ade657e8efee467959d586139b80e60a70d3502cf396db52e90` (`AMContra.exe`) |
| Resolutions | 640×480 |

## Controls

| | Shoot | Jump | Change weapon |
|---|---|---|---|
| Keyboard | S | D | F |
| Controller | A | B | X |

Start picks the character.

## What it needed

- **Switches.** This build reads a DirectInput keyboard, not its I/O panel, so
  the runtime makes one out of the cabinet's switches. The game reads it from
  two places and counted some presses twice; one of them is kept idle.
- **Frame pacing.** The game's limiter sleeps 16 whole ms from its last frame,
  against the display's 60 Hz: 197 late frames of 1796. It no longer waits, and
  26 are left, nearly all on the loading screen.
- **Clock check.** The game stopped at every start until someone set the
  cabinet's clock in the test menu; it goes on now.
- **Shaders:** a ps_1_x shader with a `nop` lost its output.
- **Chinese text:** GBK (code page 936).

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

- The test menu's COIN MECH light stays off: a coin reaches the game as a press
  of the service switch, and the bookkeeping counts it as that.
- Save states do not work during the ending movie.
- Not reached in tests yet: the first boss, the later stages, the ending.
