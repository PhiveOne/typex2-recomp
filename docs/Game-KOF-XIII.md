# The King of Fighters XIII

![The King of Fighters XIII, running in typex2-recomp](images/kof13-title.jpg)

| | |
|---|---|
| Board | Type X2 (2010, SNK Playmore) |
| `games/` id | `kof13` |
| Status | **Playable** on macOS, the Android app, RetroArch on Android and Windows |
| Executable | `game.exe` (unpacked data folders: `bg/`, `fighter/`, `ui/`, ...) |
| Tested SHA-256 | `dd8bd3670534965cc4df4fe52bbb20aefb4f11162856ab0957969f3c83969021` (`game.exe`, Windows port) |
| Resolutions | 1280×768 |

## Controls

Same panel as [KOF XII](Game-KOF-XII.md): A B C D on cabinet SHOT1, SHOT4,
SHOT2 and SHOT5 (checked in XIII's order select).

## What it needed

- zlib `inflate_fast` native, shared with XII and Climax.
- GDI text, rendered with CoreText on macOS and stb_truetype on Android.
  The stb_truetype backend finds a CJK font, for Japanese text.
- English by default: the recompiler patches the owner settings' factory
  default (`0x43faf0`) from Japanese to English. A language chosen in the
  test menu (SYSTEM SETTINGS → LANGUAGE) is saved and still wins; a copy that
  already saved Japanese keeps it until changed there.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Voices** | Japanese or English, apart from the text. The English voices are in the game, but not in its test menu |
| **Language** | Japanese, English, Simplified Chinese or Traditional Chinese |
| **Free play** | Start without coins |
| **Rally mode** | One fight between two players, without a clock at the team select, then game over |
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
