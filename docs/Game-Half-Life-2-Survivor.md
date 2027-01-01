# Half-Life 2 Survivor

![Half-Life 2 Survivor, running in taitox2-recomp](images/hl2survivor-title.jpg)

| | |
|---|---|
| Board | Type X2 (2007, Taito / Valve) |
| `games/` id | `hl2survivor` |
| Status | **Playable** on Windows: story, missions and battles against the CPU |
| Executable | `hl2.exe` (Ver. 2.0, in Japanese); the engine is in 31 DLLs |
| Tested SHA-256 | `9c5e23f43d59649fb9f1ba1e803e04cfb67348ec1199fdc0d84dac8762746c85` (`hl2.exe`) |
| Resolutions | 1360×768 |

## Controls

The cabinet has two sticks with triggers, two pedals and a weapon wheel. The
Windows port plays like a PC shooter instead, for one player: the mouse aims.

| | Keyboard and mouse | Controller |
|---|---|---|
| Move | W A S D | Left stick |
| Aim | Mouse, or the arrow keys | Right stick |
| Fire / second attack | Left / right mouse button, or F / G | RT / LT |
| Next / previous weapon | Mouse wheel, or R / Q | RB / LB |
| Jump / crouch | Space / C | A / B |
| Action | E, or the middle mouse button | X |

The game's menus are for the sticks: move with W A S D, and Fire chooses. Press
Start at the card question. In a level the game holds the mouse pointer; Esc
(the menu) or another window gives it back.

### Mouse aiming

Added by the port: the cabinet only has sticks, which turn the view at a limited
speed. With the mouse the sight goes straight to where you point, and it takes
the zoom of the weapon in hand into account.

- **Mouse sensitivity** is in the Esc menu under **CONTROLS**: 10% to 500%, 200%
  at first. At 100% the sight goes exactly where the mouse points; more turns
  further, less aims finer.
- **Mouse buttons** can be bound to any control, in **CONTROLS > Buttons**. This
  works in every Windows port.

### Driving the airboat and the buggy

On the cabinet the gun stick both aims and steers, and the instructions the
game shows before the airboat ride still say so. In the port they are separate,
like tank controls:

- **W A S D or the left stick** go, turn and reverse.
- **The mouse** only aims, all the way round. The right stick aims too, up to
  37.5 degrees to each side, as on the cabinet.

## What it needed

The first game here on Valve's Source engine.
- **31 DLLs** are recompiled and linked with the program, which itself only
  starts them. The engine's threads run in parallel, so its locked instructions
  became atomic operations.
- **The I/O board** is replaced at `xioman.dll`: two sticks, triggers, pedals
  and the weapon wheel.
- **Stick calibration.** A cabinet's sticks are calibrated with a program of
  their own. Without that the game kept a range of only 512 positions, and the
  view in the airboat moved in visible steps. The port sets the full range.
- **Sound effects** come from the engine's own mixer, which loads `dsound.dll`
  by name; the music is MP3 files.
- **Movies** with 96 kHz sound lost part of it, so their voices ran too fast.

## Extras

Features not normally available in the arcade game, added by the Windows port.

**Mouse aiming**, its **sensitivity** and the **separate driving controls** are
described under [Controls](#controls).

The rest is in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Battle class** | Your weapons in Battle: as chosen (3 or 5), 6, 7 or 8. The higher classes took a player's card |
| **Infinite ammunition** | Off, On |
| **Invincible** | Off, On |
| **Stop the clock** | Off, On: the story's time limit does not run down. Missions and battles keep theirs |
| **Free play** | Start without coins |
| **Coins to start** | 1 to 5, with free play off |
| **Credits for the coins** | 1 to 5: how many credits those coins buy |
| **Coins to continue** | 1 to 5, with free play off |
| **Time to choose** | 30, 60, 90, 99 seconds, in the menus |
| **Music volume** | Off, 50% to 400%. The game plays its music very quietly |
| **Attract sound** | Off, On: sound while nobody plays |

All chapters, missions and difficulties are open from the start, so there is
nothing to unlock there.

**In every Windows port**, on the other pages of the Esc menu:
- **SYSTEM:** save states, nine slots with a picture of each (F7). They load
  until the game is closed, on the screen they were saved on. Also rewind (F8;
  off by default).
- **CHEATS:** cheats from `.cht` files.
- **CONTROLS:** rebindable keys, mouse buttons and controllers, and rapid fire.
- **GRAPHICS:** display shaders: sharp, CRT, smooth, LCD and monochrome (Vulkan
  only).
- Fast forward: hold Tab.

## Known issues

- No network: no battles between cabinets, rankings or news, and no player's
  card.
- No save states during the movies.
- The Test key does nothing: the cabinet's test menu is a program of its own.
  Its settings are under **Game options** instead.
- Not checked yet: a story chapter played to its end, the later chapters, and
  driving the buggy.
