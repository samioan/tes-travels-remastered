# itch.io page copy

The text for the store page, kept in the repo so it can be revised like
anything else rather than living only in a web form. Paste into itch's
description field; it takes Markdown. Adapted from stormhold's own
`stormhold/docs/ITCH_PAGE.md` (itself from dawnstar's, and originally
shadowkey-decomp's version of this doc).

Page settings that matter:

- **Kind of project**: Downloadable. Not "HTML" -- there is nothing to run
  in a browser.
- **Pricing**: free. This is someone else's game; charging for a port of
  it would be indefensible whatever the licence situation.
- **Platforms**: Windows only for now.
- **Upload**: the `OblivionRemastered-<tag>-win64.zip` from the matching
  GitHub release, marked "Windows" and **not** "This file will be played in
  the browser".
- **Cover image**: `oblivion/port/src/launcher/assets/banner_source.png`,
  cropped to itch's 630x500.
- Leave **"Generate itch.io app manifest"** off -- the launcher already
  updates itself from GitHub, and two update mechanisms fighting over the
  same folder is a bug waiting to happen.

---

## The Elder Scrolls Travels: Oblivion -- Remastered

**Oblivion on PC, rebuilt from the original game's own code.**

*The Elder Scrolls Travels* was a short-lived series of Elder Scrolls
spin-offs for mobile Java (J2ME) phones -- full first-person RPGs, stat
systems, spellcasting and all, squeezed onto phone hardware from the
mid-2000s. Oblivion is one of them, and it has been effectively unplayable
for years unless you still have a compatible phone (or emulator) and the
original game file.

This is that game, running natively on Windows: not an emulator, but a
re-implementation written by reading the original game's own decompiled
bytecode and rebuilding what it does, piece by piece.

### What you need

**This download does not include the game.** It cannot -- the game
belongs to Bethesda. You supply your own copy of `TEST-Oblivion.jar`.

1. Download and unzip anywhere.
2. Run **Oblivion.exe**.
3. Choose your `.jar` file -- the launcher unpacks it for you.
4. Press **Play**.

From the Main Menu, choose New Game, pick a class, name your character,
and set off across all 12 levels.

### Notes

- **Portable.** No installer, no registry keys, nothing in AppData, no
  Visual C++ redistributable. Your game file is unpacked into `data\`,
  your saves and settings live in `user\`. Uninstalling is deleting the
  folder.
- **Pick your window size** -- 2x, 3x or 4x the original resolution from
  the launcher, or go further in-game: the Settings menu offers widescreen
  aspect ratios (4:3 up to 21:9), borderless fullscreen, and Fit/Integer
  scaling -- nothing is stretched, the world just shows more of itself at
  the sides.
- **It updates itself** from the GitHub releases, and asks first.

### Version 1.0.0 -- complete

This is a finished, stable release: movement, combat (melee, ranged,
specials), dungeons, shops, NPCs, saving and loading, the end credits, and
all 12 levels, played through start to finish. Future updates may still come
(bug fixes, polish), and the launcher installs them for you. If something
looks or plays wrong, `user\oblivion_port.log` records what the game did and
is the right thing to attach to a bug report.

Source, the full milestone-by-milestone record of how it was reverse
engineered, and the issue tracker:
<https://github.com/samioan/tes-travels-remastered>

---

*The Elder Scrolls* and *Oblivion* are trademarks of ZeniMax Media Inc.
This project is not affiliated with, endorsed by, or supported by
Bethesda Softworks, ZeniMax or the game's original developer.
