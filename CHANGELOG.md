# Changelog

All notable changes to this project are documented here, following the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) style.

## [Unreleased]

### Added

- Initial template scaffolding: `AGENTS.md` as the single rule source, `CLAUDE.md`
  importing it, and a Kiro agent loading it as a resource.
- `README.md` explaining the layout and how each tool loads `AGENTS.md`, since a
  template repo's landing page is the only place users learn how to adopt it.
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

### Changed

- `AGENTS.md` names the identity commits and tags use, nunchuk's GitHub noreply address, set in
  this clone's `.git/config`: without it a commit would carry the machine's global identity, a work
  address, into the public history.
