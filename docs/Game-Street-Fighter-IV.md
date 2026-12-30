# Street Fighter IV

![Street Fighter IV, running in taitox2-recomp](images/sf4.jpg)

| | |
|---|---|
| Board | Type X2 (2008, Capcom) |
| `games/` id | `sf4` |
| Status | **Playable** on Windows: opening, attract loop, Arcade mode, the test menu, and matches between two linked PCs |
| Executable | `launcher.exe` (Ver. 1.0, the first version) |
| Tested SHA-256 | `4a8d7b80bf1b5888b4970546cf8e7e0fcc16ded2b798071112ccfbe331d30557` (`launcher.exe`) |
| Resolutions | 1280×720 |

## Controls

Six buttons, three punches over three kicks, light to hard.

| | Punches | Kicks | All punches | All kicks |
|---|---|---|---|---|
| Keyboard | S D F | E R T | W | Q |
| Controller | X Y RB | A B RT | LB | LT |

Each cabinet had one panel, so player 2's controls do nothing.

## What it needed

- **Opening movie.** The game takes the decoder out of the DirectShow graph and
  puts a sample grabber behind the splitter; the frames now reach it.
- **Black screen after the last fight.** The endings check that the movie's pins
  connect, and wait until it is paused. Both now answer as DirectShow does.
- **OpenGL glow.** A second render target that the pixel shader does not write
  keeps its contents. It got the sky and the lights, and washed the fights out.
- No patches: its main loop has no frame limiter of its own, unlike
  [its sequel's](Game-SSF4-AE.md).

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **GAME**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Voices** | Japanese or English, apart from the text: also the announcer. The game's own are Japanese, also with English text |
| **Language** | Japanese or English |
| **Free play** | Start without coins |
| **Link play** | Two PCs with the same game on the same network play against each other, as linked cabinets did. Choose Master on one and Slave on the other, then Reset game on both. Save states, rewind, fast forward and cheats are off while it is on |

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

- Save states do not work while a movie plays, or while two PCs are linked.
- No cards and no online rankings; the local ones are kept.
- Not reached in tests yet: most characters and stages, the Beginner and Trial
  modes. Three of the 17 ending movies were checked.
