# Lollypop Extension

A local, decoupled extension for [Lollypop](https://wiki.gnome.org/Apps/Lollypop)
on Arch Linux + Hyprland. It adds a modern **Now Playing side panel** to the
Lollypop window and ships a metadata/artwork/lyrics backend for FLAC libraries.

Tested against **Lollypop 1.4.48**, **Python 3.14**, **GTK 3.24**.

> **Read [`WORK_CONTEXT.md`](WORK_CONTEXT.md) first** if you are resuming work.
> It contains the current state, design decisions, known bugs, and the change
> log. The older [`Lollypop_Extension_Tracker.md`](Lollypop_Extension_Tracker.md)
> contains the original roadmap.

## What is implemented

- **Apple Music-inspired dark UI** (2026-10-31): true-black canvas, graphite
  sidebar, Google Sans Flex, wallpaper-driven accent, album-art hero gradient
  and an Apple-style bottom playback bar. See
  [`APPLE_UI_STATUS.md`](APPLE_UI_STATUS.md) for the phase log and rollback
  points.
- **Right-side Now Playing panel** injected into Lollypop's window: artwork,
  title/artist/album, animated visualizer, then native `Lyrics` / `Up Next`
  tabs. The panel keeps the album-art palette so it feels tied to the record.
- **Full-page Songs browser**: every track in the library, opened from a new
  "Songs" row injected into the native Lollypop sidebar directly below the
  "Albums" section. It uses the main content stack with a large “Songs” header,
  count, Play and Shuffle. The legacy mosaic and extra transport controls stay
  alive but hidden; the bottom bar owns transport. Controls stay in sync with
  Lollypop's global player and the playing row is highlighted.
- **Native bottom playback bar** built from Lollypop's own
  `ArtworkPlayerWidget`, `LabelPlayerWidget`, `ProgressPlayerWidget` and
  `ButtonsPlayerWidget`: seeking, previous/next, play/pause, shuffle, repeat,
  volume and MPRIS remain native. The headerbar transport is hidden only after
  the bar is successfully attached; a failure leaves the native fallback.
- **Adaptive theming**: the shell accent comes from the machine wallpaper
  (image → Matugen → Wallust → `#0A84FF`), while the album page hero and the
  right panel keep album-art colors. The Songs page follows the wallpaper.
- **Backend metadata pipeline** (`backend/main.py`): MusicBrainz IDs, iTunes /
  Deezer artwork, smart track resolution, FLAC tagging, embedded cover art.
- **Music downloader** (`backend/download.py` + `scripts/music.sh`): accepts a
  search phrase, a yt-dlp URL, or an Apple Music song/album link. Apple links
  supply exact iTunes metadata/artwork; audio is downloaded as FLAC and the
  organizer runs automatically.
- **Library song listing** (`backend/main.py`): `python backend/main.py
  --list-songs [--json]` scans `~/Music` and lists every song with resolved
  artist/album/title/track/duration/artwork. Backs the Songs page.
- **Batch lyrics fetcher** (`backend/lyrics_batch.py`) using LRCLIB.
- **Fullscreen lyrics view**: a runtime hook replaces the native fullscreen
  centre with album art and synced/plain lyrics. It needs no system-file patch;
  a failed install leaves native fullscreen untouched.
- **Legacy manual helpers**: `ui/dbus_listener.py` (MPRIS → gtk.css) and
  `ui/gtk_reloader.py` (gsettings reloader) are retained for reference but are
  unused; theming is now applied in-process.

## Quick start

```bash
cd ~/Projects/lollypop-extension

make setup          # create .venv with system site-packages + run doctor
make status         # is the system window.py patched? is the backup valid?
```

Apply / re-apply the Lollypop patch (needs root because it edits the system
package file):

```bash
make patch
lollypop            # run from a terminal to see [Lollypop Extension] logs
```

Restore the unmodified file at any time:

```bash
make restore
```

Re-run `make patch` after every `pacman -Syu` that upgrades Lollypop: package
updates overwrite `window.py`.

### Apple UI previews and status

The redesign is documented in [`APPLE_UI_STATUS.md`](APPLE_UI_STATUS.md).
Offscreen previews do not move the desktop:

```bash
python scripts/preview_offscreen.py /tmp/opencode/apple-theme.png
python scripts/preview_right_panel.py /tmp/opencode/apple-panel.png
python scripts/preview_album_hero.py /tmp/opencode/apple-hero.png
```

Run Lollypop from a terminal with `LOLLYPOP_EXT_DEBUG=1` to log the bottom-bar
installation, headerbar fallback state and panel tabs. If the bottom bar cannot
be built, the original headerbar transport stays visible.

### Optional: cava (audio visualizer source)

The right-panel visualizer reads real audio levels from
[cava](https://github.com/karlstav/cava) when it is installed:

```bash
sudo pacman -S cava
```

Without cava the visualizer automatically falls back to GStreamer's
`spectrum` element, and then to a synthetic wave, so the panel still works —
it just will not track the music as accurately.  The cava config lives at
`scripts/cava_config.txt`.

## Manual commands

```bash
source .venv/bin/activate
python scripts/doctor.py
python ui/patcher.py --status
sudo python3 ui/patcher.py
sudo python3 ui/patcher.py --restore

# Legacy optional fullscreen *visualizer* patch. The fullscreen lyrics hook
# itself is installed at runtime and needs no package patch.
python3 ui/patcher_fullscreen.py --status
# sudo python3 ui/patcher_fullscreen.py            # apply / re-apply
# sudo python3 ui/patcher_fullscreen.py --restore

# Optional foreground helpers (no systemd units yet)
#   dbus_listener.py / gtk_reloader.py are LEGACY and no longer used:
#   theming is now in-process (AmbientStyler). Left on disk for reference.

# Backend batch jobs
python backend/main.py ~/Music/SomeAlbum
python backend/lyrics_batch.py
```

### Downloading music (Apple Music link or search)

`scripts/music.sh` defines the `music` command and is sourced by both
`~/.bashrc` and `~/.zshrc` (open a new shell, or run `source ~/.zshrc`, after
updating):

```bash
music "Daft Punk - Around the World"          # YouTube search + auto-tag
music "https://music.apple.com/us/album/homework/696884422?i=696886431"
music album "https://music.apple.com/us/album/homework/696884422"
music album "https://www.youtube.com/playlist?list=..."

music --dry-run "https://music.apple.com/..."  # metadata + match only
music --no-organize "..."                      # keep tagged FLAC in the cache
```

Apple Music full tracks are DRM-protected, so **Apple is used for metadata,
not audio**. The public iTunes Lookup API supplies the exact artist, album,
title, track number, release date, genre, duration and artwork. The downloader
scores YouTube results by title/artist/duration, downloads the best match as
FLAC, writes the Apple tags and cover art, then calls `backend/main.py` to copy
it into `~/Music/Artist/Album/`. `music album <track-link>` expands the track
to its parent album. The audio is the best available YouTube stream converted
to FLAC, **not Apple's lossless master**; FLAC is the only organizer format.

## Layout

| Path | Purpose |
| :--- | :--- |
| `ui/patcher.py` | Injects/removes the panel import + install call in Lollypop's `window.py`. |
| `ui/widget_injector.py` | The GTK panel plus the full-page Songs browser: artwork, metadata, visualizer, lyrics, queue, playback controls. |
| `ui/fullscreen_lyrics.py` | Runtime fullscreen lyrics hook (no system patch needed). |
| `ui/patcher_fullscreen.py` | *Legacy optional* fullscreen visualizer patch; not applied; safe/idempotent. |
| `ui/color_extractor.py` | Palette extraction + panel CSS + in-process accent layer (`AmbientStyler`). |
| `ui/theme_generator.py` | Generates the neutral static base `~/.config/gtk-3.0/lollypop-base.css` (no colours), imported by the Matugen-managed `~/.config/gtk-3.0/gtk.css`. |
| `ui/dbus_listener.py` | *Legacy / unused.* MPRIS listener; replaced by in-process theming. |
| `ui/gtk_reloader.py` | *Legacy / unused.* gsettings theme toggle; replaced by in-process theming. |
| `backend/` | Metadata/artwork/lyrics fetching and FLAC tagging CLIs. |
| `backend/download.py` | Apple Music/iTunes metadata + yt-dlp download + organizer CLI. |
| `scripts/music.sh` | Shared `music` shell function for bash and zsh. |
| `backups/` | Verified pristine Lollypop files for safe restore. |
| `scripts/doctor.py` | Read-only environment/patch health check. |
| `scripts/preview_offscreen.py` | Renders the theme offscreen (no window shown) for design iteration. |
| `daemon/` | Reserved for the Stage 3 folder watcher / systemd units. |

## Safety notes

- The patcher edits
  `/usr/lib/python3.14/site-packages/lollypop/window.py`, so `pacman -Qkk
  lollypop` will report one modified file while the patch is active. This is
  expected.
- `backups/window.py.1.4.48.pristine` is verified against the Arch package.
  The patcher never restores from a file that contains extension markers.
  The legacy fullscreen visualizer patcher uses the same rule with
  `backups/fullscreen.py.1.4.48.pristine`.
- Lyrics caches are keyed by artist, title, album and duration. Caches written
  by old builds (only artist + title) are intentionally orphaned; online
  lookup rebuilds them for the correct recording.
- `ui/theme_generator.py` writes the neutral, colour-free base to
  `~/.config/gtk-3.0/lollypop-base.css`, which the Matugen-managed
  `~/.config/gtk-3.0/gtk.css` imports. Re-running `make theme` is therefore
  safe: it never touches the wallpaper-generated palette or the user design
  layer. The track-reactive accent layer is applied in-process
  (`AmbientStyler`) and never written to disk.
- `backend/main.py` can modify files in place when pointed inside `~/Music`.
  Start with a small test album/folder.

See [`WORK_CONTEXT.md`](WORK_CONTEXT.md) for the full change log and next steps.
