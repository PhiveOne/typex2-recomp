# Ikaruga

![Ikaruga, running in taitox2-recomp](images/ikaruga-title.jpg)

| | |
|---|---|
| Board | Type X2, NESiCAxLive (2013, Treasure) |
| `games/` id | `ikaruga` |
| Status | **Playable** on Windows: attract loop, test menu, one and two players, Arcade, Prototype and Chapter Select, continue, game over and results |
| Executable | `game.exe` (for NESiCAxLive, ver 1.03) |
| Tested SHA-256 | `c9f25931ce9bd56e0da3a37902e46ba79903a849bb578ce0e07886a36a068ee4` (`game.exe`) |
| Resolutions | 640×480, with a vertical play field; or the whole picture vertical (see [Extras](#extras)) |

## Controls

| | Shoot | Change color | Release power |
|---|---|---|---|
| Keyboard | S | D | F |
| Controller | A | B | X |

The game asks for three or two buttons at the start. With two, shoot and change
color together release the power. Start skips the tutorial. In Chapter Select,
up and down choose a line, left and right change it.

In the test menu, up and down choose, button 1 opens a page or changes a value,
and Start goes back. A changed page asks whether to save, and starts on No
(いいえ). Leaving the menu starts the game again.

## What it needed

- **Fonts.** The game keeps a drawing context for each of its four fonts. The
  port had one for all, so glyphs were cut off.
- **Its frame wait** read the clock and the screen's position 60,000 times a
  frame, which also made fast forward useless. The port now keeps the time.
- **Leaving the test menu** hung: the game waits for XACT to say that its sound
  banks are gone, and the NESiCA library slept on an event closed right after it
  was set.
- **The last character** of Japanese text was lost: a volume of 70% showed as 7%.
- **NESiCA** answers as offline. The game then kept a message about it over its
  title and demos for good; the port leaves that box out.

## Extras

Features not normally available in the arcade game, added by the Windows port.

These are in the port's menu, under **Game options**: press Esc to open it. A change is used from **Reset game** or the next start.
Each row's first choice leaves the game as it was.

| Extra | What it does |
|---|---|
| **Screen** | Horizontal, or Vertical: a mode of the game's own, for a monitor turned on its side, that its test menu does not offer. The stage fills a tall window. On a turned monitor, also set **Display > Rotate** |
| **Language** | Japanese or English. The game's English is incomplete: the button choice, the test menu and some lines stay Japanese |
| **Free play** | Start without coins |
| **Coins per credit** | 1 to 9 |
| **Shared credits** | Off, On: both players use the same credits |
| **Difficulty** | Easy, Normal, Hard, or the player's choice at the start |
| **Extra ships** | None, every 2 million, 3 million then every 5 million, or 6 and 15 million points |
| **Ships** | 1 to 5 |
| **Prototype mode** | Off, On: whether the mode with limited bullets is offered |
| **Chapter select** | Off, 1 to 5: how many chapters a credit buys in that mode |
| **Game, Music, Effects and Attract volume** | 0% to 100% |
| **Attract sound** | Off, On: sound while nobody plays |

All five chapters are open from the start, so there is nothing to unlock there.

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

- Offline only: no national ranking (its page says the access failed) and no
  player's card. A crossed-out card stays in the bottom right corner.
- Not reached in tests yet: a boss, the end of a chapter, and the ending.
