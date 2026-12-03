# Installation

## Requirements

| Requirement | Notes |
|---|---|
| Windows 10 or 11 | The UI shell (`pywebview`) is Windows-only. |
| **WebView2 Runtime** | Built into Windows 11. On Windows 10 it normally arrives bundled with Edge; if missing, install the [Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) from Microsoft. |
| **Python 3.10+** | |
| **ffmpeg** on `PATH` | `winget install Gyan.FFmpeg`, or drop `ffmpeg.exe` directly in the project folder. |
| Python packages | `pip install -r requirements.txt` |

### Optional: embedded mpv player

`libmpv-2.dll` is **not** included in the repository — it's a ~117 MB binary. It's only
needed for the optional embedded *mpv* preview backend; VLC and external-player paths
(mpv/VLC/ffplay as a separate window) work without it.

To enable it: download `libmpv-2.dll` from [mpv.io](https://mpv.io/installation/) and drop
it into `src/` (the app adds `src/` to its DLL search path at startup). Then uncomment
`python-mpv>=1.0.5` in `requirements.txt` and `pip install` it.

## Install steps

```bash
git clone https://github.com/iluisgm/StreamingHub.git
cd StreamingHub
pip install -r requirements.txt
```

Run it with the launcher:

```bash
StreamingHub.bat
```

or directly:

```bash
python src/app.py
```

**Single instance only** — the local control API binds port 5300 at startup. A second
instance detects the port is taken and exits immediately with an error instead of running
alongside the first.

## Where StreamingHub keeps its data

| What | Location |
|---|---|
| Main config (streamers, ranks, settings) | `~/.streaminghub_config.json`, with 3 rotating `.bak`/`.bak2`/`.bak3` backups |
| Audit log (every add/remove/rank change) | `%LOCALAPPDATA%\StreamingHub\streamers_audit.log` |
| Application log | `%LOCALAPPDATA%\StreamingHub\streaminghub.log` (rotates at 5 MB, 3 backups) |
| Crash log | `%LOCALAPPDATA%\StreamingHub\streaminghub_crash.log` |
| Telegram pipeline config | `Pipeline/pipeline_settings.json` (see [Telegram Pipeline](Telegram-Pipeline)) |

The config directory is deliberately kept out of `%LOCALAPPDATA%` for the *main* config
(it lives next to the user's home folder) but logs are written under `%LOCALAPPDATA%`
rather than next to the source — if the project folder is cloud-synced (OneDrive,
Dropbox), sync file locks break log rotation and cause constant sync churn.

## Browser extension (optional)

See [Browser Extension](Browser-Extension) for full detail. Quick version:

**Chrome/Edge:** go to `chrome://extensions`, enable Developer mode, choose *Load
unpacked*, and select `extension/Chromium`.

**Firefox:** go to `about:debugging`, choose *This Firefox*, then *Load Temporary Add-on*,
and select `extension/Firefox/manifest.json`. (Firefox temporary add-ons unload on
restart — reload it each session, or package it permanently if you want it to persist.)

## Next steps

- [Usage Guide](Usage-Guide) — adding your first streamer.
- [Telegram Pipeline](Telegram-Pipeline) — if you want finished recordings auto-uploaded
  somewhere.
