# Super Street Fighter IV Arcade Edition

![Super Street Fighter IV Arcade Edition, running in typex2-recomp](images/ssf4ae-title.jpg)

| | |
|---|---|
| Board | Type X2 (2010, Capcom) |
| `games/` id | `ssf4ae` |
| Status | **Playable** on macOS. **Playable** in RetroArch on Android: 60 fps with Vulkan (GPU about 12 ms a frame in fights on the Galaxy Tab A11). The Android app isn't tested. **Playable** on Windows. |
| Executable | `game.exe` |
| Tested SHA-256 | `b708fe70576c1ac21a45b8bad266521fa6c26d6f90b16f63e4bfec54dde44f5e` (`launcher.exe`, Windows port) |
| Resolutions | 1280×720 (HD); 640×480 (SD, a 4:3 picture) |

## Controls

Six buttons:

| Cabinet button | Move |
|---|---|
| SHOT1 | LP |
| SHOT2 | MP |
| SHOT3 | HP |
| SHOT4 | LK |
| SHOT5 | MK |
| SHOT6 | HK |

Default pad layout:

| Pad buttons | Moves |
|---|---|
| Y X R1 | LP MP HP |
| B A R2 | LK MK HK |
| L1 | all three punches |
| L2 | all three kicks |

On an 8-button stick whose rows are L1 Y X R1 / L2 B A R2, the default layout
already fits (L1 / L2 all punches / kicks), as in RetroArch:

```
X2_PAD=l1=123,west=1,north=2,r1=3,l2=456,south=4,east=5,r2=6
```

## What it needed

- **Shaders.** D3D9 shader assembly (`gfx/d3dasm.c`), translated like
  bytecode.
- **Multiple render targets.** Without them the bloom was missing.
- **Network.** Winsock stubs report the network as down. This build is the
  "stand-alone" build, so link play is off.
- **Frame limiter.** The game spins on `QueryPerformanceCounter` until 1/60 s
  has passed. Against RetroArch's own clock that lost frames, so a byte patch
  in `lift.rs` skips the spin.
- **Audio thread.** The audio mixer runs at TIME_CRITICAL priority. Honouring
  `SetThreadPriority` puts it on the big cores, so the main thread waits less
  on its locks.
- **Android GPU work.**
  - Alpha test is only compiled into shader variants that need it, which keeps
    early-Z on: fights went from 15.0 to 11.6 ms of GPU time per frame.
  - fp16 pixel shaders.
  - RGB565 for opaque DXT1 textures.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Secret characters** | Evil Ryu, or Evil Ryu and Oni, on the character select screen, without the password the test menu asks for. Locked hides them |
| **Voices** | Japanese or English, apart from the text: also the announcer, the rivals' lines and the endings |
| **Language** | Japanese or English |
| **Free play** | Start without coins |
| **Difficulty** | 1 to 8 |
| **Damage** | Light, Normal, Heavy, Heaviest |
| **Super charge** | 50%, 100%, 150%, 200%: how fast the Super Combo gauge fills |
| **Ultra charge** | 50%, 100%, 150%, 200%: how fast the Ultra Combo gauge fills |
| **Clock speed** | Slow, Normal, Fast, Fastest: the round's clock |
| **CPU rounds** | 1, 3, 5, 7: the most rounds in a fight against the CPU |
| **Versus rounds** | 1, 3, 5, 7: the most rounds in a fight between two players |
| **Win limit** | Off, 1, 3, 5, 10, 20, 30: fights won in a row against other players before the game ends for both |
| **Continue** | Off, On |
| **Bonus stages** | Off, On: two in arcade mode, between the fights against the CPU. They are off from the factory, and the test menu only lets them be changed for events |
| **Fight music** | Stage: the stage's own. Fighter: a fighter's theme |
| **Announcer** | Off, On |
| **Attract sound** | Off, Half, On: sound while nobody plays |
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

- With OpenGL (`X2_RENDERER=gl`) a few stages are GPU-bound at 50-55 fps on the Galaxy Tab A11 (Mali-G57 MC2).
- Only the final version (2012, 1.1) is supported. Early builds such as v1.0 Export encrypt
  their data files (TXAC) with a key the launcher doesn't fetch, and stop at
  "Initializing..." ([#11](https://github.com/PabloVSouza/typex2-recomp/issues/11)).
- Link play works in the Windows port only (see [Extras](#extras)); elsewhere it is off.
- The opening movie's separate English audio track is not in this build's files.
- RetroArch on Android: MP+MK (Focus Attack) and throws need RetroArch's *Input Block Timeout*
  at 2 ms. At its default of 0, a stick that reports both buttons in the same instant reaches the
  core with them 16-31 ms apart (`X2_PADLOG=1` against `getevent`), which the game takes as two
  presses ([details](Android-and-RetroArch.md#the-retroarch-core)).
- Windows: save states do not work while a movie plays.
