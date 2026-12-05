# Build, key technical details, install / update

Moved unchanged from CLAUDE.md (2026-12-05). The rules that must not break are summarised in CLAUDE.md. SmoothZoom is retired: this is reference, not a to-do.

## Build & Run

```bash
# Requires the .NET 8 SDK, 8.0.425 on both machines:
# - laptop: C:\Program Files\dotnet (winget, 2026-09-27). A shell opened before that
#   install lacks it on PATH: open a new one.
# - home PC: portable, E:\tools\dotnet (dotnet-install.ps1 -Version 8.0.425 -NoPath,
#   2026-09-28; no admin, nothing on the full C:). Not on PATH — see "On the home PC" below.

dotnet build src/SmoothZoom/SmoothZoom.csproj
start src/SmoothZoom/bin/Debug/net8.0-windows/SmoothZoom.exe
```

### On the home PC (E:\tools\dotnet)
⚠️ **A plain `dotnet restore` fails there**: `Unable to find fallback package folder
'C:\Program Files (x86)\Microsoft Visual Studio\Shared\NuGetPackages'`. A leftover
machine-wide `C:\Program Files (x86)\NuGet\Config\Microsoft.VisualStudio.FallbackLocation.config`
names that missing folder. The env var `RestoreFallbackFolders=clear` did NOT help. What
works: a nuget.config OUTSIDE the repo — **`E:\tools\nuget-clean.config`** (since
2026-09-28: packageSources = nuget.org only, `<fallbackPackageFolders><clear /></fallbackPackageFolders>`,
and `globalPackagesFolder` = `E:\tools\nuget-packages`, so packages stay off the full C:) —
passed as `restore --configfile`, then `build` / `publish --no-restore`. Keep the CLI's own
state on E: as well: `DOTNET_CLI_HOME=E:\tools\dotnet-home`.
- **Release, one command** (since 2026-09-28 `publish.ps1` takes the SDK and the config,
  and does the restore itself):
  `$env:DOTNET_CLI_HOME='E:\tools\dotnet-home'; powershell -File deploy\publish.ps1 -Dotnet E:\tools\dotnet\dotnet.exe -NuGetConfig E:\tools\nuget-clean.config`
  (~16 s). Before that, its steps were done by hand (restore + `publish --no-restore`,
  then `start.vbs` + `install.ps1` copied beside them).

## Key Technical Details
- **Thread affinity:** All Magnification API calls must stay on UI thread (DispatcherTimer at 16ms)
- **Crash recovery:** SmoothZoom resets zoom on startup + on unhandled exceptions
- ⚠️ **DPI awareness: System-aware, NOT PerMonitorV2** (read 2026-09-28 on the home PC: its
  windows report awareness 1 at 96 DPI). The csproj's `ApplicationHighDpiMode PerMonitorV2`,
  which this line used to credit, only feeds WinForms' startup code; a WPF app takes its
  DPI mode from the manifest, and `app.manifest` declares none. On the home PC the main
  screen is 100 %, so Win32 coordinates there are its real pixels; the 150 % left screen
  is scaled by Windows.
- **Easing:** Cubic ease-in-out for zoom animation
- **Cursor tracking:** Lerp with adaptive snapping (eliminates sub-pixel jitter when still)
- **No hotkey conflicts:** SmoothZoom uses Ctrl+Alt, SmoothDraw uses F-keys + Ctrl+number (different patterns).
  ⚠️ **F9 belongs to OBS** (zoom-to-mouse, OBS-dashboard repo) — never bind it here.
  SmoothDraw's hook passes F8 on (and every key while you are not drawing), so a shared key
  fires both apps at once. SmoothDraw's undo is Ctrl+Z **without** Alt, so Ctrl+Alt+Z stays
  this app's.

## Install / update (laptop + home PC)
Both machines run the same self-contained build — no .NET needed on the target. Both can
build since 2026-09-28 (the home PC's SDK is portable, on E:, "On the home PC" above), so each
can build and install its own copy in place; the `scp` route below is for pushing a
laptop build to the home PC.

| Machine | Installed at |
|---|---|
| Laptop | `%LOCALAPPDATA%\Programs\SmoothTools` |
| Home PC (where Omri records) | `E:\apps\SmoothTools` |

(The folder keeps its old name, SmoothTools, from when both apps lived in it.)

1. **Build**, from the repo root: `powershell -File deploy\publish.ps1` (the home PC: the
   one command in "On the home PC"). It writes `publish\SmoothTools\` (gitignored):
   `SmoothZoom\`, `start.vbs`, `install.ps1`. The exe icon is `assets/smoothzoom.ico`, drawn
   by `deploy/make_icons.py` (Pillow, run once, committed; re-running it gives the same
   bytes): a yellow ring on a dark tile. The tray icon is the same icon, read back from the exe.
2. **Laptop:** `& publish\SmoothTools\install.ps1 -Target "$env:LOCALAPPDATA\Programs\SmoothTools"`
   - **From a Claude desktop session**, run it through a one-off scheduled task, so what it
     creates under AppData is real — its settings seed is the kind of file that went astray
     before (Settings → the 🚨 bullet; the Start menu was not redirected, SmoothDraw CLAUDE.md).
     How it was done 2026-09-29: a wrapper `.ps1` in `publish\` (gitignored) that runs
     `install.ps1` inside `Start-Transcript` and writes a `.done` file at the end; register
     it as an Interactive, `RunLevel Limited` task for `$env:COMPUTERNAME\$env:USERNAME`,
     start it, wait for the `.done` file, read the transcript, unregister the task. A
     one-off read or settings edit goes the same way. ⚠️ Output piped to `Set-Content` is
     held open until the script ends: wait for the end before reading it.
   - **Installed on the laptop 2026-09-29 18:45** (build of 1a35425, after SmoothDraw's
     install): `running: SmoothZoom`, SmoothAnnotate's folder and "Draw - SmoothAnnotate"
     removed, the pipe's `status` said ring off. The real `settings.json` was seeded as v3
     then (none existed), and got the laptop's `HighlightRingSize: 60` at 18:48.
3. **Home PC:** `scp -r publish/SmoothTools omrii@100.111.186.101:E:/apps/SmoothTools-incoming-<unique>`, then
   over SSH `powershell -ExecutionPolicy Bypass -File E:\apps\SmoothTools-incoming-<unique>\install.ps1 -Target E:\apps\SmoothTools`,
   then delete that folder.
   ⚠️ **Give the upload folder a name of your own** (a timestamp works) **and check it doesn't
   exist first** — two sessions may be told "update the home PC" at once. `scp -r` into an
   existing folder nests the copy (`…-incoming\SmoothTools\…`) instead of failing, and the
   other session's cleanup can delete it half-written. An `install.ps1` run from a partial
   copy stops the app first, then copies broken or missing files over the good install.
   🚨 **Never put the upload folder's name in an inline SSH command as a variable** (e.g.
   `"… Remove-Item -Recurse -Force E:\apps\\$IN"` from bash). On 2026-09-27 the backslashes
   were eaten on the way, PowerShell received `E:\apps$IN`, `$IN` was an empty PowerShell
   variable, and the cleanup ran as **`Remove-Item -Recurse -Force E:\apps`**. Only the two
   running exes survived (locked); `start.vbs` and `install.ps1` were deleted. So:
   - Write the name literally, use forward slashes (`E:/apps/…`, which PowerShell accepts
     and nothing mangles), and pass it to a script **file** that refuses anything not
     matching `^SmoothTools-incoming-[A-Za-z0-9-]+$` before it installs or deletes.
   - Delete with `-LiteralPath` only.
   ⚠️ **A large `scp` to the home PC can stop partway and still exit 0.** Twice on
   2026-09-27 it stopped at ~52 MB of a 72 MB exe, leaving a truncated exe beside a complete
   `install.ps1`. What worked: 8 MB chunks, each `scp`'d with a timeout and a retry (the 21
   chunks took ~40 s). Then reassemble on the home PC and check every file's SHA-256 against
   a manifest before installing, and let the install refuse any folder not marked verified.
   Those helper scripts live outside the repo so far. If you deploy to the home PC more than
   once, add them to `deploy/`.

What `deploy\install.ps1` does (safe to re-run; that is how you update):
- Stops SmoothZoom, waits for it to exit, and copies the new files in. Windows can hold an
  exe's file lock for a moment after the process ends, so the copy retries.
  **Run from the install folder itself** (`-Target` = where the script sits) it copies
  nothing and leaves SmoothZoom running — how the 2026-09-28 cleanup went in without a new
  `SmoothZoom.exe` (a new build would get a new Smart App Control verdict on the laptop).
- **Removes what SmoothAnnotate left** (since 2026-09-28): the install's `SmoothAnnotate\`
  folder — only a folder of that name with `SmoothAnnotate.exe` inside, deleted with
  `-LiteralPath`; a locked one warns and is finished by a re-run — and the Start-menu entry
  `SmoothTools\Draw - SmoothAnnotate.lnk`. It no longer starts, stops or copies
  SmoothAnnotate. ⚠️ **On a machine that still has SmoothAnnotate, install SmoothDraw
  first** (its CLAUDE.md → Install / update) and check it runs; only then this.
- Registers the logon scheduled task **"SmoothTools"**, which runs `start.vbs` from the install
  folder. `start.vbs` launches SmoothZoom with `--autostart` (only if the exe is there: a
  missing one would pop a "file not found" box, and the task stays blocked while it is
  open), and one that is already running exits quietly. The task starts it in the logged-on
  desktop. That is why it also works over SSH, where a process launched directly would run
  in invisible session 0.
  ⚠️ Run from a plain desktop shell on the home PC (2026-09-28), re-registering that task
  failed with **"Access is denied"**. It had been registered over SSH. Until then the
  script stopped right there, with the apps already stopped and the new files copied. Now
  it keeps the existing task when that task runs the same `start.vbs`, warns, and goes on.
  If the app is ever found stopped after an install, `Start-ScheduledTask SmoothTools`.
  ⚠️ Never make `start.vbs` ask WMI which apps are running: a process stopped a moment
  earlier stays listed while anything still holds a handle to it (install.ps1's own
  PowerShell does), so an app gets skipped after an update.
  ⚠️ The task runs at Task Scheduler's default priority, so SmoothZoom (started through
  `wscript`) runs **BelowNormal** (seen 2026-09-28). SmoothDraw's task asks for normal.
- Writes the **Start-menu** entry `Start Menu\Programs\SmoothTools\Cursor ring - SmoothZoom`.
  It runs the exe with `--toggle`, so a tap switches the ring on and off. It can be pinned
  to the taskbar or picked for the pen's top button. The name is English because
  WScript.Shell reads Hebrew-named `.lnk` files as empty.
- 🚨 **The laptop has Smart App Control ON** (last read 2026-09-29 ~18:40: `Get-MpComputerStatus` →
  `SmartAppControlState: On`; the home PC is Off. Omri was given the steps to turn it off
  himself, since it's a security setting; re-read it before relying on this line). SAC blocks
  unsigned programs it has no good cloud verdict for. **Every new build is judged again, and
  the verdict varies** — a build can be blocked and the next one let through (CHANGELOG). So
  after any update, check that the app is running on the laptop. Last seen: the build of
  1a35425 was let through, running within 10 s and no 3077 (2026-09-29 18:45).
  🚨 **The verdict can also turn on a build already installed:** on 2026-10-10 11:28 that same
  `SmoothZoom.exe` (running since 10-08, started by the logon task) was BLOCKED when the Start-menu
  entry launched it again (3077 + a Smart App Control event 3118; the running copy kept running).
  So after a laptop restart SmoothZoom may not start at all — `Get-Process SmoothZoom` first when
  "the ring doesn't come on". The same day SmoothDraw.exe was still let through. That is why the
  Ajazz pad's ring key types Ctrl+Alt+H into the running app instead of using this entry
  (davinci-automation CLAUDE.md surface 6 → ◎). A block is CodeIntegrity
  event 3077, "did not meet the Enterprise signing level requirements". Launched by `start.vbs`, the block shows up as a
  "Windows Script Host" error box. The check: `Get-WinEvent -LogName
  'Microsoft-Windows-CodeIntegrity/Operational'`, event 3077 naming the exe. Never try to
  get around SAC. The only ways forward are Omri turning it off, or a real code-signing
  certificate.
- ⚠️ **A NEW build can start late, once — which is NOT a block.** On its first run an unknown
  unsigned exe is held for a cloud check (Defender cloud-protection events 2010 at that
  moment): it starts 20 s–2 min late, and the install prints no app on its `running:` line.
  Tell the two apart before waiting: a **block** is a CodeIntegrity
  3077 naming the exe (above), and waiting never ends it. No 3077 = wait and check again.
  During the hold the file also reads as "in use", so an install run straight after another
  can fail its copy; re-run it.
- Makes the task the **only** autostart. It seeds `%APPDATA%\SmoothZoom\settings.json` with
  `StartWithWindows: false` (only if there is no settings file yet) and removes SmoothZoom's
  HKCU `Run` value. A second instance would pop an "already running" box.
- Ends by printing `running: SmoothZoom`. (`obs.log` says `connected to OBS` only if
  `AutoRingWhileRecording` was switched back on.)

