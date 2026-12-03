# Apple Music UI redesign — project status

> Last updated: **2026-11-01** (Asia/Kolkata)
>
> Branch: `apple-ui` · rollback tag: `stable-pre-apple-ui-20261031`
> Baseline commit: `8eef02b` (pre-redesign `master`)
> Current milestone: `7dae334` (Phases 2–5 + polish)
> Final tag: `apple-ui-v1` (this docs commit)

This file is the single source of truth for the Apple Music-inspired GTK3
redesign. It records the baseline, the phase plan, the rollback points, and
the verification results. Keep it current as each phase lands.

---

## 1. Scope and non-goals

**Goal:** make the local Lollypop 1.4.48 GTK3 application feel like Apple
Music's desktop app while keeping every native playback, queue, MPRIS,
library and lyric feature working.

**In scope**

- Dark-only visual language (no light mode).
- Local library only. No Apple account, streaming, Browse, Radio or web view.
- Apple-style bottom playback bar built from native Lollypop player widgets.
- Adaptive accent taken from the machine wallpaper (album-art accent for the
  album page hero and the now-playing panel).
- Google Sans Flex typography when installed, with a safe fallback stack.
- Keep the visualizer, lyrics, queue and fullscreen experience.
- Runtime hooks only; `window.py` remains the only system-file patch.

**Non-goals / hard constraints**

- Do not fork Lollypop or add a web wrapper.
- Do not break the native headerbar fallback: if the bottom bar cannot be
  constructed, the original headerbar transport stays visible.
- Do not remove library functionality in the name of visual minimalism.
- Do not require network access for theming. Wallpaper/album extraction and
  Matugen/Wallust files are read locally.

---

## 2. Baseline (before redesign)

- Lollypop 1.4.48, GTK 3.24.52, PyGObject 3.58.1, Python 3.14.8.
- `window.py` bootstrap + 3-pane injection patch applied; pristine backup valid.
- `scripts/doctor.py`: **PASS 19/19**.
- Baseline screenshot:
  `backups/apple-ui-20261031/screenshots/baseline-lollypop.png`
- Baseline visual state: purple/accent-tinted Songs mosaic hero, stacked
  right panel (artwork → metadata → media/visualizer → lyrics → queue), and
  playback controls in the headerbar.

### Safety snapshot

`backups/apple-ui-20261031/` contains copies of every UI file expected to
change, the patched system `window.py`, the current GTK CSS, and a
`SHA256SUMS` manifest. The pre-change git state is also recoverable from tag
`stable-pre-apple-ui-20261031`.

---

## 3. Phase plan and status

| Phase | Scope | Status | Rollback point |
| :--- | :--- | :--- | :--- |
| 0 | Safety: tag, branch, backups, baseline, status file | **Done** | `stable-pre-apple-ui-20261031` |
| 1 | Apple dark theme tokens + wallpaper accent provider | **Done** | `phase-1-theme-accent` |
| 2 | Sidebar, top bar and album-page hero | **Done** | `phase-2-shell` |
| 3 | Apple-style bottom playback bar | **Done** | `phase-3-player-bar` |
| 4 | Library pages (Songs, Albums, Artists, Playlists) | **Done** | `phase-4-library` |
| 5 | Fullscreen, mini player, tabbed right panel | **Done** | `phase-5-details` |
| 6 | Optional desktop integration polish | **Deferred** | `phase-6-desktop` |
| 7 | Docs, tests, final tag | **In progress** | `apple-ui-v1` |

Phases 2–5 share commit `7350bc5` because they all touch
`ui/widget_injector.py`; each phase still has its own tag for a fast rollback.
Earlier phases are independent commits.

---

## 4. Commit log

| Phase | Commit | Summary |
| :--- | :--- | :--- |
| 0 | `ba35caf` | Baseline tag, backups, status file |
| 1 | `c1d4618` | Apple dark base theme + wallpaper accent provider |
| 2 | `7350bc5` | Sidebar/top-bar classes + album hero gradient |
| 3 | `7350bc5` | Native bottom player bar + headerbar minimization |
| 4 | `7350bc5` | Songs library header simplification + wallpaper accents |
| 5 | `7350bc5` | Lyrics / Up Next tabs, fullscreen and mini-player hooks |
| 5b | `a17d4bc` | Player-bar completeness fallback + tab heading cleanup |
| 5c | `7dae334` | Sidebar Songs icon/selection, album-hero palette URI, mini-player fallback |

---

## 5. What changed

### Theme and accent

- `ui/theme_generator.py` is now a dark-only Apple Music-inspired GTK3 base:
  true-black canvas, graphite sidebar, elevated cards, pill primary actions,
  circular transport controls, thin scrollbars and Google Sans Flex.
- `ui/accent_provider.py` resolves the shell accent from the current
  wallpaper, then Matugen, then Wallust, then `#0A84FF`. The current wallpaper
  resolves to `#C23D5C` `(194, 61, 92)`.
- `AmbientStyler` now owns only the wallpaper accent points (selection, focus,
  primary actions, scrubber, bottom player bar). It no longer paints the
  window with the current album background.
- `PageStyler` applies wallpaper accents to the Songs page.
- `PaletteStyler` still applies album-art colors to the right panel and album
  hero, as requested. The banner artwork URI is converted to a filesystem
  path before palette extraction, so the hero gradient actually follows the
  album cover instead of the neutral fallback.

### Shell and hero

- `ui/apple_shell.py` decorates the native sidebar and toolbar at runtime.
- `AlbumBannerWidget.populate` is monkeypatched once: a gradient overlay is
  inserted below the native banner content and tinted from the album cover.
- The hero title, artist, metadata, cover and action box receive Apple-style
  classes. The overlay is pass-through and never blocks clicks.
- The injected sidebar Songs row gets a music-note icon and is selected while
  the Songs page is active; it is unselected when navigating to an album.
- Sidebar separator rows are transparent, matching Apple Music’s quiet
  sidebar instead of drawing a gray pill between sections.

### Bottom player bar

- `ui/player_bar.py` attaches a 78px native transport bar at grid row 2.
- It reuses `ArtworkPlayerWidget`, `LabelPlayerWidget`,
  `ProgressPlayerWidget` and `ButtonsPlayerWidget`, so seeking, previous/next,
  play/pause, shuffle, repeat, volume and MPRIS remain native.
- The headerbar’s info/title/transport buttons are hidden only after the bar
  has been successfully parented. The installer verifies that the native
  transport/progress/shuffle/repeat widgets were actually created; if any are
  missing it destroys the partial bar and leaves the native headerbar
  untouched.
- The bar hides whenever Lollypop’s native mini player is visible, including
  the folded mini-player mode, so transport controls are never duplicated.
- Lyrics, Up Next and Fullscreen buttons open the corresponding native view.

### Library and detail panel

- The Songs page is now a large “Songs” header with a count, Play and Shuffle.
  The legacy mosaic and extra transport controls remain alive but hidden.
- The right panel is a now-playing card plus `Lyrics` / `Up Next` tabs. The
  visualizer remains in the card.
- Existing fullscreen lyrics, synced/word-fill lyrics and mini-player hooks
  are retained.

---

## 6. Verification

Run after every phase:

```bash
cd ~/Projects/lollypop-extension
python3 scripts/doctor.py
python3 scripts/preview_offscreen.py /tmp/opencode/apple-theme.png
python3 scripts/preview_right_panel.py /tmp/opencode/apple-panel.png
python3 scripts/preview_album_hero.py /tmp/opencode/apple-hero.png
```

Live smoke test:

```bash
LOLLYPOP_EXT_DEBUG=1 lollypop   # watch for [Lollypop Extension] errors
```

Minimum live checks: playback starts; play/pause, previous, next, seek,
shuffle, repeat, volume and MPRIS still work; right panel opens/closes;
lyrics and queue still populate; fullscreen still opens; mini player still
opens; no CSS parse warnings in the terminal.

### Current results

- Baseline doctor: **PASS 19/19**.
- Final doctor after Phases 1–5: **PASS 19/19**.
- `preview_offscreen.py`: **RENDER OK**, 1440×722.
- `preview_right_panel.py`: **RENDER OK**; notebook tabs visible.
- `preview_album_hero.py`: **RENDER OK**; gradient and hero typography visible.
- Live restart with `LOLLYPOP_EXT_DEBUG=1`:
  - `Bottom player bar installed: visible=True alloc=1252x78`.
  - Window grid contains `PlayerBar name='apple-player-bar' visible=True
    mapped=True alloc=1248x78`.
  - Headerbar `ToolbarInfo`, `ToolbarTitle` and `player_buttons` are hidden;
    the back button and toolbar end actions remain visible.
  - Right panel `Notebook name='right-panel-tabs'` is mapped.
  - Songs page hero is mapped at 663×163 with previous/next/repeat hidden.
  - No Python traceback, GTK-CRITICAL, CSS rejection or extension error in the
    debug log.
- MPRIS smoke test: `lollypop -t` toggled `Playing → Paused → Playing`;
  `org.mpris.MediaPlayer2.Lollypop` Volume set/get worked.
- Live album page: hero cover/title/actions and album-art gradient render at
  full width; the injected Songs row is no longer selected after navigating
  to an album.
- Live folded window: the native mini player is shown and the custom bottom bar
  hides; unfolding restores the bottom bar. The folded callback no longer
  raises `TypeError`.
- Live full-window screenshot: `/tmp/opencode/live-hero-palette2.png`.
- Final live restart has no extension/GTK/CSS tracebacks; MPRIS play/pause
  still toggles `Playing → Paused → Playing`.

---

## 7. Rollback

Fast rollback to the last known-good pre-redesign state:

```bash
cd ~/Projects/lollypop-extension
git switch master
# or, if staying on the branch:
git reset --hard stable-pre-apple-ui-20261031
```

Roll back only the shell/player/library work (Phases 2–5):

```bash
git reset --hard phase-1-theme-accent
```

Roll back only the theme/accent work:

```bash
git reset --hard phase-0-safety
```

Restore a single backed-up file:

```bash
cp backups/apple-ui-20261031/ui/theme_generator.py ui/theme_generator.py
```

Restore the system Lollypop patch (only if the bootstrap/injection is damaged):

```bash
make restore
make patch
```

The backup tree is intentionally untracked by git so it survives branch
operations and `git clean` of tracked files.
