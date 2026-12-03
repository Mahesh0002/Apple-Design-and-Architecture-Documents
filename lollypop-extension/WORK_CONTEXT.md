# Working Context & Change Log

> **Read this file before resuming work.** It is the handoff document for this
> project: current state, design decisions, known bugs, setup changes, and the
> session log. Update it at the end of every work session.
>
> Last updated: **2026-10-31** (Asia/Kolkata)
> Companion docs: [`README.md`](README.md) (quick start),
> [`Lollypop_Extension_Tracker.md`](Lollypop_Extension_Tracker.md) (original
> roadmap), [`backups/README.md`](backups/README.md) (restore safety).

---

## 1. Project goal

Build a decoupled extension for the Lollypop music player that adds:

1. A modern GTK **Now Playing side panel** (artwork, metadata, visualizer,
   lyrics, queue) without forking Lollypop.
2. A **metadata/artwork/lyrics backend** for a local FLAC library
   (MusicBrainz, iTunes, Deezer, LRCLIB, AcoustID).
3. Eventually, ambient theme updates and background automation.

Target environment: **Arch Linux + Hyprland**, GTK 3.24, Python 3.14,
Lollypop 1.4.48.

---

## 2. Verified environment (2026-10-24)

| Item | Value |
| :--- | :--- |
| OS / session | Arch Linux, Hyprland (Wayland), `DISPLAY=:1`, `WAYLAND_DISPLAY=wayland-1` |
| System Python | `/usr/bin/python3` -> **3.14.8** |
| GTK | **3.24** (PyGObject from system packages) |
| Lollypop | **1.4.48-1** (`/usr/bin/lollypop`) |
| Lollypop package dir | `/usr/lib/python3.14/site-packages/lollypop` (**namespace package**, no `__init__.py`) |
| pip | not installed system-wide; **uv 0.13.5** is available |
| Project venv | `.venv` created with `uv venv --python /usr/bin/python3 --system-site-packages` |
| Git branch | **`master`** (the stage-* branches in the old tracker do not exist) |

All runtime imports work in `.venv`:
`gi` (GTK 3.24), `requests`, `mutagen`, `PIL`, `acoustid`,
`musicbrainzngs`, `watchdog`, `cairo`.

Arch packages used:
`python-gobject`, `python-requests`, `python-mutagen`, `python-pillow`,
`python-acoustid`, `python-musicbrainzngs`, `python-watchdog`, `python-cairo`.

---

## 3. Repository layout and current role of each file

```
backend/
  api_fetcher.py      MusicBrainz / iTunes / Deezer / LRCLIB client
  main.py             FLAC organizer/tagger CLI (tree traversal, artwork, tags)
  download.py         Apple/iTunes metadata + yt-dlp download + organizer CLI
  lyrics_batch.py     Batch LRCLIB lyrics fetcher for ~/Music (untracked/WIP)
  fingerprinter.py    AcoustID/fpcalc smoke test
  cache/              Downloaded artwork cache (currently tracked in git)
daemon/               Empty; reserved for Stage 3 watcher/systemd units
scripts/
  doctor.py           Read-only health check (added 2026-10-24)
  music.sh            Shared `music` shell function for bash and zsh
ui/
  patcher.py          Applies/removes the system window.py patch (WIP/new)
  widget_injector.py  The right-side Now Playing panel (WIP, ~1150 lines)
  color_extractor.py  Palette extraction + panel CSS + ambient accent layer
  theme_generator.py  Neutral static gtk.css base generator (colour-free)
  dbus_listener.py    LEGACY/unused (was: MPRIS -> gtk.css ambient block)
  gtk_reloader.py     LEGACY/unused (was: gsettings theme toggle hack)
  patcher_fullscreen.py  Optional visualizer injection into fullscreen.py
  checkList.txt       UI/UX design specification (not code)
backups/
  window.py.1.4.48.pristine     Verified original (pacman package)
  fullscreen.py.1.4.48.pristine Verified original
  SHA256SUMS
reference-source/     Read-only Lollypop upstream source (gitignored)
```

---

## 4. How the integration works

### 4.1 Patch chain

1. `ui/patcher.py` (run with `sudo`) edits the **system file**
   `/usr/lib/python3.14/site-packages/lollypop/window.py`:
   - inserts a bootstrap import block after the `Gtk` import;
   - inserts a call to `widget_injector.install_right_panel(...)` immediately
     after `self.__vgrid.add(self.__container)` inside `Window.setup()`.
2. `install_right_panel()` wraps the existing content container and a
   `Gtk.Revealer` in a horizontal box, so Lollypop becomes a 3-pane window.
3. A toolbar toggle button opens/closes the panel. If no toolbar is available,
   the panel defaults to open.

Marker strings used by both apply and remove:

```
# LOLLYPOP EXTENSION PATCH START / END
# LOLLYPOP EXTENSION 3-PANE INJECTION START / END
```

`ui/patcher.py` is idempotent: it strips any existing marker blocks, then
re-applies them and syntax-checks the result before the atomic write.

### 4.2 Panel internals (`ui/widget_injector.py`)

- Reads the current track from `lollypop.define.App().player.current_track`.
- Connects to player signals for track/status changes.
- Loads artwork and lyrics on a `ThreadPoolExecutor` worker thread:
  embedded tag art -> sidecar `cover.jpg`/`folder.*` -> backend
  `api_fetcher` (network).
- Lyrics: FLAC/ID3/MP4 tags -> local cache -> LRCLIB via backend.
- Palette extraction runs in the worker; GTK updates are marshalled back with
  `GLib.idle_add`.
- `color_extractor.PaletteStyler` owns one screen-level `Gtk.CssProvider` and
  applies **panel-scoped** CSS (`#right-panel ...`).
- Includes a cairo visualizer (`SimpleVisualizer`) and queue list.

### 4.3 Theming path (two layers - see section 7.1)

Theming is split into a **static file layer** and an **in-process accent layer**:

| Module | Scope | Applied by | Priority |
| :--- | :--- | :--- | :--- |
| `ui/theme_generator.py` | neutral base: geometry, type, motion, greys | `~/.config/gtk-3.0/lollypop-base.css` (`make theme`), imported by the Matugen-managed `gtk.css` | USER (800) |
| `ui/color_extractor.py` | accent-dependent rules only | `AmbientStyler` screen provider | USER + 1 (801) |

`theme_generator.generate_global_base_css()` writes no colours, so re-running
`make theme` cannot clobber the accent layer (which is never written to disk).
`color_extractor.generate_global_accent_css()` is loaded in-process on every
track change by `AmbientStyler`, registered one priority above the file so it
wins on ties. The in-process providers use `add_provider_for_screen` — widget-
context providers do not order priority correctly for descendants in GTK3.

Legacy note: `dbus_listener.py` used to import `generate_gtk_css` from
color_extractor and write panel-only CSS into `gtk.css`; that was the old main
theming bug, now resolved (see 7.1). Both it and `gtk_reloader.py` are unused.

### 4.4 Runtime paths

| Path | Contents |
| :--- | :--- |
| `~/.cache/lollypop-extension/artwork/` | Embedded artwork extracted from tracks |
| `~/.cache/lollypop-extension/online-artwork/` | Downloaded artwork |
| `~/.cache/lollypop-extension/lyrics/` | Cached lyrics |
| `~/.local/share/lollypop-extension/lyrics-backups/` | Backups made by `lyrics_batch.py` |
| `~/.config/gtk-3.0/gtk.css` | Global GTK CSS (theme generator / listener) |
| `~/.local/share/lollypop/lollypop.db` | Lollypop library DB |

---

## 5. Current state (end of 2026-10-24 session)

### System patch

- `window.py` **is patched** with exactly one bootstrap block and one panel
  block; syntax is valid. `python3 ui/patcher.py --status` reports:
  - Lollypop `1.4.48`
  - bootstrap patch: applied
  - panel patch: applied
  - syntax: OK
  - pristine backup: OK (`backups/window.py.1.4.48.pristine`)
- `pacman -Qkk lollypop` reports **only `window.py` altered** (expected while
  patched).
- Fullscreen patch is **not applied** (`fullscreen.py` is still pristine).

### Backup landmine found and fixed

The old backup
`/usr/lib/python3.14/site-packages/lollypop/window.py.extension-original.bak`
was **22 KB and contained 4 patch markers** - it was not an original at all.
The old `patcher.py --restore` would have restored a patched/broken file.

A verified pristine copy was extracted from
`/var/cache/pacman/pkg/lollypop-1.4.48-1-any.pkg.tar.zst` and stored at
`backups/window.py.1.4.48.pristine`
(sha256 `df392fe3a502403523b4dcaf1821b5f0500d72e43eab652e25f0e8f25419dbf2`).
The patcher now ignores any backup containing markers.

### Runtime UI

- The theming system is **active in two layers**: `~/.config/gtk-3.0/gtk.css`
  is the neutral static base from `ui/theme_generator.py` (colour-free), and
  the track-reactive accent layer is applied in-process by
  `color_extractor.AmbientStyler` (screen provider at USER + 1).
- `dbus_listener.py` and `gtk_reloader.py` are **not running** and unused.
- Lollypop was tested live after the latest theme rework: clean startup, no
  new CSS warnings, and accent retint verified across albums (Gorillaz
  `182,106,84`, Arctic Monkeys `126,136,139`).
- `scripts/doctor.py` result: **PASS**, 0 fail (18 ok/info, 1 informational
  warn about legacy listener/reloader).

### Git state

Branch `master`, no commits made during this session. Working tree contains
the user's existing WIP plus this session's setup files.

- Modified tracked files: `README.md`, `.gitignore`, `backend/api_fetcher.py`,
  `backend/main.py`, `ui/color_extractor.py`, tracked `.pyc` files.
- New/untracked: `backups/`, `scripts/doctor.py`, `Makefile`,
  `requirements.txt`, `WORK_CONTEXT.md`, `backend/lyrics_batch.py`,
  `ui/patcher.py`, `ui/widget_injector.py`, `ui/theme_generator.py`,
  `ui/dbus_listener.py` (tracked, unchanged), `ui/gtk_reloader.py`,
  `ui/patcher_fullscreen.py`, `ui/checkList.txt`, plus `.bak` / `.before-fix`
  copies.
- Repo hygiene issue: `backend/__pycache__/*.pyc`, `ui/__pycache__/*.pyc`, and
  `backend/cache/*.jpg` are **tracked**. `.gitignore` now ignores these paths
  for future files, but tracked files stay tracked until removed from the
  index.

---

## 6. Changes made in this session (2026-10-24)

### Setup / safety

1. **Created `backups/`**
   - Extracted and hash-verified `window.py.1.4.48.pristine` and
     `fullscreen.py.1.4.48.pristine` from the pacman package cache.
   - Added `backups/SHA256SUMS` and `backups/README.md`.
   - Confirmed the old system `window.py.extension-original.bak` is corrupt
     (contains markers) and must not be used.
2. **Hardened `ui/patcher.py`**
   - Target is derived from `importlib.util.find_spec("lollypop")` instead of
     a hardcoded `/usr/lib/python3.14/...` path. Handles Arch's namespace
     package (`spec.origin is None`).
   - Version from `importlib.metadata`, falling back to `pacman -Q lollypop`.
   - Backup path is project-local and versioned:
     `backups/window.py.<version>.pristine`.
   - New `ensure_backup()` only accepts marker-free, parseable files;
     bootstraps from `backups/`, `window.py.bak`, or an unpatched target.
   - `restore()` refuses a backup containing extension markers.
   - Added `--status` (works without root).
   - `EXTENSION_DIR` is now relative to the checkout, not hardcoded.
   - Sandbox-tested apply -> re-apply (no duplicate markers) -> restore
     (result is pristine).
3. **Created `scripts/doctor.py`** - read-only checks for Python, venv,
   dependencies, project files, syntax, Lollypop/package paths, patch markers,
   patch extension path, backup validity, fullscreen state, gtk.css state,
   listener/reloader processes, Lollypop process, runtime dirs, and pacman
   integrity. Exits non-zero only on `[FAIL]`.
4. **Created `.venv`** with system site-packages. This matters because
   PyGObject is installed through pacman, not pip.
5. **Added project scaffolding**
   - `.gitignore` (pycache, `.venv`, cache, manual `.bak` copies; keeps
     `backups/` tracked).
   - `requirements.txt` documenting Arch package equivalents.
   - `Makefile` with `setup`, `doctor`, `status`, `patch`, `restore`,
     `lollypop`, `listener`, `reloader`, `theme`.
   - Replaced the empty `README.md` with a real quick-start and safety notes.
   - Added this `WORK_CONTEXT.md`.

### Deliberately not changed

- Did not re-run `sudo ui/patcher.py` (installed patch was already current).
- Did not apply the fullscreen patch.
- Did not start Lollypop, the DBus listener, or the reloader.
- Did not modify `ui/theme_generator.py`, `ui/dbus_listener.py`, the backend
  logic, or `Lollypop_Extension_Tracker.md` during the setup pass.  The later
  right-panel pass below did modify `ui/widget_injector.py` and
  `ui/color_extractor.py`, and the 2026-10-25 theme rework (section 10) later
  rewrote `ui/theme_generator.py` and extended `ui/color_extractor.py`.
- Did not delete or "clean up" the user's `.bak` / `.before-fix` files.
- Did not commit anything to git.

### Right panel fixes (later pass, 2026-10-24)

**Root cause of the blank album grid**

- `install_right_panel()` changed panel width and queue height with
  `set_size_request()` **inside the window's `size-allocate` handler**.  That
  re-enters GTK's allocation cycle; Lollypop's album view (and its
  `GtkFlowBox`) could be left at `1x1` until an unrelated relayout such as
  opening the header menu.
- Fix: the handler now records the latest allocation and applies size changes
  from a `GLib.idle_add()` callback **after** allocation has finished.  The
  earlier `kick_layout()` timer workaround was removed.
- `AlbumArtwork` had the same anti-pattern (setting its square height from its
  own `size-allocate`); that request is now deferred too.

**Panel layout and styling**

- Metadata background removed: `#right-panel-track-info` is transparent,
  with no border/radius, while retaining 8px padding.
- Every section keeps an 8px inset: artwork and media use 8px frame borders;
  metadata, lyrics and queue use 8px CSS padding.
- Reduced the gap between panel sections from 8px to 4px.
- Reduced the media block to a fixed 112px content height (was 150px minimum
  plus expandable); progress/buttons spacing is 4px.
- Lyrics now explicitly expands to fill the remaining panel height; the queue
  stays at the bottom with its 12% height constraint.
- Visualizer/controls remain in a `Gtk.Overlay`; real GStreamer spectrum data
  is used when available, with a synthetic fallback.

**Verification**

- Clean startup: album `FlowBox` allocated `1649x930`, album children
  `222x280`; no 1px allocation and no layout kick.
- Metadata log reported the correct title/artist/album.
- Physical pointer click on the overlaid play button: `Playing -> Paused ->
  Playing`.
- `py_compile` passed; `scripts/doctor.py` reported PASS, 0 failures.
- Backups of the pre-fix files:
  `backups/widget_injector.py.pre-layout-fix-20261024-170553` and
  `backups/color_extractor.py.pre-layout-fix-20261024-170553`.

### Right panel alignment pass (2026-10-24, later)

Normalised every section to one grid so nothing lines up inconsistently:

- All five sections (artwork, metadata, media, lyrics, queue) now sit 8px in
  from the panel edges via widget margins; the old `set_border_width()` hack
  on artwork/media frames was replaced with real child margins.
- Every section keeps 8px internal padding, so all content columns start at
  the same x (verified: metadata text and lyrics heading both at panel+17px).
- Queue card got an 8px bottom margin instead of touching the window edge.
- Metadata line spacing restored to 4px (was cramped at 2px).
- Playback buttons: the native button box expands its three buttons, which
  had turned them into three full-width pills.  The row is now a fixed
  192px (3x64) group centered under the progress bar.
- Visualizer contrast: the artwork accent is blended 50% toward white before
  drawing, so the graph no longer disappears into a card tinted with the
  same accent.  Fill alpha 0.16, edge line 0.78 alpha / 1.5px, blur
  downscale 2, auto-gain target 0.62.
- Media block: 116px content height inside the 8px-padded card.
- Verified live with the panel open: cards share identical edges, compact
  centered buttons, visible graph; no tracebacks; `py_compile` and
  `scripts/doctor.py` PASS.

### Visualizer: backdrop layout + de-skew (2026-10-24, final)

The graph was structurally left-skewed — it always peaked at the bass edge,
and a phantom hump lingered at the left when nothing was playing.

Root causes, all in `SimpleVisualizer`:

1. GStreamer `spectrum` reports dB; mapping an 80dB window linearly leaves
   bass bands at ~0.5-0.9 and treble at ~0.02-0.15.
2. The "mild curve" was `level ** 1.35`, which **suppresses** small values
   far more than large ones (0.1 -> 0.045, 0.8 -> 0.74) — it deepened the
   skew instead of correcting it.
3. Auto-gain normalised against the absolute max, which is almost always a
   bass band, so treble stayed invisible.
4. On pause, all points decayed at the same slow rate; since bass points
   were largest, the last visible remnant was a left-weighted hump.

Fixes:

- `_on_spectrum_message()`: curve is now `level ** 0.7` (a root, which lifts
  quiet/treble bands).
- `_apply_spectrum()`: per-band tilt `0.35 + 1.30 * i/(n-1)` compensates the
  natural bass-heavy rolloff; a noise gate zeroes values below 0.04 so room
  noise/quiet intros cannot be amplified into a phantom hump.
- Gain now normalises against the 90th percentile instead of the max, is
  capped at 2.0, and does not boost at all below a 0.08 reference.
- `_tick()`: when `live` is False the decay factor is 0.38 (vs 0.14), so the
  graph settles to a flat line in ~0.5s instead of ~1.5s.

Layout restored to the requested design: `media_area` is a `Gtk.Overlay`
again — the visualizer is the main child filling the whole card, and the
native progress bar + buttons are stacked on top via `add_overlay()` with
`set_overlay_pass_through(False)` (controls stay clickable).  The separate
38px strip and `VISUALIZER_HEIGHT` are gone.  Controls keep the semi-opaque
dark CSS (`rgba(18, 18, 26, 0.65)`) so they stay readable over the graph.

Verified live: first spectrum frame now reads ~`[0.7, 0.73, 0.68, 0.5, ...]`
across bands instead of a bass-only spike; the curve spans the full card
width behind the controls; the silence frame at pause is gated to
`target_max=0.0`.  `py_compile` and `scripts/doctor.py` PASS.

### Songs feature: library-wide list of all songs in `~/Music` (2026-10-28)

Goal: mirror the album-browser concept for songs — a full main-content page
that lists every song available in the music library, tap-to-play.

- **Backend** (`backend/main.py`):
  - New `list_songs(music_dir=None)` — read-only walk of the library folder
    (`~/Music` by default), one dict per FLAC with resolved artist/album/title,
    track number, duration and local sidecar artwork path. No tagging, no
    artwork downloads, no writes; sorts by artist → album → track number.
  - New CLI: `python backend/main.py --list-songs [--json]` (currently finds
    38 songs in the local library).
- **UI** (`ui/widget_injector.py` + `ui/color_extractor.py`):
  - New `SongsPage(LollypopView)` — a full-page browser added to Lollypop's
    main `StackContainer`, with an accent-tinted hero (four-up library mosaic,
    eyebrow, large "Songs" title, live count and controls), a `TITLE / ALBUM /
    TIME` column header and a scrollable `Gtk.ListBox` of `_SongRow`s. The page
    refreshes asynchronously when opened and is history-compatible
    (`args == {}`, `sidebar_id == -999`) so the native Back button can return to
    it.
  - Rows: number, rounded artwork thumb (sidecar `cover.*`/`folder.*` or a
    placeholder), title, artist/album columns and duration; the active song is
    highlighted with an accent wash and play marker. Activating a row plays
    that song and queues the whole page through
    `App().player.play_track_for_albums(...)` so native next/previous, shuffle
    and repeat continue through the Songs list. Track ids are resolved via the
    DB URI lookup
    (`App().tracks.get_id_by_uri(GLib.filename_to_uri(path))` — see the
    debug-pass note below for why `urllib.parse.quote()` must not be used).
  - The page action bar mirrors Lollypop's global playback settings:
    previous / play-pause / next, a shuffle toggle backed by the `shuffle`
    GSettings key, and a repeat button cycling `none → all → track` through
    the `repeat` key. Player, status and settings signals keep the controls
    and the playing row in sync when playback changes from the native toolbar.
  - The right panel no longer contains a Songs section; its section order is
    artwork, info, media, lyrics, queue. Opening the panel no longer triggers
    a library scan.
  - Page CSS lives in `generate_panel_css` under `#songs-page` (hero, mosaic,
    column header, action bar, rows and labels), reusing the track palette.
  - **Left-panel wiring:** `install_right_panel()` now also calls
    `_inject_songs_sidebar_row()`, which inserts a "Songs" `SelectionListRow`
    into Lollypop's native sidebar listbox directly below the "Albums" row
    (`Type.ALL`) and calls `_show_songs_page()` on activation.  The row id is
    the extension sentinel `-999`, which Lollypop's own sidebar handler
    ignores.  Because Lollypop populates the sidebar asynchronously, insertion
    is deferred (idle + short retry + sidebar `populated` signal) and is
    repeated after every repopulation.

### Songs debug pass (2026-10-28)

Three runtime bugs found by running the extension against the real library
(38 FLACs) and Lollypop 1.4.48:

1. **Invisible song rows.** The Songs list runs on the GTK main loop *after*
   the view has been shown, but only the empty-state row called `show_all()`;
   real `_SongRow`s stayed `visible=False / alloc=1x1`.  Fixed by calling
   `row.show_all()` after adding each row.  Regression test: build the page,
   show it, then populate → 38/38 rows visible, mapped and allocated.
2. **Playback lookup failed for most filenames.** `_play_song()` built the URI
   with `urllib.parse.quote()`, which percent-encodes characters where
   `GLib.filename_to_uri()` does not (apostrophes, parentheses, `!`, `*`, …).
   Only 17/38 DB URIs matched.  Fixed to use
   `GLib.filename_to_uri(os.path.abspath(path), None)`; 38/38 match.
3. **Songs row inserted at the wrong place (or lost).** The immediate
   insertion at `Window.setup()` ran before the sidebar's async population, so
   it landed at index 0 and native rows were appended after it; later
   repopulation also destroyed it.  Fixed with deferred/idempotent insertion
   anchored to `Type.ALL`, re-insertion on the sidebar `populated` signal, and
   a one-time activation handler.

Also fixed while in the backend: `sanitize_filename()` now strips literal
backslashes (`r'[\\/*?:"<>|]'`), and `list_songs()` sorts track numbers
numerically (`"2" < "10"`, `"3/12"` parsed as 3) instead of lexicographically.

### Quickshell ports: cava visualizer, M3 progress bar, seeded palette (2026-10-24)

Three behaviours ported from the user's Quickshell look (`end4-pC`).  The
port was approved before implementation.  Backups taken first:
`backups/widget_injector.py.pre-quickshell-port-20261024-185551` and
`backups/color_extractor.py.pre-quickshell-port-20261024-185551`.

**A. cava-backed visualizer** (`CavaFeed`, `ui/widget_injector.py`)

cava is now the primary data source; the GStreamer `spectrum` path is only
a fallback when cava is unavailable, and a synthetic wave remains as the
last resort.  cava does the FFT, autosens normalisation and noise reduction
itself, so the old dB→linear tilt/gate/gain correction is bypassed for the
cava path — this is what made Quickshell's graph look balanced.

- Config: `scripts/cava_config.txt` (port of Quickshell's
  `raw_output_config.txt`) — 50 bars, 60fps, `autosens=1`,
  `noise_reduction=20`, raw ASCII `;`-separated output, values 0..1000.
  `CavaFeed.available` also accepts the Quickshell copy as a fallback path.
- Lifecycle mirrors Quickshell's `running:` binding: cava starts on play
  **and** map, and is SIGTERMed on pause / unmap / destroy, so no orphan
  process keeps capturing the sink.  Verified: play→pause→play cycles
  produce one live cava, and `status=15` (SIGTERM) on stop.
- Frames arrive on the GLib main loop via `GLib.io_add_watch` and are
  resampled 50→64 points, then scaled to `max_value`.
- **Two bugs found and fixed while testing** (both would have silently
  dropped every frame):
  1. `GLib.spawn_async()` in this PyGObject is plain `g_spawn_async` — it
     returns `(pid, None, None, None)` and creates **no pipes**, so cava
     output leaked to the terminal.  `GLib.Subprocess` and
     `SpawnFlags.STDOUT_PIPE` do not exist here.  Fixed by using
     `GLib.spawn_async_with_pipes()` (which *does* return the stdout fd)
     with `STDERR_TO_DEV_NULL`; `SpawnFlags.SEARCH_PATH` is **not** needed
     because an absolute `shutil.which("cava")` path is passed.
  2. cava terminates every frame with a trailing `;`, so
     `split(b";")` yields an empty final element and `float(b"")` raised
     `ValueError`, discarding 100% of frames.  Fixed by filtering empty
     segments — exactly what Quickshell's QML does with
     `.map(parseFloat).filter(!isNaN)`.

**B. Material 3 progress bar** (`MiniProgressBar`, `ui/widget_injector.py`)

Replaces Lollypop's native `ProgressPlayerWidget` inside the right panel
(the native `ButtonsPlayerWidget` is kept).  Modelled on Quickshell's
`StyledProgressBar.qml`: a 4px pill track with an accent fill and a small
dot at the fill's leading edge, plus compact elapsed/total labels rendered
with tabular numerals (`font_features='tnum'`) so digits do not jitter.

- 280x16 allocation (was ~36px tall), so the media block got shorter.
- Displayed value eases toward the real position (66ms tick, `EASE=0.22`)
  so the fill glides instead of jumping once a second.
- Click/drag seeks; scroll or trackpad swipe nudges +/-5s, clamped like the
  native widget.  `RightPanel` gained `_seek_to()`, `_player_position_ms()`
  and `_player_duration_ms()` helpers.
- Accent is fed from the palette in `_apply_palette()`, so the bar tracks
  the album colour.  CSS for `#right-panel-progress` /
  `#right-panel-progress-time` added in `ui/color_extractor.py`.
- Verified live: position advances, duration reads 280.5s, an external
  `playerctl position 60` is followed by the bar easing down to it, and
  the accent updates on a track change.

**C. Palette seeding** (`ui/color_extractor.py`)

ColorThief is gone (it was only ever an optional guarded import, never in
`requirements.txt`).  Extraction now mirrors Quickshell exactly:

- `_average_color()` = the artwork's mean pixel (Quickshell's
  `ColorQuantizer` with `depth=0`/`rescaleSize=1` returns the average).
  64px downscale, alpha-0 pixels skipped.  `GdkPixbuf` import added.
- `derive_scheme(seed)` mirrors `AdaptedMaterialScheme`: each role is the
  seed blended ~50% into a fixed base.  New helpers `_mix()` (linear RGB
  blend, `ColorUtils.mix` semantics) and `_adapt_to_accent()` (hue+sat of
  the seed, lightness of the base — `ColorUtils.adaptToAccent`).
- `extract_palette()` keeps its name and 3-tuple signature, so all call
  sites in `widget_injector.py` are unchanged.  Returns
  `(background, accent1, accent2)`; backgrounds stay dark-clamped so the
  panel's light text remains readable.
- Verified on real covers: pink/green/grey artwork produced matching
  tints, and a live Gorillaz track change retinted the panel
  (`(55,42,43)/(182,106,84)`) and the progress bar (`0.71,0.42,0.33`).

Debug hooks added (all `_debug()`-gated): `cava started/stop/exited`,
`First cava frame received`, periodic `Cava: N frames`, `Palette applied`,
and a throttled `Progress: X of Y`.  `py_compile` and `scripts/doctor.py`
PASS (19 checks, 0 fail).

### Synced lyrics: Apple Music-style (2026-10-24, final)

The right-panel lyrics are now synced when timestamps are available, while
Lollypop's native lyrics view is untouched.

New module `ui/synced_lyrics.py`:

- LRC parser supports `[mm:ss.xx]`, multiple timestamps per line,
  `[offset:...]`, empty/instrumental lines and enhanced `<mm:ss.xx>` word
  tags.  Duplicate timestamps are merged.
- `LyricLine` / `_line_fraction()` drive progressive fill; word timings are
  used when present, otherwise the line is filled linearly between its start
  and the next line's start.
- `_FillLabel` draws the normal label, then clips a second accent-coloured
  Pango layout per visual row.  Wrapped lines therefore fill row by row.
- Active line (17px, semibold) stays vertically centred via a 320ms eased
  scroll; manual scrolling pauses auto-follow for 4 seconds.  Clicking a row
  seeks to its timestamp.  Empty timed lines show three softly pulsing accent
  dots instead of a blank row.
- The view is self-contained and has a demo entry point:
  `python3 ui/synced_lyrics.py [file.lrc]`.

`ui/widget_injector.py` integration:

- `TrackInfo` now carries `duration_ms`; the clock uses it for the final
  line.
- Lyrics source priority: sidecar `.lrc` -> embedded `LRC`/`LYRICS` tag ->
  cache, preferring a synced candidate.  A plain local result is shown
  immediately, then LRCLIB is consulted for a timestamped upgrade.
- `RightPanel` polls `App().player.position` every 33ms while playing, using
  `status-changed`, `current-changed` and `seeked`; seeking or pausing updates
  once immediately.  Loading lyrics also starts the clock, so a missed status
  signal cannot leave the panel stuck on the first line.
- Lyrics accent follows the artwork palette's accent (same as the heading);
  clicking a line calls `App().player.seek(ms)`.
- A fallback path keeps the old single-label lyrics renderer if the new
  module cannot be imported.

`ui/color_extractor.py` adds scoped classes for rows, past/future/active
lines and dots.  No new Python dependencies were added.

Live verification: Lollypop 1.4.48 on 2026-10-24 loaded the cached synced LRC
for "505", the 33ms clock advanced the active line (indexes 1 -> 5), seeking
to 120s jumped to index 18, and seeking back to 5s returned to the intro
(index -1).  Offscreen renders confirmed wrapped-line fill and gap dots.
No `[Lollypop Extension]` tracebacks.  `py_compile` and
`scripts/doctor.py` PASS (0 fail, 4 informational warnings).

---

## 7. Known issues / risks (prioritized)

### 7.1 Ambient theme — RESOLVED (2026-10-25)

**Was:** `ui/dbus_listener.py` imported `generate_gtk_css` from
`ui/color_extractor.py`, but that function was rewritten to emit only
`#right-panel` rules, so the global window background never changed with the
track. `ui/theme_generator.py` also **overwrote** `gtk.css` wholesale while
the listener appended a marker block — two writers, two strategies.

**Now (option A was implemented):** theming is split into two layers.

- `ui/theme_generator.py` writes a **neutral, colour-free static base** to
  `~/.config/gtk-3.0/gtk.css` (`generate_global_base_css()`, no colour args).
  Re-running `make theme` is safe — it contains nothing track-reactive.
- `ui/color_extractor.py` gained **`AmbientStyler`** +
  `generate_global_accent_css()`: a second screen-level `CssProvider` that
  applies only the accent-dependent rules (selection, focus, play buttons,
  bottom scrubber, active tab) in-process on every track change.
- `RightPanel._apply_palette()` drives both `PaletteStyler` (panel) and
  `AmbientStyler` (global accents). Both register at
  `STYLE_PROVIDER_PRIORITY_USER + 1` so they outrank the `gtk.css` file
  (loaded by GTK at USER = 800); otherwise a generic `label { color: #fff }`
  in the base would flatten the panel's dimmed text.
- The name collision is gone: `color_extractor.generate_gtk_css` was renamed
  to `generate_panel_css`.

### 7.2 GTK reload hack — RESOLVED / deprecated (2026-10-25)

`ui/gtk_reloader.py` toggles `org.gnome.desktop.interface gtk-theme` and
`color-scheme` globally (flickers, affects other GTK apps on Hyprland). With
the in-process `AmbientStyler` this is no longer needed: accent changes are
applied live via a screen provider, no file watching, no gsettings hack.
`ui/dbus_listener.py` and `ui/gtk_reloader.py` remain on disk but are
**unused** — neither is imported at runtime. Both were still made safe for
manual use during the audit: the DBus helper now imports
`generate_global_accent_css`, accepts standard `xesam:url`, and writes
`gtk.css` atomically; the reloader restores the original theme and colour
scheme in `finally` blocks instead of leaving `prefer-dark` behind.

### 7.3 Fullscreen integration — HARDENED / legacy optional patch

The **active** fullscreen path is the runtime hook in
`ui/fullscreen_lyrics.py`, installed from `install_right_panel()`. It needs no
system-file patch and leaves native fullscreen untouched if construction
fails. `_build()` now preflights native widgets, constructs
`SyncedLyricsView` before reparenting, and applies the background override
only after the layout succeeds; the no-track path invalidates in-flight
lyrics/palette workers and stops the clock.

`ui/patcher_fullscreen.py` is retained only as an **optional legacy patch**
that adds the cava/spectrum visualizer to native fullscreen. It is not
applied automatically. Hardened in this audit:

- Locates Lollypop and `fullscreen.py` dynamically via importlib/pacman.
- Uses versioned project backups
  (`backups/fullscreen.py.<version>.pristine`), validated and marker-free.
- Adds START/END markers, strips a previous block before re-applying, and
  rejects malformed/duplicate marker states.
- Supports `--status` and `--restore`, validates syntax before and after an
  atomic write, preserves ownership/mode, and uses the extension directory
  relative to the script instead of a hardcoded home path.
- Fixed the old injection bug that called `line.strip()` on every patch line
  and destroyed nested Python indentation.

System `fullscreen.py` remains **unpatched**; `patcher_fullscreen.py
--status` reports "not applied", syntax OK, pristine backup OK.

### 7.4 System package lifecycle

Every Lollypop upgrade replaces `window.py`. After `pacman -Syu`:

```bash
cd ~/Projects/lollypop-extension
python3 ui/patcher.py --status   # will say "not applied"
make patch
```

If the package version changes, the patcher creates a new versioned pristine
backup automatically. Old version backups can be kept for reference.

### 7.5 Repo hygiene / stale files

- Tracked binaries: `backend/__pycache__/*.pyc`, `ui/__pycache__/*.pyc`,
  `backend/cache/*.jpg`. Suggested (only when ready to commit):

  ```bash
  git rm -r --cached backend/__pycache__ ui/__pycache__ backend/cache
  git add .gitignore
  git commit -m "chore: stop tracking caches and bytecode"
  ```

- Stale manual copies exist and are now gitignored:
  `ui/patcher.py.before-fix`, `ui/widget_injector.py.bak`,
  `ui/widget_injector.py.before-fix`. Do not delete without checking; they
  may contain the user's last working version.
- The 2026-10-29 checkpoint commit untracked generated bytecode and artwork
  caches (`git rm --cached`, files remain on disk under the new ignore rules).
  The working tree is clean at that checkpoint.

### 7.6 Backend cautions

- `backend/main.py` modifies files **in place** when the target is inside
  `~/Music`; otherwise it copies. There is no dry-run flag. Test with one
  album first.
- MusicBrainz requires a real contact: set `MUSIC_API_CONTACT` (the default is
  a placeholder GitHub URL).
- Network calls have timeouts but no retry/backoff; long batch runs can be
  slow.
- `backend/cache/` contains odd filenames from empty album/artist fields
  (e.g. `Artist - .jpg`); safe to clean, but it is tracked in git.

### 7.7 Synced lyrics: verified, with deliberate limits

Live smoke testing covered startup, playback clock, seek forward/back, cached
LRC loading, and the fallback path.  Remaining limits:

- Cached/sidecar LRC files in this library are line-level; word-level
  `<mm:ss.xx>` fill is implemented but untested against a real word-timed
  file.
- Synced mode ignores untimed translation lines (common in bilingual LRC);
  lines with duplicate timestamps are merged instead.
- Manual scrolling pauses auto-follow for 4 seconds; there is no explicit
  "follow" button.
- Panel screenshots were not captured on the last pass because the desktop
  session was locked; rendering was verified offscreen and the live clock
  through debug logs.

The rest of the panel (artwork, native controls, queue, visualizer) still
needs a normal visual smoke test whenever the session is unlocked.

---

## 8. Next steps (suggested order)

1. **Smoke-test the panel/fullscreen:** `lollypop` from a terminal, open/close
   the right panel, play a track, switch tracks, check artwork/lyrics/queue,
   then open fullscreen and confirm the lyrics layout. Capture any
   `[Lollypop Extension]` errors.
2. **Stage 3:** `daemon/folder_watcher.py` (`watchdog`) and user systemd units
   for listener/reloader/watcher.
3. Optional: add a `--dry-run` to `backend/main.py`; set a real MusicBrainz
   contact; add retry/backoff to API calls.
4. Optional: apply the legacy fullscreen visualizer patch only if the runtime
   lyrics layout plus native fullscreen still needs cava bars.

---

## 9. Command cheat sheet

```bash
cd ~/Projects/lollypop-extension

# Environment / health
make setup                 # create/refresh .venv + doctor
make doctor                # read-only health check
python3 ui/patcher.py --status

# System patch (needs sudo)
make patch                 # apply / re-apply
make restore               # restore pristine window.py

# Run
make lollypop              # logs in terminal
make listener              # MPRIS -> gtk.css (foreground)
make reloader              # watch gtk.css (foreground)
make theme                 # regenerate gtk.css with example colors

# Backend
source .venv/bin/activate
python backend/main.py ~/Music/SomeAlbum
python backend/lyrics_batch.py
python backend/fingerprinter.py /path/to/track.flac

# Music downloader (also available in zsh via scripts/music.sh)
music "Daft Punk - Around the World"
music "https://music.apple.com/us/album/homework/696884422?i=696886431"
music album "https://music.apple.com/us/album/homework/696884422"
music --dry-run "https://music.apple.com/..."
```

---

## 10. Session log

### 2026-10-29/30 - music downloader: Apple Music metadata + auto-organize
- Added `backend/download.py`: parses Apple Music track/album links, resolves
  them through the public iTunes Lookup API (`itunes_lookup()` in
  `api_fetcher.py`), scores `ytsearch` candidates by title/artist/duration,
  downloads FLAC with yt-dlp, writes exact iTunes tags + artwork, then calls
  `main.process_flac_file()` to copy into `~/Music/Artist/Album/`.
- `music album <track-link>` expands a track to its parent album. `--dry-run`,
  `--no-organize`, `--keep`, `--verbose`, and `--limit` are available.
- Added `scripts/music.sh` as the shared `music` function. `~/.bashrc` now
  sources it and `~/.zshrc` sources it too, so the command works in the user's
  zsh session without manually sourcing `.bashrc`.
- Added `MUSIC_LIBRARY_DIR` as a test-only override for the organizer's
  library root (defaults to `~/Music`).
- Apple Music audio itself is **not** downloadable: full tracks are FairPlay
  DRM-protected. Apple is used only for metadata/artwork; the audio source is
  YouTube (or any direct yt-dlp-supported URL). YouTube matching is best-effort
  and duration-checked. The audio is the best available YouTube stream converted
  to FLAC, not Apple lossless; FLAC remains the only organizer format.
- Tested: `py_compile`; Apple URL parser; iTunes track + album lookup;
  `--dry-run` for single/album; a real end-to-end Daft Punk "Daftendirekt"
  download into `/tmp/lollypop-download-test`; tags/artwork verified with
  mutagen; shell function verified under both bash and zsh.
- Note: `~/.bashrc` and `~/.zshrc` are not tracked by this repository, so the
  repo commit contains the downloader and `scripts/music.sh`, not the rc files.

### 2026-10-28/29 - full-source audit: cache, race, context and patcher fixes
- **Cava process race:** a child-exit callback from an old cava instance could
  clear the new instance's pid/pipe/watch. `_on_child_exit()` now ignores
  stale pids, closes spawned pids, and failed-spawn paths reap children. This
  also stops stale exit events from disabling the visualizer after a restart.
- **Lyrics cache identity:** memory/disk/online miss keys now include artist,
  title, album and duration, so live/acoustic/re-recorded versions with the
  same title cannot share the wrong lyrics. Cache writes are atomic; old
  artist+title cache files are intentionally orphaned and rebuilt online.
  Online variant search no longer stops on a metadata match whose LRCLIB row
  has empty lyrics.
- **Artwork cache:** concurrent writers used one `<path>.tmp`; one replace won
  and the other could return None. Each writer now uses a unique temp file.
- **GStreamer fallback:** bus watches are installed only when a spectrum
  filter is attached, and removed on destroy; the filter is detached only if
  it is still the one this visualizer installed.
- **Songs context:** Previous/Next now check the page row, not just whether a
  track is playing. External album/playlist playback cannot be steered from
  Songs; the page queue restarts instead.
- **Fullscreen:** no-track changes invalidate in-flight workers and stop the
  lyric clock; `_build()` preflights native widgets and builds the lyrics view
  before touching the native tree.
- **Legacy helpers:** `dbus_listener.py` fixed (`generate_global_accent_css`,
  `xesam:url`, atomic gtk.css) and `gtk_reloader.py` no longer leaves
  `prefer-dark` behind. `patcher_fullscreen.py` rewritten with dynamic paths,
  versioned backups, START/END markers, indentation-safe injection, syntax
  validation, ownership preservation, `--status` and `--restore`.
- Added `/tmp/opencode/test_audit_fixes.py` (10 headless regressions) and
  wired it into `/tmp/opencode/run_final_tests.sh`. `compileall`, Ruff
  `F,E9`, the Songs regressions, doctor, previews, patcher status checks and
  the full suite all pass. System `fullscreen.py` remains unpatched.
- After the session reboot on 2026-10-29, re-ran compile, Ruff, doctor and both
  patcher status checks, then relaunched Lollypop silently on workspace 10.
  Atspi verified the Songs page/controls, Play all → page Next →
  page Previous (returned to the original track), cava starts only while the
  now-playing panel is open and playback is live, and cava stops on pause/panel
  close. Playback was stopped again; active workspace remained 1; no
  `[Lollypop Extension]` tracebacks appeared in the live log.
- Committed the WIP + audit as a checkpoint commit and removed generated
  bytecode/artwork caches from the Git index (files remain on disk).

### 2026-10-28 - Songs page visual refresh
- Reworked the top of `SongsPage` into an accent-tinted hero card: four-up
  artwork mosaic (center-cropped, rounded via Cairo), "YOUR LIBRARY" eyebrow,
  38px title, live count and the playback controls in one block.
- Restyled the controls as a cohesive dock: accent-gradient Play pill with
  glow, circular previous/next, connected shuffle/repeat pills, divider and
  active-state shadows.
- Added a `TITLE / ALBUM / TIME` column header and aligned rows to it. Row
  artwork is now center-cropped, rounded and always present via a placeholder;
  playing rows get an accent wash plus inset marker.
- Added `_rounded_cover_pixbuf()` / `_songs_cover_pixbuf()` helpers with a
  small cover cache, and extended the `#songs-page` CSS with hero, mosaic,
  column-header, control and playing-row states. Offscreen preview
  `/tmp/opencode/songs-page.png` regenerated successfully.
- Live Lollypop restart (workspace 10, no focus steal) exposed the new
  `YOUR LIBRARY`, `TITLE`, `ALBUM`, `TIME`, `Play all`, `Shuffle`, `Repeat off`
  and `38 songs` nodes through Atspi with no extension traceback. The page
  remains on the restored Songs view and playback is stopped.

### 2026-10-28 - Songs page playback controls (shuffle, repeat, queue)
- Added a Spotify/Apple Music-style action bar to `SongsPage`: previous,
  play/pause, next, shuffle toggle (`shuffle` GSettings key) and a repeat
  cycle (`repeat`: none → all → track), with icons, labels and tooltips.
- Row activation and Play all now call
  `player.play_track_for_albums(track, tracks_to_albums(page_tracks))`, giving
  native next/previous/shuffle/repeat a full page queue instead of a single
  isolated `player.load(Track)`.
- The primary action toggles pause/resume when the current track belongs to
  the page and resets to "Play all" for outside playback. Player
  `current-changed`/`status-changed` and settings signals keep labels,
  toggles and the accent playing-row marker in sync.
- Added `#songs-page` action-bar/playing-row CSS and
  `/tmp/opencode/test_songs_controls.py` covering settings sync, repeat cycle,
  queue contents, row selection, pause/resume and outside-track fallback.
  Offscreen preview and existing Songs regression tests still pass.
- Live verification against Lollypop 1.4.48: accessible tree exposes
  `Play all`, `Shuffle`, `Repeat off`, `Songs` and `38 songs`; toggling shuffle
  wrote `false → true → false`, repeat cycled `none → all → track → none`, and
  Play all → page Next → page Previous changed tracks through the page queue.
  Playback was stopped afterwards and volume/settings were restored.

### 2026-10-28 - Songs feature: list all songs in ~/Music

Goal: add a "Songs" feature that lists all songs available in the `~/Music`
folder, opened from the left sidebar below the "Albums" section.

- Backend: new `backend/main.py::list_songs()` (read-only FLAC scan of the
  library folder returning artist/album/title/track/duration/art per song) +
  CLI `--list-songs [--json]` → currently 38 songs found.
- UI: new `SongsPage(LollypopView)` + `_SongRow` in `ui/widget_injector.py`,
  shown as a full main-content page in Lollypop's stack (not in the right
  panel). Tap-to-play via `App().tracks.get_id_by_uri` →
  `player.load(Track)`.
- UI: new `_inject_songs_sidebar_row()` wired into `install_right_panel()` —
  inserts a "Songs" `SelectionListRow` into Lollypop's native sidebar listbox
  directly below the "Albums" row (`Type.ALL`) and activates it to call
  `_show_songs_page()`.
- CSS: `generate_panel_css` extended with `#songs-page` rules; the old
  `#right-panel-songs-*` rules and the right-panel Songs section were removed.
- Debug pass (same day): fixed invisible post-show song rows, replaced the
  `urllib.parse.quote()` playback URI with `GLib.filename_to_uri()` (17/38 →
  38/38 DB matches), and made the sidebar "Songs" injection deferred and
  repopulation-safe (was inserted at index 0 / lost on repopulate).  Backend:
  backslash sanitizing and numeric track sorting.  Verified live on Hyprland
  workspace 10 before the page refactor; page regression tests now cover
  38/38 visible rows, stack navigation/back, and palette CSS.  `py_compile`,
  `ruff -F,E9`, `doctor.py`, preview scripts and the offscreen regression
  tests all pass.

### 2026-10-25 - right-panel centring, spacing, hierarchy, bug fixes
- Verified: `py_compile` OK, `scripts/doctor.py` PASS (0 fail), offscreen panel
  render with populated song list (scroller bounded, scrollable, lyrics/queue
  keep allocations), backend scan + JSON output OK.

### 2026-10-25 - right-panel centring, spacing, hierarchy, bug fixes

Goal: polish the right panel's UI/UX toward mainstream streaming quality —
exact centring, consistent spacing rhythm, a clear font-weight hierarchy, a
centred hero column, an improved lyrics section — and sweep for bugs. The
progress bar was perceived as "not exactly centred".

- **Progress-bar centring bug (real, fixed) in `MiniProgressBar._update_labels`.**
  The drawn pill sits between the two time slots, so
  `bar_center = row_center + (elapsed_w − total_w)/2`.  With `elapsed='0:46'`
  (28px) vs `total='12:30'` (36px) the bar drifted **−4px** off panel centre.
  Fix: set `width_chars = max(len(elapsed), len(total))` on **both** labels so
  the two slots are always equal width → bar exactly centred (verified offscreen
  for `0:46/12:30`, `0:07/4:32`, `9:59/10:05`, `1:05/123:45`).
- **Bug fix in the same function:** the `if self._elapsed.get_label() != text`
  guard compared the *markup* stored by `set_markup()` against the bare time, so
  it was always true (dead optimization). Now compares `get_text()`.
- **Bug fix in `SyncedLyricsView.set_lyrics`:** reset `_duration_ms = 0` so the
  previous track's duration can't leak into the new track's last-line end time.
- **Centred hero column (`widget_injector.py`):** `TrackInformation` title /
  artist / album now `halign=CENTER` + `xalign=0.5` — they line up on the panel
  centre axis with the artwork, progress bar and transport. Fallback single-label
  lyrics centred too.
- **Lyrics section centred (`synced_lyrics.py`):** `_FillLabel` / `_GapLabel` /
  `LyricRow` / the message label take an `xalign`.  `SyncedLyricsView` passes
  `0.5` for the panel and `0.0` for `fullscreen=True`, so the fullscreen view's
  left-aligned column (another agent's) is untouched.  The content box gains a
  matching `margin_start(8)` when centring so the centre axis isn't nudged left
  by the scrollbar gutter.  Karaoke clip fill verified still correct when centred.
- **Spacing rhythm:** `PANEL_GAP` 4 → 8 (section breathing room); removed the
  `track-info` CSS `padding: 8px` so the section gap alone governs the vertical
  rhythm above/below the metadata (no double-spacing).
- **Font hierarchy (`color_extractor.py`):** title 15px/600 white; artist 13px
  at 0.80; album 12px at 0.52 (three clear steps instead of one flat weight);
  headings 11px/700.  Lyrics: inactive 0.32→0.38, active base 0.58→0.92 at
  18px, past 0.55, gap-dots coloured — brighter active line, better contrast.
- **Alignment split:** hero (art / metadata / progress / buttons) and the lyrics
  block are centred; the **Up Next queue stays left** (it is a list — number |
  title/artist | duration), so `UP NEXT` heading stays left while `LYRICS`
  centres over its centred lines.
- **Verified:** `py_compile` ×3, `scripts/doctor.py` PASS (0 fail), offscreen
  `scripts/preview_right_panel.py` (every section `CENTERED`, `BAR ... CENTERED`,
  metadata `cx=160`), live boot clean.
- **Backups:** `/tmp/opencode/lollypop-ui/backup/{widget_injector,color_extractor,synced_lyrics}.py.bak-205413`.
- `ui/synced_lyrics.py` now in scope (user granted); `ui/fullscreen_lyrics.py`
  remains another agent's and was not touched.

### 2026-10-25 - global theme rework (static base + in-process accent)

Goal: make the whole app follow the album art without file watching or
gsettings hacks, and bring the look closer to mainstream streaming apps
(Spotify / Apple Music) — minimal, dark, one accent, fluid transitions.

- **`ui/theme_generator.py` rewritten** as a neutral, colour-free static base.
  `generate_gtk_css(primary, accent1, accent2)` → `generate_global_base_css()`
  (no colour args). `generate_component_css()` / `generate_player_css()` folded
  in as geometry-only. Fictional selectors (`.hero-banner`, `image.cover`,
  `scale.timeline`, `.artist-cover`, `.album-cover`, `.art-card`, …) replaced
  with the real Lollypop 1.4.48 classes (`.cover-frame`, `.small-cover-frame`,
  `.progress-bottom scale`, `.sidebar`, `.album-banner`, `.banner-button-big`,
  `.suggested-action`, `.trackrow`, `notebook header tab`). Removed invalid
  `overflow` / `-gtk-icon-style`. `make theme` now safe to re-run.
- **`ui/color_extractor.py`** gained `AmbientStyler` + the subtle global
  accent layer `generate_global_accent_css()` (window wash, `*:selected`,
  `*:focus`, play buttons, scrubber highlight, active tab, queued marker).
  `PaletteStyler` / `AmbientStyler` share a `_ScreenStyler` base. Provider
  priority raised to `STYLE_PROVIDER_PRIORITY_USER + 1` so in-process rules
  outrank the `gtk.css` file. `generate_gtk_css` → `generate_panel_css`.
- **`ui/widget_injector.py`** wires `AmbientStyler` into
  `RightPanel._apply_palette()` / teardown alongside `PaletteStyler`.
- **Design pass** (offscreen preview, `scripts/preview_offscreen.py`): fonts
  switched to installed `Google Sans Flex` / `Adwaita Sans` (the old
  `"Inter", "Roboto"` stack was never installed and silently fell back);
  near-black canvas + one elevation step + hairline borders; shared 180ms
  motion beat (350ms for track-change retints); scrollbar/overshoot
  `background-image: none` to kill Tokyonight gradient bleed; accent fills
  corrected (play/transport were inverted to the dark background colour);
  selection unified onto a single soft accent wash instead of a solid second
  hue.
- **Backups:** `backups/{gtk,theme_generator,color_extractor,widget_injector}*.pre-theme-rework-20261024-*`.
- `scripts/doctor.py` gtk.css check updated for the new two-layer model;
  `dbus_listener.py` / `gtk_reloader.py` downgraded to INFO (legacy/unused).
- Verified: `py_compile`, all three CSS layers parse, `scripts/doctor.py`
  PASS (0 fail), live `LOLLYPOP_EXT_DEBUG=1` run retints across albums with no
  CSS rejections.

### 2026-10-24 - setup, safety, handoff

- Audited the repository and environment (Arch, Python 3.14.8, GTK 3.24,
  Lollypop 1.4.48, uv 0.13.5).
- Found the `window.py.extension-original.bak` restore landmine; replaced the
  restore strategy with verified, versioned project-local backups.
- Hardened `ui/patcher.py`; added `--status`; sandbox-tested apply/re-apply/
  restore.
- Added `scripts/doctor.py`; current result PASS (0 fail, 4 warn).
- Created `.venv` with system site-packages; verified all runtime imports.
- Added `.gitignore`, `requirements.txt`, `Makefile`, `README.md`, and this
  handoff document.
- No commits, no system patch changes, no fullscreen patch, no services
  started.

### 2026-10-24 - right panel layout, metadata, visualizer

- Found and fixed the startup blank-album bug: synchronous
  `set_size_request()` calls inside `size-allocate` were re-entering GTK
  allocation. Deferred resizing to an idle callback; removed the timer-based
  layout kick workaround. Fixed the same pattern in `AlbumArtwork`.
- Removed the metadata card background while keeping 8px padding.
- Tightened panel spacing to 4px, reduced the visualizer/media block to 112px,
  and made lyrics expand so the queue stays at the bottom.
- Verified live: albums render on clean startup, metadata is populated,
  native controls respond to real pointer clicks, and the GStreamer spectrum
  feeds the visualizer.
- `py_compile` and `scripts/doctor.py` pass.
- Debug instrumentation is gated behind `LOLLYPOP_EXT_DEBUG=1` (panel
  auto-opens and allocation tree dumps in that mode).

### 2026-10-24 - Apple Music-style synced lyrics

- Added `ui/synced_lyrics.py`: LRC/enhanced-LRC parser, progressive
  per-visual-row accent fill, pulsing instrumental dots, click-to-seek,
  centered animated auto-scroll, and manual-scroll pause.
- Wired `ui/widget_injector.py` to prefer sidecar `.lrc` -> embedded tag ->
  cache, prefer synced candidates, upgrade plain lyrics via LRCLIB, and poll
  the player every 33ms while playing.  `TrackInfo` now includes duration.
- Scoped lyrics CSS added to `ui/color_extractor.py`; accent follows artwork.
- Verified parser against five cached LRC files and three sidecar files;
  verified the view with offscreen renders (`/tmp/opencode/lyrics-active.png`,
  `/tmp/opencode/lyrics-gap.png`).
- Live-tested Lollypop: cached lyrics for "505" loaded, active line advanced
  with playback, forward/back seeks resynced correctly, no tracebacks.
- `py_compile` and `scripts/doctor.py` pass (0 fail, 4 informational
  warnings).  Working tree remains uncommitted.

### 2026-10-24 - Quickshell ports (cava, M3 progress bar, seeded palette)

- Ported three behaviours from the user's Quickshell look (`end4-pC`), in
  this order: C (palette) -> B (progress bar) -> A (cava).  Backups:
  `backups/{widget_injector,color_extractor}.py.pre-quickshell-port-20261024-185551`.
- **A**: added `CavaFeed` + `scripts/cava_config.txt`.  cava is now the
  visualizer's primary source (GStreamer spectrum is fallback, synthetic is
  last resort); it starts on play+map and is SIGTERMed on pause/unmap/destroy.
- Found and fixed two silent frame-dropping bugs in the cava path:
  `GLib.spawn_async()` here creates no pipes (fixed with
  `spawn_async_with_pipes`), and cava's trailing `;` made `float(b"")` raise
  on every frame (fixed by filtering empty segments, as Quickshell's QML
  does with `.filter(!isNaN)`).
- **B**: added `MiniProgressBar` (4px M3 pill + accent fill + dot, tabular
  labels, eased value, click/drag/scroll seek).  Replaces the native
  `ProgressPlayerWidget`; native `ButtonsPlayerWidget` kept.  Media block
  shrank further (bar is 16px tall).
- **C**: removed ColorThief; extraction is now average-seed +
  `AdaptedMaterialScheme`-style mixing (`_average_color`, `_mix`,
  `_adapt_to_accent`, `derive_scheme`).  `extract_palette()` signature
  unchanged, so no call sites moved.
- Live-verified: cava 50-bar frames flow (`target_max` ~700), pause/resume
  start/stop cava cleanly with no orphans and `status=15`, the progress bar
  follows an external `playerctl position` seek, and a track change retints
  both the panel and the bar accent.
- `py_compile` and `scripts/doctor.py` pass (19 checks, 0 fail).  All three
  ports still uncommitted.
- Note: the visualizer needs `cava` (`sudo pacman -S cava`).  It is not in
  `requirements.txt` because it is a binary, not a Python package; the
  extension degrades to the GStreamer spectrum / synthetic wave without it.

### 2026-10-31 - Apple Music UI redesign (Phases 0–5)

- Added `APPLE_UI_STATUS.md` as the redesign's source of truth, with the
  `stable-pre-apple-ui-20261031` baseline tag and per-phase rollback tags.
- Replaced the static GTK base with a dark-only Apple Music-inspired theme
  (`ui/theme_generator.py`) and added `ui/accent_provider.py` for a wallpaper
  accent chain: wallpaper pixels → Matugen → Wallust → `#0A84FF`.
- Split theming: wallpaper accent for global chrome + Songs page
  (`AmbientStyler` / `PageStyler`), album-art palette for the right panel and
  album hero (`PaletteStyler`).
- Added `ui/apple_shell.py` (sidebar/toolbar classes and album hero gradient)
  and `ui/player_bar.py` (native bottom transport bar). The headerbar
  transport is minimized only after the bar is successfully attached.
- The right panel is now a now-playing card plus `Lyrics` / `Up Next` tabs.
  The Songs page is a large header with Play/Shuffle; legacy controls remain
  hidden but synced.
- Live debug restart: bottom bar mapped at 1248×78, headerbar info/title/
  player buttons hidden, right-panel tabs mapped, no extension/GTK errors.
  MPRIS play/pause and volume smoke tests pass. Full-window screenshot was
  blocked by the locked Hyprland session; offscreen previews were used.
- Commits: `ba35caf` (Phase 0), `c1d4618` (Phase 1), `7350bc5`
  (Phases 2–5). Tags: `phase-0-safety`, `phase-1-theme-accent`,
  `phase-2-shell`, `phase-3-player-bar`, `phase-4-library`,
  `phase-5-details`.

---

## 11. How to resume (for a future session/agent)

1. Read this file, then `git status --short`.
2. Run:

   ```bash
   cd ~/Projects/lollypop-extension
   .venv/bin/python scripts/doctor.py
   python3 ui/patcher.py --status
   ```

3. Check the last entry in section 10 and section 7 for open issues.
4. Before changing system files, confirm the versioned pristine backup exists
   and matches Lollypop's installed version.
5. After work: update section 6 (changes), section 7 (new issues), section 10
   (session log), and the "Last updated" date above. Keep this file accurate;
   it is the context that survives a lost conversation.
