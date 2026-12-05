# SmoothZoom

🪦 **Retired 2026-10-18: the ring moved into SmoothDraw; nothing installs from here.** Omri: "I
don't use SmoothZoom; the only thing I want from it is the ring. Move it into SmoothDraw and we
can say goodbye to SmoothZoom." The ring, its click ripple, Ctrl+Alt+H and the pipe's
`ring toggle` / `ring on` / `ring off` are SmoothDraw's now (`\\.\pipe\SmoothDraw.control`, its
CLAUDE.md → "The cursor ring"); the zoom and the OBS recording watcher were not carried over.
SmoothDraw still reads this app's `%APPDATA%\SmoothZoom\settings.json` for ring values it does
not set itself (the laptop's size 60), so keep that file. Still installed only on the home PC
(`E:\apps\SmoothTools`, task "SmoothTools"). Removed from the laptop 2026-10-18 (task, folder,
Start-menu entry; its settings.json kept). Kept for its history.

WPF desktop tool for video tutorial recording: smooth screen zoom and a cursor ring.
Why things are the way they are (dated incidents and decisions): `CHANGELOG.md`, not auto-loaded.

➡️ **The drawing app is no longer here.** SmoothAnnotate became **SmoothDraw** on
2026-09-28: its own repo (`github.com/omri-il/SmoothDraw`, `C:\Users\omrii\Projects\SmoothDraw`),
with its history, and its own install, logon task and Start-menu entry. Anything about
drawing, the toolbar, the dot, undo, touch and pen, or `touch-test.ps1` → that repo's
CLAUDE.md. What is left of it here is only the cleanup in `deploy/install.ps1` (below).

## Repo layout
```
src/SmoothZoom/        the ring + screen zoom app (below)
src/Shared/ControlPipe.cs   the control pipe ("Control from other programs") — the SAME file
                       is in the SmoothDraw repo, compiled into SmoothDraw: change both
deploy/                publish.ps1 · install.ps1 · start.vbs · make_icons.py ("Install / update")
assets/                smoothzoom.ico (drawn by deploy/make_icons.py)
```
## Where the rest went (read before you touch the area)
SmoothZoom is retired, so its long reference sits in `docs/`, word for word:
- `docs/app-reference.md`: tech stack, hotkeys, structure, settings, the ring and auto-on, known limits.
- `docs/control-pipe.md`: the pipe `\.\pipe\SmoothZoom.control` (`status` · `ring toggle|on|off`) and the `--toggle` / `--autostart` flags.
- `docs/build-and-install.md`: build, the home PC's SDK (`E:\tools\dotnet`, `E:\tools\nuget-clean.config`), key technical details, install / update (task "SmoothTools", folder `E:\apps\SmoothTools`).

## Rules that must not break
- **Keep `%APPDATA%\SmoothZoom\settings.json`** (the laptop's `HighlightRingSize: 60`): SmoothDraw reads it for ring values it does not set.
- **The ring never comes on by itself.** `AutoRingWhileRecording` stays `false` (Omri, 2026-09-28: the ring "keeps opening by itself"; he chose "only when I turn it on"). With it off, SmoothZoom does not talk to OBS at all.
- 🚨 **From a Claude desktop session, never write or read an app's AppData files straight.** Programs the session starts run inside Claude's MSIX package and what they create under AppData lands in `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\...`. Use a one-off scheduled task (SmoothDraw CLAUDE.md, "Build and install").
- **Pipe:** never one timer across read + handle + write; `ControlPipeServer.Send` runs on the thread pool; the server never calls `WaitForPipeDrain()`. `src/Shared/ControlPipe.cs` is the SAME file as in SmoothDraw: change both.
- **Installing on the home PC over SSH:** give the upload folder a name of your own and check it does not exist first; 🚨 never put its name in an inline SSH command as a variable (on 2026-09-27 that ran `Remove-Item -Recurse -Force E:\apps`); write the name literally with forward slashes, delete with `-LiteralPath` only; a large `scp` can stop partway and still exit 0, so use 8 MB chunks and check SHA-256.
- On a machine that still has SmoothAnnotate, install SmoothDraw first and check it runs; only then this repo's cleanup. Never make `start.vbs` ask WMI which apps run.
- **Smart App Control: never try to get around it** (only Omri turning it off, or a real code-signing certificate). A block = CodeIntegrity event 3077. A new build can also start 20 s to 2 min late: not a block. Current state: OFF on the laptop since 2026-10-27 (SmoothDraw CLAUDE.md / CHANGELOG); the "laptop ON" lines in `docs/build-and-install.md` are older.
- Ctrl+Alt+Z is this app's; SmoothDraw's undo is Ctrl+Z without Alt. Never bind OBS's zoom-to-mouse key here: the old text says F9, SmoothDraw's CLAUDE.md says F8 since the swap of 2026-10-13 (see `docs/build-and-install.md`, "No hotkey conflicts").
- No tests, no CI, nothing on the VPS. Merging deploys nothing.
