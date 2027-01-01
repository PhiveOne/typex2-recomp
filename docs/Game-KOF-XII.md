# The King of Fighters XII

![The King of Fighters XII, running in typex2-recomp](images/kof12-title.jpg)

| | |
|---|---|
| Board | Type X2 (2009, SNK Playmore) |
| `games/` id | `kof12` |
| Status | **Playable** on macOS, the Android app, RetroArch on Android and Windows |
| Executable | `game.exe` (data in `gamediskimg.arc`, `media/`) |
| Tested SHA-256 | `507e057466fd517da90dd19e0fd741d6b630656a352e62570603127f1c8ef395` (`Game.exe`, Windows port) |
| Resolutions | 1280×720 (HD); 640×480 (SD: the 16:9 picture between bars) |

## Controls

Four buttons, A B C D. On the cabinet they sit on SHOT1 (A), SHOT4 (B),
SHOT2 (C) and SHOT5 (D), not SHOT1-4, as KOF XII's I/O test shows. The
default pad is FinalBurn Neo's Neo Geo "Modern" layout, so FBNeo RetroArch
remaps work unchanged. See [Controls](Controls.md).

## What it needed

The first game of the project, so most of the runtime started here:
- Win32, D3D9, DirectSound, the JVS board on COM2 and the GL renderer.
- The "JVS Libraly 1.06" in this game sends `01 02` to node 0 at the start of
  every poll and waits for an answer (`jvs.c`).
- zlib 1.2.3 `inflate_fast` is replaced by a native routine (loading speed on
  Android).
- `tools/arc` unpacks `gamediskimg.arc` for inspection; the game reads the
  archive itself.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Test match** | The developers' own match setup, before each game: the stage (all six), both teams, their colors, and player or CPU for each side, also CPU against CPU. SAVE&EXIT starts the match, CANCEL goes on to the normal game. Its texts are in Japanese |
| **Voices** | Same as text, Japanese or English |
| **Language** | Japanese or English |
| **Free play** | Start without coins |
| **Difficulty** | Easy, Normal, Hard |
| **Round time** | 30, 60, 99 |
| **Continue** | Off, On: Off, a lost fight against the CPU ends the game |
| **Versus limit** | Off, 3, 5, 10: fights won in a row against other players before the game ends for both |
| **Rally mode** | Off, On: one fight between two players, without coins, then game over |
| **Attract sound** | Off, On: sound while nobody plays |

There are no hidden fighters to unlock. Test match also lists some who were
never finished, such as Elisabeth, Mai and Takuma: the game has no data to play
them, so one of the 20 real fighters takes their place.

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
