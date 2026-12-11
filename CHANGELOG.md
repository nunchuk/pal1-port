# Changelog

All notable changes to this project are documented here, following the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) style.

## [Unreleased]

### Added

- The website 仙劍奇俠傳粉絲站 in `site/`, a fan site of 仙劍奇俠傳 (Softstar, 1995) built like
  rich4-port's 大富翁4粉絲站: a home page and seven pages, 故事, 人物, 玩法, 遊戲畫面, 版本, 說明書
  and 關於本作, in Traditional Chinese, the game's own language. There is no port to show yet, so the
  pages describe only the original game. Their facts come from Softstar's own pages of 1997 to 2000
  (in the Internet Archive), the Windows 95 edition's printed manual, the Steam store page, Wikipedia,
  a 2021 Steam community guide to the versions and 青衫's walkthrough, each checked against the
  source text by a second pass; where the sources disagree the page says so, as with Softstar's 1997
  page, which dates the release 「９６年七月」 while counting fourteen months at the top of a chart by
  October 1996, a typo its 1998 pages correct to 「九五年七月」. The images are Softstar's and Steam's
  own: the Steam header, cover and eight store screenshots; for each hero, the full-length
  watercolour and the painted bust of the manual's 人物篇 with the pencil portrait of Softstar's 1997
  character page, the watercolour leading a card that alternates sides down the page; the in-game
  portraits of the supporting characters from the same pages; the two boxes from its 1998 product
  pages and captures of two of its pages. The manual is the PDF Steam ships, byte for byte. Like rich4's, the site links to no other website but this repository
  and loads nothing from other sites: no scripts, analytics or tracking. The ending and the characters' fates sit in `<details>`, so reading them is a choice.
  The look is rich4's, but its dice motifs belong to 大富翁4: here the background is scattered
  peach-blossom petals, as on the box art and the manual, and each window's title-bar icon is the
  game's 仙 icon, as a Windows 95 window shows its program's icon. The store screenshots are the
  game's 320×200 frame stretched to 4:3, 3.2 times across but 3.84 times down: the battle menu's
  octagon, 29×29 pixels in a DOS capture, measures 94×111 in them. They are resampled to 16:10, the
  game's own pixel grid, and shown at 640×400, twice the original, rather than the full column
  width, so the 遊戲畫面 page reads as a gallery.
  The Steam icon is the favicon; Steam serves it only at 32 px, so the apple-touch icon is the 仙 of
  the Steam logo on the icon's pink. `.gitignore` also ignores `._*`, so a macOS AppleDouble file
  (which would match `site/*.png`) can't be committed by accident.
- `.github/workflows/pages.yml`: each push to `main`, or a run started by hand, publishes `site/` to
  GitHub Pages with GitHub Actions. Only `site/` is published, so nothing else of the repository is
  on the site. A site published by a workflow also gets its custom domain without a commit, where
  from a branch GitHub would commit a `CNAME` file. The deploy job runs only for `main` and refuses
  to deploy until the custom domain is pal1.201284.xyz, so no deployment lands on the account's own
  Pages address.
- The port on the website, translated from the README: a page 下載, with each of 1.0.1's four
  files in a Windows 98 file-properties dialog, two by two (Mac above iPad and iPhone, DOS left of
  Windows 95), with what it runs on, its type, size and SHA-256 and a 下載 button linked to the file on
  the v1.0.1 release (not `releases/latest`, since the names carry the version and the hashes are that
  version's), then which edition to choose, the install steps (the Mac steps of the DMG's 請先讀我.txt,
  Sideloadly or AltStore for the IPA) and the command that checks a download. The home page keeps its
  title and the original first, as the user chose: after the poem, a section 蘋果原生移植版 introduces
  the port, with a 下載 1.0.1 button, the site's news and the original beside the port, and the
  guide's first entry is 下載. 遊戲畫面 opens with the port on a Mac, an iPad and an iPhone (the
  README's three images) before the Steam store's eight; 版本 ends with the port; 玩法's 操作 gains the port's keys, controller and touch buttons. Every page's
  navigation gets a ninth button, 下載, after 首頁: one row of nine down to 720 px, three rows of three
  below. The site now also links to OpenGS's repository and the two install tools.

### Changed

- `AGENTS.md` names the identity commits and tags use, nunchuk's GitHub noreply address, set in
  this clone's `.git/config`: without it a commit would carry the machine's global identity, a work
  address, into the public history.
- `.github/workflows/pages.yml` assembles the site before uploading it: `site/`'s files with
  `media/` copied beside them, as rich4-port's does with its `media/`, so the README and the website
  share one copy of the port's screenshots. Nothing else of the repository is published.
  `.gitignore` ignores `_site/`, a locally assembled site.
- 下載's 選哪一版 says the Windows 95 edition is 98柔情篇 in Traditional Chinese (the user's
  request): Steam sells it under 98柔情篇, the name of its Simplified Chinese release, so a player
  may know it only by that name; 版本 records that the two have the same content.
- The README, the website, AGENTS.md and this changelog no longer name the engine's project (the
  user's request): on 首頁, in the port's introduction and in 原版與移植版; on 版本, in the port's
  section and in two remarks on other editions (the iOS edition of 2013, Steam's PAL2019); in the
  README, in its introduction, music, tests and credits. OpenGS is written without the space
  throughout.
- 首頁 drops its 站內導覽 (the user's request), the list of the other pages that the navigation bar
  already links to; the `.entries` styles, used only there, go with it.
- 遊戲畫面 no longer shows the port (the user's request): the page is again the Steam store's eight
  screenshots; the port's three are in the README only.
- `.github/workflows/pages.yml` publishes `site/` alone again, as before 1.0.1 (the user's
  request): since 遊戲畫面 dropped the port's screenshots, no page uses `media/`, which the README
  alone now shows. `.gitignore` no longer ignores `_site/`, and AGENTS.md describes the workflow
  as before.
- 下載 holds one window per edition (the user's suggestion), DOS beside Windows 95 (one above the
  other below 600 px), in place of four windows two by two: each opens with the edition's app icon
  and name, then its Mac and its iPad and iPhone file one above the other, split by an etched rule,
  each with its details and a 下載 button. The icons, `icon-dos.png` and `icon-win95.png`, are the
  Mac apps' own at 192 px, shown at 96, written without text chunks.
- 下載's opening line no longer starts 「1.0.1 版。」 (the user's request).
- The README's credits list only the game and OpenGS (the user's request).
- `AGENTS.md` describes the repository as the port's release repository, like rich4-port's, which
  also holds the fan site: the README with its media, the changelog, the license and the website, a
  tag with release notes and packages per release, and no source code.

## [1.0.2] - 2026-12-11

The same game as 1.0.1, whose release was withdrawn the day it came out: its packages named the
engine's project.

### Changed

- The DMG's 請先讀我.txt and nfo no longer name the engine's project and write OpenGS without the
  space, and the Mac app's icon file is `AppIcon.icns`. The README, 下載 and the home page's button
  and news give the 1.0.2 packages, with their sizes and SHA-256.

## [1.0.1] - 2026-12-11

The first release: 仙劍奇俠傳 on macOS and iPadOS/iOS. (1.0.0 was a private build of the same game,
not published.)

### Added

- One app per edition of the game data, as their saves differ: the DOS edition of 1995 and the
  Windows 95 edition of the 1997 Taiwan CD, for the Mac (Apple silicon, macOS 14 or later, ad hoc
  signed) and for iPad and iPhone (iPadOS and iOS 15 or later, landscape, unsigned, to sign with
  Sideloadly or AltStore). The game runs on an open-source reimplementation of the original
  program that reads the original game data, here with the data inside each app; settings and saves
  are kept in `~/Library/Application Support/` on the Mac and in the app's own folder on iPad and
  iPhone.
- The Windows 95 edition's MIDI music through OpenGS, a reimplementation of the Microsoft GS
  Wavetable Synth, with Windows' `gm.dls`. 79 of its 86 files select banks `gm.dls` does not have,
  where OpenGS, reproducing the synth's instrument lookup, plays no melodic note; the port plays the
  bank's main instrument instead, as a GS module falls back to it.
- Touch controls for iPad and iPhone: a D-pad and four buttons on the lower half of the
  picture.
- The ending movie plays to its end: the movie reader lost its place 1.6 s before the end of
  the Windows 95 edition's `5.AVI` and stopped there.
- The README, in place of the template's, with the four packages, the install steps, the screenshots
  (`media/`: a frame of the Mac app in a drawn Mac window, and the iOS app on the iPad and iPhone
  simulators in plain bezels, PNGs without text chunks), the controls, the music, the tests, the
  manual and the credits; the GPL-3.0 as `LICENSE`. `.gitignore` ignores
  `media/originals/`, the images' sources.
