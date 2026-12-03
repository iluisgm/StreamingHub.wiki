# Usage Guide

## Adding a streamer

Type a username, or paste a channel link, and pick the platform — it's auto-detected from
a pasted link. Accepted input forms:

| Platform | Forms |
|---|---|
| Twitch | `someone` · `twitch.tv/someone` · `https://www.twitch.tv/someone/videos` |
| Kick | `someone` · `kick.com/someone` |
| YouTube | `@handle` · `youtube.com/@handle` · `/channel/UC…` · `/c/name` · `/user/name` · a video or live link: `watch?v=…` · `youtu.be/…` · `/live/…` · `/shorts/…` |

A **YouTube video or live link** works too — StreamingHub looks up which channel it
belongs to and adds that channel, so you can paste straight from the address bar while
watching a stream. This takes a second or two (it's a real lookup against YouTube), and
the video id itself is never stored, because it changes with every broadcast.

A link that names no channel — a Twitch `/videos/…` or `/directory` page, a YouTube
playlist or search URL — is rejected with an explanation instead of being silently added
under a guessed name (this used to be a real bug: a pasted video link could create a
streamer literally named `watch`, permanently stuck offline).

## Recording

- Tick **AUTO** to record that streamer automatically whenever they go live, or hit **REC**
  to start immediately.
- Recordings land in your configured output folder, named
  `<TAG>_<streamer>_<YYYY-MM-DD_HH-MM-SS>[_partN].<ext>` — e.g.
  `TW_someone_2026-07-29_14-02-11.mp4`. Tags are `TW` / `KK` / `YT`.
- Twitch records to `.mp4`; Kick and YouTube record to `.ts`. See
  [Recording Internals](Recording-Internals) for why.

### Quality caps

A global cap (Unlimited / 1080p / 720p / 480p) applies to every streamer by default; a
per-streamer override beats the global cap when set. The relay pins the master playlist
down to a single variant at or under the cap, so a stream can't silently drop to a lower
resolution partway through a recording.

**Auto-downgrade** (optional): a stream that persistently loses segments is restarted one
quality step lower, without disturbing your other recordings.

### File splitting

Recordings automatically split into a new file once they hit your configured size limit.
Both `.mp4` and `.ts` splitting are supported — see
[Recording Internals § Output](Recording-Internals#output) for the ffmpeg flags that make
`.mp4` splitting possible.

## Monitoring & UI

- Dark violet UI in a native window (Windows WebView2 — no browser involved), with
  collapsible per-platform groups and drag-rectangle multi-select.
- **Player tab** — open several streamers as live tiles in a muted grid; click one for
  Theater mode with player controls, REC/Stop and an AUTO toggle.
- **Stream preview** — watch any live channel in mpv / VLC / ffplay, or embedded in-app.
- **1–5 star ranks** with a rank filter, shared across the Recorder and Watchlist.
- **Watchlist** — a view-only list with live online/offline status, for channels you want
  to track without recording.
- **Linked identities** — link the accounts one streamer has on different platforms so
  their rank stays in sync and you get warned before double-recording the same person.
- **Audit log** — every add, remove and rank change is appended as one JSON line to
  `%LOCALAPPDATA%\StreamingHub\streamers_audit.log`.
- Desktop notifications, system tray, activity log, and dropped-segment warnings.

## Config safety

The settings file keeps 3 rotating backups and self-restores from the newest readable
backup if it's ever corrupt at startup, instead of starting empty and silently
overwriting your streamer list on the next save.

## Where to next

- [Local Control API](Local-Control-API) — script StreamingHub, or wire up a chat bot.
- [Browser Extension](Browser-Extension) — one-click add from a channel page.
- [Telegram Pipeline](Telegram-Pipeline) — auto-upload finished recordings.
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — if something isn't behaving.
