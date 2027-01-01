# The King of Fighters 2002 Unlimited Match

![The King of Fighters 2002 Unlimited Match, running in typex2-recomp](images/kof2002um-title.jpg)

| | |
|---|---|
| Board | Type X2, NESiCAxLive (SNK Playmore, 2011; this build: version 1.20, 2011/11/24) |
| `games/` id | `kof2002um` |
| Status | **Playable** on macOS and in the Android app: attract mode with sound, coin / start, How to Play, team and order select, fights, the test menu. Fights run at 60 fps in the app and in the RetroArch core (a scripted fight there; about 1.3-1.9 ms of game work a frame on the test tablet). **Playable** on Windows. |
| Executable | `game.exe` (TeknoParrot-format dumps work: the extra DLLs in the folder are ignored) |
| Tested SHA-256 | `c13d0bc6cca568d5880ee9c6e9e14f5324c21e52e8798e84bcf1e9928a2ea28d` (`game.exe`, Windows port) |
| Resolutions | 640×480 |

## Controls

A B C D are on cabinet SHOT1 SHOT4 SHOT2 SHOT5, as in KOF XII: the test menu
names SHOT1-6 A-F, and INPUT SETTING's factory setting "A D B E" puts light
punch, light kick, strong punch and strong kick there. Pads get the KOF layout,
and `X2_PAD`'s letters a-d follow it. (Before 0.10.3 the player sent A B C D to
SHOT1-4: players who changed INPUT SETTING to "A B C D" to make up for it can
pick DEFAULT there again.) The test menu opens with the
test switch (F2, or hold Select). [Controls](Controls.md).

## What it needed

- **The NESiCAxLive client.** The game won't start without it: it connects to
  the pipe `\\.\pipe\nesys_games` and runs a boot sequence of requests (server
  authentication, version, network settings, income mode, global IP), each
  waiting for its reply. `hle/nesys.c` is that client: it answers each request
  with the reply type the game turns into the event it waits for (read from the
  game's parser at `0x7b9e30` and its boot states), with empty payloads (an
  offline cabinet), and reports no NESiCA card (`card_id` empty), which keeps the
  game away from its MSXML 4 requests. Reads on the pipe stay pending until a
  reply exists, as the game's overlapped reader expects. The whole sequence
  takes under a second: nothing to wait for or skip.
- **Thread ids before the thread runs.** libnesys finds each of its pipe threads
  in a table by the id `_beginthreadex` stored there; `CreateThread` now writes
  it before the thread starts, as Windows does (a thread that ran first exited,
  and the boot hung at server authentication about one time in eight).
- **The NESiCA card reader**, a second JVS device on COM2: general-purpose
  inputs (`0x26`, no card), card read (`0x61`), and `0x62`.
- **iDmacDrv32.dll is cdecl.** The callers pop the arguments; the HLE popped
  them too, which shifted the stack (Gouketsuji survived it by luck).
- **Waits on handles that are no object fail at once** (`WAIT_FAILED`), as on
  Windows: the game tears down its client link, never opened, by waiting on its
  mutex.
- **A current directory.** The test menu's settings go to `D:\Setting<date>.txt`
  (`drive_d/` in the game folder); at start the game saves the current
  directory, moves to `d:\`, looks for `Setting*.txt`, `Ranking*.txt` and
  `CoinFile*.txt` by relative name and moves back. The player ignored the move,
  so the search ran in the game folder, found nothing and every start used the
  defaults ([#22](https://github.com/PabloVSouza/typex2-recomp/issues/22)).
  `SetCurrentDirectory` now moves, into folders that exist, as on Windows; KOF
  '98 UM and '98 UM FE do the same.
- **A blank glyph is 0 bytes, not an error.** The game sizes its text buffers
  with `GetGlyphOutlineA`; `GDI_ERROR` for a space became a 4 GB allocation and
  `std::bad_alloc`. `RaiseException` now names a thrown C++ type and the guest's
  call chain before stopping.
- **Windows bits:** `CreateFontIndirectA`, `GetTextMetricsA`,
  `GetGlyphOutlineA`, `D3DXCreateFontA`, the `d3dx9d_42.dll` debug D3DX,
  OLE Automation strings and variants (`SysAllocString`, `VariantClear`, ...),
  named-pipe calls, `lstrlenW`, `IsDBCSLeadByte`.
- **Shift-JIS.** The boot screen's status lines are Shift-JIS strings, split
  with `IsDBCSLeadByte` and drawn character by character with
  `GetGlyphOutlineA`. The game sees code page 932, as on the cabinet's
  Japanese Windows (`cp932.c`).
- **BMP logos.** The attract mode loads its logo screens from 24-bit BMPs with
  `D3DXCreateTextureFromFileExA`. D3DX read only DDS and PNG until 0.7.7: the
  failed loads left stale texture pointers in the game's list, and the attract
  mode crashed after about two and a half minutes (found with KOF '98 UM Final
  Edition, built the same way: [its page](Game-KOF-98-UM-FE.md)).

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Secret characters** | All bosses: a row of seven under the character select screen's others, for both players and in teams: Goenitz, Krizalid, Clone Zero, Omega Rugal, Zero, Igniz and Geese. Go up from the top row to reach it. The arcade game itself never opens them for play |
| **Language** | Japanese or English |
| **Free play** | Start without coins |
| **Game mode** | Team: three fighters each. Single, 1, 3 or 5: one fighter each, in fights of so many rounds |
| **Difficulty** | 1 to 8. At 8 the CPU's fighters also take less damage and you more |
| **Round time** | 30, 60, 99, No limit |
| **Power gauge** | Normal, Full start, Always full |
| **Defence** | 1 (the most damage) to 8 (the least). Not used against the CPU at difficulty 8 |
| **Blood** | Off, On |
| **Flash** | Off, On: the screen flashes at strong moves |
| **Event mode** | Off, On: for tournaments. One Start begins a fight between two players, without coins |
| **Win limit** | Off, 5, 10, 15, 20, 25, 30: fights won in a row against other players before the game ends for both |
| **Attract sound** | Off, On: sound while nobody plays |
| **Music volume, Effects volume** | 0 to 7, the game's own levels (4 from the factory) |
| **Coin slots** | Individual, Common: a coin counts for both players |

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

- The boot screen reports that NESiCA's exclusive control couldn't be
  processed (NESiCAの排他制御が処理できませんでした), then starts normally.
  That step reads the card id from the NESiCAxLive client, which reports no
  card: with one, the game would go on to XML requests through MSXML 4, which
  the runtime doesn't have.
- Rankings and other NESiCAxLive network features are offline.
