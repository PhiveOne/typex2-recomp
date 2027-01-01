# Battle Gear 4 Tuned

![Battle Gear 4 Tuned, running in taitox2-recomp](images/bg4.jpg)

| | |
|---|---|
| Board | Type X+ (2006, Taito) |
| `games/` id | `bg4` |
| Status | **Playable** on Windows: whole races, automatic and manual, the test menu, and races between two linked PCs |
| Executable | `game.exe` (V2.08 JPN-P) |
| Tested SHA-256 | `3b8fccffddc019eaa3b7578c2fbe49154634ba6569d6b09732ec78ef3bfe78ab` (`game.exe`) |
| Resolutions | 1360×768 (the wide cabinet); 800×600 (the 4:3 cabinet) |

## Controls

A driving cabinet, for one player.

| | Keyboard | Controller |
|---|---|---|
| Steer | Left, Right | Left stick or D-pad |
| Gas / brake | Up / Down | RT / LT |
| Shift up / down | S / A | RB / LB |
| Clutch / side brake | C / Space | X / A |
| View / overtake / hazard lights | V / D / H | Y / B / left stick click |

With manual shift, shifting up and down goes through the six gears and works
the clutch for you. In the test menu shift up and down move the cursor and
Start decides.

## What it needed

The first driving game here.
- **Two cabinets.** The game takes the type from the number of I/O boards: one
  is the 4:3 cabinet, two the wide one. The port is the wide one; `X2_HD=0`
  chooses the other.
- **The wheel** is a board of its own on COM1; the pedals are analog channels of
  the JVS board.
- **First start.** The game asks for its pedals to be calibrated. The port does
  that by itself and starts the game again.
- **Speed:** the game's own frame limiter fought the display's; it is skipped.
- **Sound:** stereo is played as two mono buffers, each with a speaker in its
  format, which the mixer now follows.
- **OpenGL stencil.** The reference value is clamped there where Direct3D keeps
  its low 8 bits, and the course map was never drawn.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.

| Extra | What it does |
|---|---|
| **Courses** | Standard: the 12 courses the game opens by itself. All: all 24. The other 12 were opened by Taito's server, now gone |
| **Special cars** | Tuned versions of seven cars, which no menu of the game offers: RX-7 (FD3S), Lancer Evolution IX GSR, Fairlady Z, Skyline GT-R (R33 and R34), Impreza spec C (GDB) and Altezza. On 2 gives the Fairlady Z its second version |
| **Free play** | Start without coins |
| **Link play** | Two PCs with the same game on the same network play against each other, as linked cabinets did. Choose Master on one and Slave on the other, then Reset game on both. Save states, rewind, fast forward and cheats are off while it is on |

Choose a special car like any other: the menus show the standard car, the race
has the tuned one. Linked races always use the standard cars. For a linked race,
start on both PCs at about the same time, and choose Race Mode and the same
course on both.

**In every Windows port**, on the other pages of the Esc menu:
- **SYSTEM:** save states, nine slots with a picture of each (F7). They load
  until the game is closed, on the screen they were saved on. Also rewind (F8;
  off by default).
- **CHEATS:** cheats from `.cht` files.
- **CONTROLS:** rebindable keys and controllers, and rapid fire.
- **GRAPHICS:** display shaders: sharp, CRT, smooth, LCD and monochrome (Vulkan
  only).
- Fast forward: hold Tab.

## Known issues

- No settings for racing wheels, and no force feedback.
- No entry key and no online service, so no saved player data or cars.
- When the other PC leaves a linked race the game shows "LAN CUT ERROR" and
  closes.
- `attract_demo.wmv`, which the program names, is not in the copy tested.
