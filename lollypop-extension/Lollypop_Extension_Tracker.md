# Lollypop Music Player Extension - Project Tracker

> **Note (2026-10-24):** This is the original roadmap. For the current,
> verified state, setup instructions, known bugs, and session-by-session change
> log, read [`WORK_CONTEXT.md`](WORK_CONTEXT.md). The actual git branch is
> `master`; the `stage-*` branches listed below are planning labels, not
> existing branches.

## Project Overview
**Goal:** Build a decoupled extension backend for the Lollypop Music Player to handle advanced metadata (AcoustID, high-res artwork, Apple/Spotify APIs) and modern UI/UX enhancements without breaking the local file focus.

---

## Version Control & Branch Strategy

| Branch | Strategy & Scope | Status |
| :--- | :--- | :--- |
| `main` | Stable branch holding production-ready, tested code states. | Active |
| `dev` | Active development and continuous integration testing. | Active |
| `stage-0-groundwork` | Architecture mapping, DBus inspection, and base setup. | Completed |
| `stage-1-backend` | Custom Python microservice (Tree-Traversal, Deezer/iTunes Art, Mutagen tagging, Smart Resolver). | Completed |
| `stage-2-ui-ux` | UI/UX enhancements, real-time MPRIS listener, and GTK/CSS customization. | In Progress |
| `stage-3-background` | Background automation, `watchdog` folder watcher, and systemd service. | Planned |

---

## Stages & Detailed Progress

### Stage 0: Groundwork & Architecture Mapping
*Current Status: COMPLETED*

- [x] Initialized Project Tracker (`.md`).
- [x] Established fallback and backup strategies (Git initialized).
- [x] Located and analyzed SQLite database schema (`lollypop.db`).
- [x] Created base directory structure (`backend`, `ui`, `daemon`).

---

### Stage 1: Backend & Metadata Service Engine
*Current Status: COMPLETED*

**Implementation Summary:**
- [x] **`backend/api_fetcher.py`**:
  - MusicBrainz API integration for `mb_album_id` and `mb_artist_id`.
  - iTunes Public API for key-less 3000x3000px artwork.
  - Deezer API integration for exact-match `artist.jpg` fetching.
  - Smart track resolution based on song title, with aggressive YouTube noise stripping.
- [x] **`backend/main.py`**:
  - Top-down Tree Traversal (`~/Music/{Artist}/{Album}/{Song}.flac`).
  - Safe fallback logic (routing unknown tracks to `Singles` or `Unsorted`).
  - Non-destructive execution via `shutil.copy2`.
  - FLAC Vorbis comment tag injection and 24-bit embedded picture headers via Pillow (`PIL`).
- [x] **Disabled Native Scrapers**: Lollypop configured to strictly read local injected data, bypassing buggy native AudioDB/FanartTV calls.

---

### Stage 2: Integration & Modern UI Enhancements
*Current Status: IN PROGRESS*

**Implementation Summary:**
- [x] **`ui/color_extractor.py`**: Extracted 3-color primary/accent RGB palettes using `colorthief` from album cover art.
- [x] **`ui/dbus_listener.py`**: Real-time MPRIS DBus listener (`org.mpris.MediaPlayer2.Lollypop`) intercepting track changes, extracting artwork, and generating ambient background gradients in `~/.config/gtk-3.0/gtk.css`.
- [ ] Fix Live GTK CSS reload/transition refresh without requiring application restart.
- [ ] Inject rounded cover art card shadows and modern headerbar styling into Lollypop views.

---

### Stage 3: Background Automation & Systemd Daemon
*Current Status: PLANNED*

- [ ] Write `daemon/folder_watcher.py` using `watchdog` to automatically process newly downloaded tracks.
- [ ] Package extension into a user-level systemd service (`lollypop-extension.service`).
