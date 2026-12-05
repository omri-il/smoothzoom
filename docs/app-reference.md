# SmoothZoom app reference (stack, hotkeys, structure, settings, ring)

Moved unchanged from CLAUDE.md (2026-12-05). The rules that must not break are summarised in CLAUDE.md. SmoothZoom is retired: this is reference, not a to-do.

## SmoothZoom (`src/SmoothZoom/`)

Lightweight Windows background utility for smooth, GPU-accelerated screen zooming. Designed for OBS tutorial recordings.

### Tech Stack
- **Language:** C# / .NET 8 (WPF)
- **Core API:** Windows Magnification.dll (`MagSetFullscreenTransform`) — native GPU-accelerated zoom
- **Input:** Global keyboard hooks (`WH_KEYBOARD_LL`) + mouse hooks (`WH_MOUSE_LL`)
- **UI:** WPF for Settings window + System tray via `System.Windows.Forms.NotifyIcon`
- **No NuGet dependencies** — everything is built-in .NET 8

### Hotkeys
| Shortcut | Action |
|----------|--------|
| Ctrl+Alt+Z | Toggle zoom in/out |
| Ctrl+Alt+Plus | Zoom in more (+0.25x) |
| Ctrl+Alt+Minus | Zoom out (-0.25x) |
| Ctrl+Alt+L | Toggle cursor tracking (default: off) |
| Middle-click drag | Pan the zoomed view |
| Ctrl+Alt+H | Toggle cursor highlight ring (the only way it comes on — no auto-on since 2026-09-28) |
| Ctrl+Alt+/ | Show/hide help overlay |
| Ctrl+Alt+Esc | Panic reset (instant zoom out) |

### Structure
```
src/SmoothZoom/
├── App.xaml(.cs)              # App lifecycle, tray icon, crash recovery
├── Native/
│   ├── MagnificationApi.cs    # P/Invoke: Magnification.dll
│   ├── User32.cs              # P/Invoke: hooks, cursor, monitors
│   └── Kernel32.cs            # P/Invoke: GetModuleHandle
├── Services/
│   ├── ZoomController.cs      # Core: easing, state machine, cursor tracking
│   ├── MagnificationService.cs # Zoom transform + offset math + edge clamping
│   ├── KeyboardHookService.cs # Global keyboard + mouse hooks
│   ├── ClickTranslationService.cs # Clicks while zoomed land where they appear (windowed magnifier)
│   ├── CursorHighlightService.cs # Cursor ring overlay + click ripple
│   ├── ObsRecordingWatcher.cs # obs-websocket v5 client: recording on/off → ring on/off
│   └── SettingsService.cs     # JSON persistence
├── Models/
│   └── AppSettings.cs         # Settings POCO
└── Views/
    ├── SettingsWindow.xaml(.cs)  # Settings UI
    └── HelpOverlay.xaml(.cs)    # Hotkey reference card
```

### Settings
Stored at `%APPDATA%\SmoothZoom\settings.json`. Defaults:
- Zoom level: 2.0x (range: 1.5–4.0x)
- Zoom speed: 300ms (range: 100–800ms)
- Cursor tracking: 0.25 (the dialog calls it "Loose"; `AppSettings.CursorTrackingSpeed`)
- Start with Windows: enabled (only written to the registry when Settings is saved)
- Cursor ring: yellow `#DCFFE632`, 70 px, 4 px thick, faint fill `HighlightFill` `#30FFE632`
  (`HighlightThickness` / `HighlightFill` / `ClickRipple` / `AutoRingWhileRecording` are
  settings.json-only — the dialog carries them over untouched)
- `AutoRingWhileRecording`: **false** (settings v3, below)
- **Ring size on the laptop** (HP OmniBook Ultra Flip 14): its `settings.json` has
  `HighlightRingSize: 60`. At 200% scaling a ring is 2× its size in pixels, and OBS shrinks
  that screen to 0.6× (1800 → 1080), so 60 comes out at ~72 px in the video, matching the
  home PC's 70. This is a per-machine value, never a code default. It really took effect
  only on 2026-09-29 18:48 (read back from the real file then): before, the 60 lived only
  in Claude's hidden copy (next bullet) and the laptop ran on defaults, ring 70 and auto-on.
- 🚨 **On the laptop, don't write or read the app's AppData files straight from a Claude
  desktop session.** Programs the session starts run inside Claude's MSIX package, and a
  file they CREATE under `%APPDATA%` / `%LOCALAPPDATA%` lands in
  `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\…` instead; the session then
  reads that copy in place of the real file. The installed app (started by Task Scheduler,
  outside the package) never sees it. Seen 2026-09-29: `LocalCache\Roaming\SmoothZoom\settings.json`
  (v2, ring 60, written 2026-09-27) while the real `%APPDATA%\SmoothZoom` had no file at all.
  Do both through a one-off scheduled task (Install / update → "From a Claude desktop session").

### Cursor ring, click ripple, auto-on while recording
- The ring is an ordinary topmost click-through window, so OBS **Display Capture records it**
  and OBS's F9 zoom-to-mouse (a crop filter) enlarges it with everything else.
- **Click ripple:** left click = ring colour, right click = red; grows to 2× and fades in
  350 ms, drawn inside the ring window (which is sized for it). Only while the ring is on.
  Injected clicks (`LLMHF_INJECTED`, e.g. the magnifier's click translation) are skipped so
  one click never ripples twice.
- ⚠️ **Auto-on is OFF** (`AutoRingWhileRecording: false`, since 2026-09-28). Omri: the ring
  "keeps opening by itself". He had switched it off at 09:14 and the next recording at 09:15
  switched it back on. He chose "only when I turn it on": Ctrl+Alt+H, the tray icon or the
  Start-menu entry. Settings **v3** turns it off once, on the first start of this build (the
  file is written back as v3), so setting `true` again by hand sticks. With it off the
  watcher is never created: **SmoothZoom does not talk to OBS at all**, and `obs.log` gets no
  new lines. What follows is how it works when switched back on.
- **Auto-on (when enabled):** `ObsRecordingWatcher` connects to `ws://127.0.0.1:<port>`, reading port and
  password from OBS's own `%APPDATA%\obs-studio\plugin_config\obs-websocket\config.json` on
  every connect (no copy of the secret here). `RecordStateChanged` STARTED → ring on;
  STOPPED → ring off, **but only if the watcher turned it on** — a ring switched on with
  Ctrl+Alt+H stays on, and pressing Ctrl+Alt+H mid-recording hands control back to you.
  OBS closed = retry every 5 s, treated as "not recording". Log: `%LOCALAPPDATA%\SmoothZoom\obs.log`
  (state changes and distinct errors only).

### Known Limitations
- **Multi-monitor:** `MagSetFullscreenTransform` zooms ALL monitors (Windows API limitation). OBS still captures correctly since it records a specific source.
- **Text blur during panning:** Minimized by rounding offsets to nearest pixel and adaptive cursor tracking.

