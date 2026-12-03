Plan: Lollypop GTK3 — Apple-inspired Picture-in-Picture Music Player
Goal
Add a polished, floating Picture-in-Picture (PiP) music player to the existing Lollypop extension. The PiP player reuses the existing visualizer, lyrics backend, queue, artwork pipeline, and wallpaper-driven accent system. It is triggered from a dedicated toolbar button alongside the existing right-panel toggle and behaves like Apple's macOS Music mini-player / Now Playing interfaces.
Constraints and Assumptions
- Must reuse existing components: The visualizer (SimpleVisualizer), lyrics (SyncedLyricsView), queue (QueueSection), artwork pipeline (AlbumArtwork + caching), and colour system (PaletteStyler/AmbientStyler/WallpaperAccentProvider) are already working and must not be duplicated.
- Lollypop API only: Use only the installed Lollypop's public signals and properties (App().player, App().settings, App().art_helper). Do not invent new APIs.
- GTK3 + Python: No Qt, Electron, or web tech. Cairo for drawing where already used.
- Wayland/Hyprland compatible: No X11-specific window hacks. Use Gtk.WindowTypeHint.DIALOG + set_keep_above(True) where supported; fall back gracefully.
- Non-breaking: The existing right-side Now Playing panel and bottom player bar must continue working exactly as before.
- Reversible: Every modified file is backed up; changes can be rolled back with patcher.py --restore.
Key Decisions
Decision	Rationale
New package ui/pip/	Keeps PiP code isolated; avoids polluting the existing ui/ modules.
Reuse SimpleVisualizer via shared rendering logic	The visualizer widget cannot be parented in two containers simultaneously. Extract the drawing + smoothing logic into a VisualizerCore class; instantiate independent Gtk.DrawingArea widgets for PiP and right panel, both fed by the same CavaFeed / spectrum source.
Single WallpaperAccentProvider callback	The provider already supports one callback. PiP registers its own listener that forwards the accent to its views and CSS providers.
PiP button in ToolbarEnd	The toolbar's end section (ToolbarEnd) is the correct place for view toggles (miniplayer, fullscreen). Adding a PiP toggle there matches Lollypop's patterns.
Independent Gtk.Window with DECORATED=False	Provides a borderless, draggable floating window. set_keep_above(True) works on X11 and most Wayland compositors (Hyprland supports it via layer-shell protocol; fallback to normal window if not).
Two view classes: CompactView / ExpandedView	Clean separation; each manages its own child widgets. A PiPController swaps them on expand/collapse.
Progress/seeking via Lollypop's ProgressPlayerWidget where possible	The native widget already handles seeking and time display. Embed it directly in Compact; replicate its behaviour in Expanded for consistency.
Lyrics/Queue/Volume as stacked pages in ExpandedView	Use a Gtk.Stack with a Gtk.StackSwitcher (or custom segment control) for the three secondary views. Reuse SyncedLyricsView, QueueSection, and a new thin volume slider.
Artwork crossfade via Cairo	The existing AlbumArtwork draws with Cairo. Add a simple opacity crossfade on track change in the PiP artwork widget.
Work Items (12 Stages)
W1 – Inspection & Integration Strategy Report
Document exact Lollypop APIs: App().player signals (current-changed, status-changed, volume-changed, seeked, queue-changed, playback-setted), App().settings signals, App().art_helper, ToolbarEnd injection point, WallpaperAccentProvider callback, SimpleVisualizer public API.
W2 – Create ui/pip/ Package Skeleton
Create 14 files: __init__.py, pip_window.py, pip_controller.py, compact_view.py, expanded_view.py, lyrics_view.py, queue_view.py, artwork_widget.py, visualizer_widget.py, playback_controls.py, progress_widget.py, animations.py, theme.py, styles.css.
W3 – Floating Window & Lifecycle (pip_window.py)
PiPWindow: borderless, draggable (Gtk.GestureDrag), keep-above, position persistence via GLib.Settings, mode switching with crossfade, show/hide without destroy.
W4 – Toolbar PiP Button Injection
Add Gtk.ToggleButton to ToolbarEnd (next to miniplayer/fullscreen), icon view-fullscreen-symbolic/pan-down-symbolic, tooltip "Picture-in-Picture", View menu action, optional Ctrl+Shift+M accelerator.
W5 – Compact View (420×116)
Horizontal layout: artwork (80–88px, rounded, crossfade), title/artist (ellipsized), playback controls (prev/play/next/expand), bottom progress bar (4px Gtk.Scale + time labels).
W6 – Shared Visualizer Core (visualizer_widget.py)
Extract VisualizerCore (pure Python: points, target, smoothing, accent, phase, tick, set_target, set_color, get_smoothed_points) + VisualizerDrawingArea (Cairo render wrapper). Refactor SimpleVisualizer to use both; preserves existing API.
W7 – Audio Source Sharing for Visualizer
Expose get_cava_feed() singleton from widget_injector.py; share CavaFeed and spectrum attach logic; reference-count start()/stop() so only one cava process runs for both visualizers.
W8 – Expanded View (720×380)
Three regions: large artwork (180px), playback info + VisualizerDrawingArea + controls, bottom Gtk.Stack with StackSwitcher for Lyrics (wrap SyncedLyricsView), Queue (lightweight PiPQueueView reusing _UpNextRow/_upcoming), Volume (Gtk.Scale bound to player volume).
W9 – Theme & Accent Integration (theme.py, styles.css)
PiPTheme with Gtk.CssProvider (priority USER + 2), on_accent_changed(rgb) callback from WallpaperAccentProvider, CSS template with @accent placeholder for all colours (buttons, progress, visualizer, artwork shadow).
W10 – Playback Synchronisation
Connect all App().player signals (current-changed, status-changed, seeked, volume-changed, queue-changed, playback-setted) and App().settings (shuffle, repeat) in PiPController; all handlers via GLib.idle_add.
W11 – Window Behaviour Polish (Wayland/Hyprland)
set_type_hint(DIALOG), set_keep_above(True), set_skip_taskbar_hint(True), set_skip_pager_hint(True), drag via GestureDrag on background, cleanup on App().window destroy.
W12 – End-to-End Testing
Verify all 14 test criteria from spec Stage 6.
Risks & Mitigations
Risk	Mitigation
SimpleVisualizer stops cava on unmap	Refactor CavaFeed to be reference-counted
Wayland keep_above not respected	Accept limitation; document in README
Accent CSS flicker	Detached CssProvider + atomic swap + CSS transitions
Stale state when PiP hidden	PiPController caches TrackInfo, reapplies on show
QueueSection assumes right panel	Create lightweight PiPQueueView with own ListBox
SyncedLyricsView height expectations	Wrap in ScrolledWindow with set_min_content_height(200)
Out of Scope
- Miniplayer replacement, album-art accent for PiP, fullscreen lyrics from PiP, equaliser/sleep timer/AirPlay, multiple PiP windows.
Install / Rollback Commands
cd ~/Projects/lollypop-extension
make install          # runs patcher.py, generates theme, installs CSS
lollypop              # click PiP button in headerbar (next to miniplayer toggle)
# Rollback:
sudo python ui/patcher.py --restore
make clean-css
rm -rf ~/.cache/lollypop-extension
Model Recommendation for Implementation
Recommended: claude-3.5-sonnet (or claude-3.5-sonnet-v2)
Rationale:
- This is a large, multi-file GTK3/Python project requiring precise API usage, signal handling, and Cairo drawing.
- The codebase uses advanced GTK patterns: Gtk.CssProvider priority layering, GLib.idle_add thread safety, GObject signals, cairo drawing, GStreamer spectrum, cava subprocess management.
- Architecture decisions (visualizer core extraction, audio source sharing, CSS provider management) need careful reasoning — Claude 3.5 Sonnet excels at systems-level Python/GTK design.
- The existing code is well-structured but dense; a model with strong code-reading ability will avoid subtle bugs (e.g., the CavaFeed reference-counting issue, SimpleVisualizer map/unmap lifecycle).
- Budget: This plan is ~12 work items; Claude 3.5 Sonnet's 200k context window can hold the entire codebase + plan in one session, minimizing re-reads.
Alternative (if cost-sensitive): gpt-4o — also strong at GTK/Python but slightly less reliable on complex Cairo/GStreamer interactions.
Do not use: Smaller models (Llama 3.1 8B, Nemotron 3 Ultra) — they will hallucinate GTK API signatures and break the existing visualizer/lyrics integration.