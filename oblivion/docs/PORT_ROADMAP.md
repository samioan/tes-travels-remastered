# Oblivion -- port roadmap (Phase 3)

The port is C++17, CMake + Ninja + MSVC (`port/build.bat`), software rendered
through raw Win32/GDI, like the sibling ports. Game data is **not** in the repo:
the port reads the jar contents from `oblivion/extracted/` (produce it with
`tools/extract_jar.py`); by default it looks in `../../extracted` relative to
`port/build/`, or pass `--assets DIR`.

Because the level content lives in the `.scr`/`.cml`/`.jtm` files, the port is
an **engine reimplementation that loads the original resources directly**: each
C++ module mirrors a renamed Java class in `oblivion/src/` (`Game`,
`ScriptInterpreter`, `ActorSystem`, ...), and each loader mirrors a
`tools/parse_*.py` parser.

Virtual screen: 176x208, 0x00RRGGBB (the Nokia 3650 canvas; the original asks the
Canvas for its size, so this is a port decision).

## Done

- **M1 -- asset loaders** (`port/src/assets/`): `AssetRoot` (jar-root style
  file access), PNG decoding (vendored `stb_image`, `ImageCache`), `.jtm`
  (`ParseJtm`), `.cml` (`ParseCml`/`SpriteSet`, mirrors `SpriteRenderer.load`
  incl. `findGroup`/`advanceFrame`/`setFrame`), `.scr` (`ParseScr`: the eleven
  record tables + bytecode, and an instruction decoder). Smoke test
  `asset_smoke` parses every extracted file and checks the counts
  (32 `.scr`, 17 `.jtm`, 21 `.cml`, 0 failures) -- same numbers as
  `tools/parse_*.py --check`.
- **M2 -- sprite drawing** (`render/sprite_renderer`, `graphics/backbuffer.h`):
  `SpriteRenderer.draw` semantics -- static images drawn whole at (x+dx, y+dy);
  animation frames are windows into their sheet, optionally mirrored. (Porting
  this exposed a wrong expression in `src/SpriteRenderer.java`'s draw path,
  now fixed: the y offset is `y - offsetY + dy`.)
- **M3 -- level viewer** (`world/level_view`, `main.cpp`): loads a level `.scr`,
  finds its `LOAD_MAP`, and draws the visual tile layers through the game
  isometric projection (`((x-y)>>3, (x+y)>>4)` of the 128-unit cell corner,
  minus half a tile width). Arrow keys pan, PageUp/PageDown switch levels.
  `--dump out.ppm` renders one frame headless. Confirmed by eye on level 1:
  walls, floors and torches line up, so the projection, the `.jtm` layout and
  the `.cml` frame windows are right.

- **M4 -- actors and collision** (`world/actor`, `LevelView::Draw`): the
  movement/animation/draw subset of `Actor`/`ActorSystem` -- `setPosition`
  (three-point footprint via `isoToWorld`), `updateCells`/`updateSortCell`,
  `isBlocked`/`footBlocked` (collision values 1 = solid, 2..5 = diagonal
  half-cells), `moveDir` (50 ms step gate, undo when blocked), `setMoveTarget`
  auto-walk, `setAnimState`, `update` (animation + walking), `draw` (shadow
  group -56, body group `facing + animStateOffset[state]`, corpse -55).
  `LevelView::Draw` now draws the overlay layer with actors interleaved by
  `sortCell`, as `Game.paint` does. `main` spawns a test player (`oh_pc.cml`,
  speed 42) you walk with the arrow keys; camera follows. `actor_smoke` walks
  a player into walls on all 12 levels and checks it is never blocked. Health
  bar, floating text and status icons came with M7.

- **M5 -- script interpreter** (`script/interpreter`, `world/game_world`,
  `assets/lang`): `ScriptInterpreter` mirrors `ScriptInterpreter.step` on the
  decoded instructions -- call-stack of PCs, one instruction per tick, `WAIT`,
  `WAIT_ACTORS_STOP`, walk cutscenes, `WAIT_KEY`, key hooks, dialogue/shop
  blocking, monster scaling/restore. It talks to the game through `ScriptHost`;
  `World` (the playing field of `Game`) implements it: level load/reset,
  actor slots + spawn from monster-type rows, trigger/zone layers and the
  player's enter/leave/zone scripts, camera (`updateCamera` dead zone),
  dialogue, messages, text-screen placeholders, lang packs (`Strings`).
  Facts learned while running real levels:
  - `startup.scr` carries the big item/monster/class tables; level `.scr`
    files only define a few rows and are **merged** over the previous tables
    (`Scr::tables.has`), and the interpreter's `strings[]` persists across
    loads (overwritten from index 0). The boot is `startup.scr` (splash
    `END_LEVEL` images) -> `startup2.scr` (`LOAD_LANG 0`, `OPEN_MENU`); "New
    Game" is `loadLevel("/l01_1.scr")`.
  - `OPEN_SHOP_MENU` parks the game in state 3; the script resumes after the
    shop closes, so the `*_cr` between-level scripts need M6.
  - Text screens (states 9/10/4) end by scrolling off; a timer stands in.
  `script_smoke` boots and runs all 30 level scripts headless: 22 reach the
  playing state, 5 park on a menu/shop screen, 3 are patch scripts (`*r`).
  `oblivion_port.exe` now boots, loads `--level`, and plays it (dialogue and
  messages show in the window title until fonts land); `--dump --run-ms N`
  renders after N simulated ms. Ops still skipped (recorded, not crashing):
  `GIVE_ITEM`, `PLACE_ITEM`, `GENERATE_DUNGEON`, `SPAWN_*PROJECTILE`, menus.

- **M6a -- game loop, fonts, HUD, menus** (`game/game_app`, `graphics/text`,
  `assets/gdr_font`): `GameApp` is `Game` minus the playing field -- the
  `setState` tail (title image, text screens), `handleInput`, and the `paint`
  cases for states 0 (HUD bars, soft-key labels, message strip, script
  dialogue box with scrolling and speaker colour), 3 (main/pause/shop menus,
  class choice -> New Game), 4/9/10/21 (scrolling text screens that end on
  their own after the 3 s pause), 6/7 loading, 8 splash/cutscene images
  (`startup.cml`), 11/13/15/16/19/20 prompts. The real boot now runs:
  ZeniMax/Bethesda splash -> Superscape -> menu -> New Game -> level 1 text
  -> the level 1 cutscene with dialogue.
  Fonts: the phone maps `Font.getFont` onto ROM bitmap fonts (small = LatinPlain12,
  small bold = LatinBold12, large bold = LatinBold17, medium = Alp13). The
  loader is the sibling ports' clean-room `.gdr` parser; the Nokia font files
  are user-provided in `port/assets/fonts/` (gitignored), with a GDI stand-in
  when absent. `script_smoke` now drives `GameApp` and holds Down through text
  screens (their end detection lives in `Draw`, as in `Game.paint`).

- **M6b -- help pages and controls** (`game/help_pages`, `GameApp`): the
  five `getHelp*` page builders (classes, weapons, armour, spells, items) with
  their paged/scrolling screen (state 18), the overview and basic-controls
  text screens (23, 17), and the controls screen (state 5, key rebinding with
  the phone's keypad characters; digits 2/4/5/6/8 mirror the d-pad like
  `mapKey`). `--keys up,down,fire,softl,...,<digit>` drives a headless run
  for screenshots.

- **M6c -- inventory, shop, item logic** (`world/items`, `game/dialogue_screen`,
  `GameApp`): the equipment half of `ActorSystem` (`addItem`/`removeItem`,
  `canUseItem`, equip, `useConsumable`, `quaffPotion`, `equipFromString`,
  `setClass`, `initFromTemplate`, `recalcDerivedStats` with the per-class
  level-step tables) drives `DialogueScreen` (tabs, scrolling, tooltip box,
  horizontal text scroll) for the inventory (Arms / Armor / Items /
  Character) and the shop (Buy / Sell, prices, gold, class availability).
  Quick-use keys (potions, toggle special) work. The `*_cr` between-level
  scripts now run through the shop menu.

- **M7 -- combat, AI, projectiles, pickups, dungeon** (`world/combat`,
  `world/projectiles`, `world/dungeon`, `World`): `Combat::Update` is the whole
  per-frame `ActorSystem.update` (regen, poison, AI think/attack, teleporting
  monsters, floating text, buff expiry, corpse removal) over a `CombatHost`
  interface that `World` implements. `Attack`/`ApplyDamage` (dodge, block,
  armour soak, crits, XP, death script, loot roll), `GrantXp`/level-up messages
  and the class bonuses at levels 5/10/15/20, `UseSpecialAttack` (armour/attack/
  dodge buffs, summon, poison cloud, area magic, heal, bolt, cure), the fire-key
  melee fall-through of `checkZoneTiles`, and `LEVEL_UP_TO`. `Projectiles`
  keeps the original's 11 x 9 `short` pool (bolts, arrows, glow, hit and puff
  effects, `SPAWN_*PROJECTILE`, `CLEAR_PROJECTILE_AT`). Pickups: `PLACE_ITEM`,
  loot drops, the fire key picks up within 350 units, the "pick up" prompt.
  Actors draw the enemy health bar, floating damage text (green dodge, blue
  block) and status icons. `Dungeon` ports `generateDungeon` / `carvePath` /
  `pickWallTiles` (patch levels `l01_1r`, `l04_4r`, `l06_a/b` run it on the
  previous level's tile set, which `Unload` therefore keeps).
  Facts learned: `stepAwayFrom` walks *towards* the enemy; the projectile
  impact animation re-hits every 100 ms; `carvePath` can spin forever in the
  original when a branch target equals its start (guarded here).
  `combat_smoke` drops the player next to each level's nearest enemy (kills,
  XP, level-ups, damage taken); `dungeon_smoke` generates all spawn groups with
  8 seeds each and checks stairs are connected, then runs one in the world.
  Debug flags: `--then LEVEL [--script N]`, `--keys foe,hold`.

## Status

- **M8 -- save/load and packaging** (`GameApp::SaveGame/LoadGame`,
  `world/player_record`, `port/package.bat`): the original's RecordStore "ESO"
  record 1 is a file, byte-compatible in layout: 3 key bindings, sound flag,
  has-player flag, level path, then `ActorSystem.serialize` (big-endian stats,
  cml path, inventory with an equipped bit). Start-up restores settings and
  the player (`loadGame(false)`); the main/pause menus grow a "Load Game" item
  when a save exists, New Game asks before overwriting (state 16), the load
  prompt (state 14) re-enters the saved level, "Save Game" and the controls
  screen's Save write the record. Default file `%APPDATA%\OblivionPort\oblivion.eso`
  (`--save FILE`; headless `--dump` runs never touch it). `save_smoke` round-trips
  a levelled player. Packaging: `package.bat` builds Release with a static CRT
  and stages the exe + README in `dist/`; game data and Nokia fonts are the
  user's own (`extracted/`, `fonts/` next to the exe, or `--assets`/`--fonts`).
  No audio exists in the jar (the sound flag is stored, unused).

- **Modern controls** (`game/input_mapper`, `platform/win32/input_device`,
  `World::MoveAnalog/Attack/Interact`): free 8-direction walking relative to the
  screen (stick vector -> ground plane, `x = (sx+sy)/sqrt2, y = (sy-sx)/sqrt2`, so
  every direction walks at the same speed and slides along walls; the sprites
  still face the nearest of their four world directions), aimed attacks (mouse
  cursor or right stick choose the facing and the target, weighted by distance),
  separate attack and interact buttons, potion / toggle / inventory / menu
  buttons, XInput gamepad (dynamic load, hot-plug), menu navigation with
  auto-repeat from d-pad / stick / keys. `input_smoke` checks the mapper and the
  movement in a real level. The original keypad path is unchanged underneath.

- **Launcher and releases** (`src/launcher/`, `build_dist.bat`, `check_dist.ps1`,
  `.github/workflows/release-oblivion.yml`): the same "unzip and play" front end
  as Dawnstar and Stormhold, ported from Stormhold's. `Oblivion.exe` shows the
  key art (`assets/banner_source.png` -> `banner.png`, icon = the wordmark's "O"),
  asks for your own `TEST-Oblivion.jar` (unpacked into `data\`; a folder counts
  as the game when it has `startup.scr`, `startup2.scr` and `lang_0.txt`), takes
  an optional Nokia `Ceurope.gdr`, offers 2x/3x/4x windows, and starts
  `bin\oblivion_port.exe --assets data --fonts fonts` with `OBLIVION_USER_DIR`
  (`user\`: `oblivion.eso` save + `oblivion_port.log`) and `OBLIVION_SCALE`.
  It checks GitHub releases tagged `oblivion-v*` on start (a tag prefix keeps
  the three games' releases apart) and self-updates from the release zip; dev
  builds (`-dev` / `0.0.0-local`) never update. `launcher_smoke` (89 checks:
  banner decode, config, jar install on a synthetic jar, zip reader, version
  compare, release-list parser) needs neither the game nor a network. Cutting a
  release: `git tag oblivion-v0.1.0 && git push origin oblivion-v0.1.0`.

- **Display settings** (`graphics/backbuffer.h` views, `platform/win32/display`,
  `game/display_control.h`, the Settings menu, launcher Fullscreen button):
  modelled on the rac-j2me-decomp ports. The canvas keeps the original 208 rows
  and widens to the chosen aspect (Original / Auto / 4:3 / 16:10 / 16:9 / 21:9,
  176..554 columns); nothing is scaled, so sprites and HUD stay pixel-native.
  The playing field uses the full width (camera centres on it, HUD and soft-key
  labels hug the corners, message strip spans it); every 176-column screen
  (menus, text, inventory, shop, prompts, the script dialogue box) draws into a
  centred 176-wide *view* of the buffer (`Backbuffer::CenterView`), the bars
  beside it taking the screen colour. Borderless fullscreen (F11 / Alt+Enter),
  resizable window, Fit or Integer scaling, mouse aim mapped through the
  letterboxing. Settings item in the main and pause menus (Resolution, Display,
  Scaling, Back); values persist in `display.cfg`. The launcher's display row
  gained a Fullscreen button (`fullscreen=` in launcher.cfg -> `--fullscreen` /
  `--windowed`). `display_smoke` covers the aspect table, views, camera
  centring, column-blank menus and the Settings menu; `--width N` renders
  headless at any canvas width.

## Status: complete -- v1.0.0

**Oblivion Remastered 1.0.0 is the first stable release** (`oblivion-v1.0.0`).
The port is feature-complete against the original's engine and all 12 levels
are playable start to finish -- boot menus, class choice, cutscenes and
dialogue, combat, levelling, spells, inventory, shops, the random dungeons,
save/load and the end credits -- on top of the PC additions (modern keyboard,
mouse and gamepad controls, widescreen, borderless fullscreen, the
self-updating launcher). There are no open milestones: the project is done.

Future updates are still possible -- bug fixes from player reports, or polish
that turns up -- and would ship as `oblivion-v1.x.y` releases the launcher
picks up by itself. Bug reports: attach `user\oblivion_port.log`.

Open questions from the reverse-engineering docs are settled (see
`CLASS_MAP.md`): `table6` = pickup definitions, `pairTable` = shop stock, the
`END_LEVEL` / `GENERATE_DUNGEON` operands, and the meaning of states 4 and 9.
The level-1 black vertical bars are the prison-cell bars (thin dark poles with
light glints, standing round the prisoners). The hands-on play-through of all
12 levels is done; the bugs it turned up were fixed in 0.1.1.
