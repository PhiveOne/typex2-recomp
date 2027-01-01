# Persona 4 The Ultimate in Mayonaka Arena

![Persona 4 The Ultimate in Mayonaka Arena, running in typex2-recomp](images/p4u-title.jpg)

| | |
|---|---|
| Board | Type X2, NESiCAxLive (Atlus / Arc System Works; this build: version 1.03, 2012/9/20) |
| `games/` id | `p4u` |
| Status | **Playable** on macOS and in the Android app: attract mode with its movies, title, coin / start, character select, colour select, fights with sound, the test menu. Fights run at 60 fps on the test tablet (about 8.5 ms of game work a frame); RetroArch not tested yet. **Playable** on Windows. |
| Executable | `game.exe` (TeknoParrot-format dumps work) |
| Tested SHA-256 | `c05040a80dc4573dc5b6aee436175f7afffdfacf688cb10659f33c7f803d0326` (`game.exe`, Windows port) |
| Resolutions | 1280×768 (HD); 640×480 (SD: the 5:3 picture between bars) |
| Needs | its decryption key: the launcher fetches it into `TypeXmulti/txac/` ([Launcher](Launcher.md#decryption-keys)) |

## Controls

A B C D (weak and strong attack, weak and strong persona) on cabinet SHOT1-4 in a
row, as BlazBlue (the test menu's INPUT DEVICE TEST shows buttons 1-5): pads get
BlazBlue's layout and `X2_PAD` uses the numbers 1-4. The game's How to Play card
draws them A C over B D. The test menu opens with the test switch (F2, or hold
Select). [Controls](Controls.md).

## What it needed

- **XACT 3**, Microsoft's sound engine, which the game creates through COM:
  `hle/xact.c` reads the global settings, the sound banks (cues, sounds,
  tracks, wave events, variations) and the in-memory wave banks (MS ADPCM) and
  mixes the cues into the DirectSound output. The banks come in `.pac` files
  (`FPAC`: a wave bank and a sound bank each).
- **Its NESiCAxLive client** answers more than KOF 2002 UM's: each reply starts
  with a status the game checks (1 = ok), the hello carries no `card_id` (the key
  alone means a card, which leads to MSXML 4), the card state (request 0x2) gets
  "no card" (0x106), game start (0x4) gets 0x110 and the income log (0x1d) gets
  0x124 with the request's first 8 bytes echoed. The game then runs offline
  ("NESiCA can't be used"). Its scenes wait until the NESiCA task queue is empty,
  so a request without its reply leaves the screen black.
- **Its decryption key.** The character scripts and other data are TXAC
  encrypted; the key belongs to the cabinet, not to the dump. The project
  contains no key: the launcher downloads it (see above).
- **Windows bits:** `d3dx9_40.dll`, `CreateFontA` (a real font: a stand-in
  handle left `GetGlyphOutline` without one and the game threw `bad_alloc`),
  base64 in `crypt32.dll`, private font files (`AddFontResourceExA`: the game's
  Rodin and Skip fonts are not in the folder, system fonts stand in).
- **Volume textures** (`D3DXCreateVolumeTextureFromFileInMemoryEx`, a 128×128×8 DXT1
  file): some stages load one, the TV studio among them. Before volumes were
  supported the load failed and the game crashed when it used the texture, at the
  start of the stage ([#12](https://github.com/PabloVSouza/typex2-recomp/issues/12)).

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Language** | English for the commentary, the fighters' titles and the story texts, which the test menu does not offer. Menus and pictures stay Japanese |
| **Difficulty** | Beginner, Easy, Normal, Hard, Very hard, Hell |
| **CPU rounds** | 1 to 5: rounds to win against the CPU |
| **Versus rounds** | 1 to 5: rounds to win between two players |
| **Round time** | 30, 45, 60, 75, 99 |
| **Score attack** | Whether the mode is offered |
| **Coin mode** | Common (a coin counts for both players), Individual, Free play, Event mode (not tried) |
| **Play fee** | The coins a game costs, 1 to 4 |
| **Continue fee** | The coins a continue costs, 1 to 4, when a play fee is set |
| **Continue** | Off, On |
| **Attract sound** | Sound while nobody plays |
| **Volumes** | Effects, voices, music and the navigator, each 0 % to 100 % |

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

- Its own fonts (FOT-NewRodinPro, FOT-Skip) are not in the dump: menu text uses
  a system font.
- XACT: RPC curves, DSP effects and music transitions are not done yet.
- Windows: save states do not work while a movie plays.
