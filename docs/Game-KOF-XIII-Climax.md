# The King of Fighters XIII Climax

![The King of Fighters XIII Climax, running in typex2-recomp](images/kof13cl-title.jpg)

| | |
|---|---|
| Board | Type X2 (2012, SNK Playmore) |
| `games/` id | `kof13cl` |
| Status | **Playable** on macOS, the Android app, RetroArch on Android and Windows |
| Executable | `game.exe` (data in `media.kof`, keys in `TypeXmulti/`) |
| Tested SHA-256 | `410566560f6cd9ceb1c8cb6e6e5d57a0e26c785694c6884e69ca9be51e98fbb5` (`game.exe`, Windows port) |
| Resolutions | 640×480 (the 16:9 picture between bars) |

## Controls

Same panel as [KOF XII](Game-KOF-XII.md).

## What it needed

- **Flags across calls.** The MSVC CRT's x87 maths helpers, such as `sin`,
  return results in EFLAGS that the caller tests. The recompiler keeps flags
  in C locals, so `sin()` returned garbage. That broke the burn texture and
  made stage elements flash. `Lifter::analyze_flag_exports` now carries flags
  out of those helpers.
- **16:9 inside 4:3.** Climax composes a 1280×720 scene into a 640×480
  backbuffer. The backbuffer renders at 2× (`X2_BB_SCALE`) and both front
  ends crop the 16:9 band, so the screen gets a true 1280×720 picture.
- **Natives.** zlib `inflate_fast`, plus an unoptimised byte-fill loop that
  dominated loading on Android.
- **Link-time optimisation.** The game was built unoptimised: its hot paths
  call one-line getters, and each call was a spill and reload of every
  register. ThinLTO inlines them across the generated files. On the Galaxy
  Tab A11, heavy stages went from 16.5-18 ms a frame (about 50 fps) to
  11-13 ms, so every stage tested holds 60.
- **Archive tool.** `tools/kofarc` lists and extracts `media.kof`, decrypting
  TXAC entries with the key in `TypeXmulti/txac`.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Language** | Japanese, English, Simplified Chinese or Traditional Chinese |
| **Game mode** | Coins, Free play, or Rally: no coins, one fight between two players, without a clock at the team select, then game over |
| **Difficulty** | Very easy, Easy, Normal, Hard, Very hard |
| **Round time** | 30, 60, 99 |
| **Select time** | 30, 45, 60: the clock at the team select |
| **Input delay** | Normal or Reduced: attacks start a little sooner. The game warns that controls and command moves may change slightly |
| **Continue** | Off, On |
| **Versus limit** | Off, 3, 5, 10: fights won in a row against other players before the game ends for both |
| **Training limit** | 5, 7, 10 minutes. For training, hold A and press Start |
| **Control config** | Each player may choose a button layout before the team |
| **Attract sound** | Sound while nobody plays |
| **Coin slots** | Individual, or Common: a coin counts for both players |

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

- Windows: save states do not work while a movie plays.
