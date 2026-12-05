# SmoothZoom control pipe

Moved unchanged from CLAUDE.md (2026-12-05). The rules that must not break are summarised in CLAUDE.md. SmoothZoom is retired: this is reference, not a to-do.

## Control from other programs (OBS remote, Start menu, pen button)
**The OBS dashboard's remote drives the ring again** (since 2026-10-18; Omri reversed
2026-09-28's "I want to have a separation between the tools" with "I want it all from there").
The ◎ button on the remote's main screen sends `ring toggle` through OBS-dashboard's
`smooth.py`, beside SmoothDraw's ✏️ pen · ➡️ arrow · 🔴 laser · ↶ undo · 🧹 clear (SmoothDraw
CLAUDE.md). It works from his phone too, over Tailscale. The hotkeys, the tray, the Start menu
and the pad work as before.

SmoothZoom is controlled from outside through a **named pipe** (`src/Shared/ControlPipe.cs`,
linked into the csproj; the same file is in the SmoothDraw repo for its pipe). One text
command goes in and one JSON line comes back, and every reply carries the app's current
state. Only the same Windows user can connect (`PipeOptions.CurrentUserOnly`). There are 4
instances, so a few callers at once never see "pipe busy".

| Pipe | Commands | Reply |
|---|---|---|
| `\\.\pipe\SmoothZoom.control` | `status` · `ring toggle` · `ring on` · `ring off` | `{ok, ring, auto, obs, recording}` (`auto` = the recording watcher turned it on) |

(SmoothDraw's pipe, `SmoothDraw.control` — until 2026-09-28 `SmoothAnnotate.control` — is
documented in its repo.)
- **`ring …` from any caller counts as "by hand"**, exactly like Ctrl+Alt+H. It takes over
  from auto-on, so a recording's end leaves the ring alone (`SetRingByHand`).
- Commands run on the UI thread through `ControlPipeServer.OnUi`, which gives up after
  1.5 s and replies `busy`. The reply is always written, with its own timer.
  ⚠️ **Never one timer across read + handle + write:** a slow UI moment cancels the write
  and the caller gets an EMPTY reply.
- ⚠️ **`ControlPipeServer.Send` runs on the thread pool** (`Task.Run`). Waiting on the async
  pipe calls straight from the second launch's `OnStartup` (the UI thread) deadlocks: their
  continuations queue for that same waiting thread, so the `--toggle` copy delivers its
  command and then hangs forever.
- ⚠️ **The server never calls `WaitForPipeDrain()`.** It blocks a thread with no timeout,
  so a caller that never reads holds an instance for good. After replying, it waits at
  most 2 s for the caller to hang up (`WaitForHangUpAsync`).
- A `--toggle` launched from an SSH session (session 0) exits without reaching the
  running copy in the desktop session. A real tap, or a test through an Interactive
  scheduled task, works. Python's plain `open()` on the pipe does work from SSH.
- **Measured 2026-09-27:** warm replies take 1–6 ms. The first calls after an app starts
  took up to ~1 s, so a caller should wait 1.5 s (the removed `smooth.TIMEOUT` did).
- **Command-line flags:**
  - `--toggle`: if the app is already running, send it `ring toggle` over the pipe and
    exit quietly. Otherwise start and switch on. This is what the Start-menu entry and
    the pen's top button run.
  - `--autostart`: already running = exit quietly (`start.vbs`).
  - A plain second launch still shows the "already running" box.

