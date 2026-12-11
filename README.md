<p align="center">
  <img src="site/steam-header.jpg" alt="仙劍奇俠傳" width="460">
</p>

# 仙劍奇俠傳 for Mac, iPad, and iPhone

A native port of *仙劍奇俠傳* (The Legend of Sword and Fairy, 大宇資訊 Softstar, 1995) to macOS,
iPadOS, and iOS.

It is not an emulator. The game runs on an open-source reimplementation of the original program,
written with SDL, that reads the original game data, built here as a
native Apple silicon app for the Mac and as an app for iPad and iPhone with touch controls. Each
edition of the game data is its own app: the DOS edition of 1995, and the Windows 95 edition of the
1997 Taiwan CD, whose MIDI music plays through
[Open GS](https://github.com/nunchuk/open-gs-wavetable-synth), a reimplementation of the Microsoft GS
Wavetable Synth built into Windows, with Windows' own sound bank.

Website: [pal1.201284.xyz](https://pal1.201284.xyz)

## Download

Version 1.0.1, from [its release](https://github.com/nunchuk/pal1-port/releases/tag/v1.0.1):

| File | For | Size | SHA-256 |
| --- | --- | --- | --- |
| [Pal1-port-1.0.1-DOS-macOS-arm64.dmg](https://github.com/nunchuk/pal1-port/releases/download/v1.0.1/Pal1-port-1.0.1-DOS-macOS-arm64.dmg) | Mac with Apple silicon, macOS 14 or later; DOS edition | 24 MB | `b8e1cdfb0123a76ec4a44fa5e8414f179abd69e2fccf0aebb5d8f51e2ae5b917` |
| [Pal1-port-1.0.1-Win95-macOS-arm64.dmg](https://github.com/nunchuk/pal1-port/releases/download/v1.0.1/Pal1-port-1.0.1-Win95-macOS-arm64.dmg) | Mac with Apple silicon, macOS 14 or later; Windows 95 edition | 121 MB | `d68180e0370123639c0c9f7a8b34eaf9491f9f04e948ffa719254568df913504` |
| [Pal1-port-1.0.1-DOS-iOS.ipa](https://github.com/nunchuk/pal1-port/releases/download/v1.0.1/Pal1-port-1.0.1-DOS-iOS.ipa) | iPad and iPhone, iPadOS and iOS 15 or later; DOS edition | 28 MB | `a466f063972d206bab0f33d77129007855bb3568b2e549bfcc08b0ab5599a97a` |
| [Pal1-port-1.0.1-Win95-iOS.ipa](https://github.com/nunchuk/pal1-port/releases/download/v1.0.1/Pal1-port-1.0.1-Win95-iOS.ipa) | iPad and iPhone, iPadOS and iOS 15 or later; Windows 95 edition | 153 MB | `2c0c2644a2d390a0f32ea4c17d292d5bd066a9e3e5146265551ce98252af2c01` |

On a Mac, open the DMG and follow its 請先讀我.txt:

1. Drag 仙劍奇俠傳 (the Windows 95 edition: 仙劍奇俠傳95) onto Applications.
2. macOS stops the first launch: in System Settings > Privacy & Security, click Open Anyway beside
   仙劍奇俠傳. Later launches open directly.
3. Settings and saves are kept in `~/Library/Application Support/Pal1-port/` (the Windows 95
   edition: `Pal1-port-Win95/`).

On iPad and iPhone, install the IPA with [Sideloadly](https://sideloadly.io/) or
[AltStore](https://altstore.io/). Settings and saves are kept in the app's own folder, which the Files
app shows.

To check a download, run `shasum -a 256` on it in Terminal and compare the output with the table, for
example `shasum -a 256 ~/Downloads/Pal1-port-1.0.1-DOS-macOS-arm64.dmg`.

## Which edition

The DOS edition is the original of 1995, with FM music. The Windows 95 edition of 1997 has opening
and ending movies, descriptions of items and spells in the game, and MIDI music, and changes some of
the game ([its differences](https://pal1.201284.xyz/versions.html#win95)). The two are separate apps
that can be installed side by side, each with its own saves, since their save files differ.

## Screenshots

<p align="center">
  <img src="media/screenshot-mac-title.png" alt="The title screen on a Mac" width="70%">
  <img src="media/screenshot-ipad-dialogue.png" alt="李逍遙 at home on iPad, with the touch controls" width="70%">
  <img src="media/screenshot-iphone-dialogue.png" alt="李大娘 talking to 李逍遙, on iPhone" width="50%">
</p>

## Controls

On a Mac, the keys are the original's:

| Keys | On the map | In battle |
| --- | --- | --- |
| Arrow keys | Walk; move in menus | Choose a command or a target |
| Return, Space | Search and talk; confirm | Confirm |
| Esc, Option | Menu; cancel | Back |
| E, W, F, S | Use an item, equipment, magic, status | Use an item, throw an item, everyone casts their strongest magic, status |
| R, A, D, Q | Q: quit | Repeat the last turn, auto-attack, defend, flee |

A game controller works too: the first one connected, with its stick and D-pad as the arrow keys and
its buttons as search and menu.

On iPad and iPhone, the lower half of the picture takes touches: a D-pad on the left and four buttons
on the right. A searches, talks and confirms; X opens the menu and cancels; B uses an item, and in
battle repeats the last turn; Y opens the magic menu, and in battle has everyone cast their strongest
magic.

## Music

The Windows 95 edition's 86 MIDI files play through Open GS with `gm.dls`, the Roland GS sound set of
Windows. Open GS renders the Microsoft GS Wavetable Synth's output exactly: 52 recordings of the synth
on Windows, 64.0 million sample frames, replayed with 0 differing samples. Those recordings are of
another game's music; this game's files have not been recorded on Windows. 79 of the files select
instrument banks that `gm.dls` does not have; reproducing the synth's instrument lookup, Open GS then
plays no melodic note on those channels (the title music kept only its drums), so the port plays them
with the bank's main instrument, as a GS sound module falls back to it.

The DOS edition's music is FM synthesis, played through an emulation of the sound card's OPL chip.

## Tests

| Test | What it does | Size |
| --- | --- | --- |
| Touch | Each app driven by touch on iPad and iPhone simulators: start to the title, a new game's first dialogue, the menu and a save, both landscape orientations | 16 tests (4 for each app on each device) |
| Movies | The ending movie, which used to stop 1.6 s early, played to the end | 2,294 of 2,294 frames |
| Music | The Windows 95 edition's MIDI player against Open GS's own renderer, on the same files | The same samples; fades within 1 LSB |
| Packages | Each Mac app started from its mounted DMG | DOS: FM music from 3 s; Windows 95: MIDI from 1 s |

## Manual

The Windows 95 edition's manual: [仙劍奇俠傳說明書.pdf](site/仙劍奇俠傳說明書.pdf).

## Credits

- 仙劍奇俠傳 by 大宇資訊 (Softstar), 1995.
- [SDL](https://www.libsdl.org/) 3, under the zlib license.
- [Open GS](https://github.com/nunchuk/open-gs-wavetable-synth), under the MIT license.

<p align="center">
  <img src="site/box-art.jpg" alt="仙劍奇俠傳 box art" width="300">
</p>
