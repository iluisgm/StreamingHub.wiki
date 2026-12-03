# Troubleshooting & FAQ

## Recording symptoms

| Symptom | Likely cause |
|---|---|
| Recording starts hours behind live | Live-edge anchoring bypassed on the relay — see [Recording Internals § Live-edge anchoring](Recording-Internals#live-edge-anchoring) |
| Twitch file won't play / no video | fMP4 recorded into `.ts`, or the `EXT-X-MAP` init segment never reached ffmpeg |
| Duplicated frames on Twitch | `#EXT-X-TWITCH-PREFETCH` hint segments not being stripped |
| Every Kick channel shows online | Liveness gated on `playback_url` instead of `livestream.is_live` |
| A channel silently stops being watched | A resolver returned `False` where it meant `None` — see the tri-state `is_live` contract in [Recording Internals](Recording-Internals) |
| YouTube channel never resolves | Its handle or `UC…` id got lowercased somewhere along the way |
| Constant dropped-segment warnings | Ad-break discontinuities being miscounted as dropped segments |
| Twitch recording is the purple "Commercial break in progress" slate | Stitched-ad filter not armed for that rendition |
| Twitch recording never starts, ffmpeg exits immediately | A zero-segment (all-ad) playlist was served instead of being held |
| Twitch recording killed ~60 s in, before any content | The stall detector's ad grace period didn't apply |
| Twitch recording skips or refetches after an ad break | Media-sequence numbering reverted to upstream's once ad segments scrolled out of the window |
| Gradual quality drop mid-recording | Variant pinning not applied to that master playlist |

For the mechanics behind each of these, see [Recording Internals](Recording-Internals).

## General

**A second copy of StreamingHub won't start.**
By design — the local control API binds port 5300 at startup, so a second instance exits
immediately with an error. Close the first instance before starting another.

**Do I need `libmpv-2.dll`?**
Only for the optional embedded *mpv* preview backend. VLC and external-player previews
(mpv/VLC/ffplay opened as a separate window) work without it. See
[Installation § Optional: embedded mpv player](Installation#optional-embedded-mpv-player).

**Why does pasting a video link take a second or two?**
Resolving a YouTube video/live link to its channel is a real network lookup against
YouTube (via `yt-dlp`), not a local guess — see
[Usage Guide § Adding a streamer](Usage-Guide#adding-a-streamer).

**My settings file looks corrupted / my streamer list is empty after a crash.**
The main config keeps 3 rotating backups (`.bak`/`.bak2`/`.bak3`) next to
`~/.streaminghub_config.json`, and StreamingHub restores from the newest readable one
automatically at startup rather than starting empty. If you still lost data, check those
backup files directly.

**Where are the logs?**
`%LOCALAPPDATA%\StreamingHub\streaminghub.log` (application log, rotates at 5 MB) and
`streaminghub_crash.log` (crash traces) in the same folder. See
[Installation § Where StreamingHub keeps its data](Installation#where-streaminghub-keeps-its-data).

**The Telegram pipeline won't authenticate.**
Double-check `telegram_api_id` / `telegram_api_hash` from
[my.telegram.org](https://my.telegram.org), and that `telegram_session_dir` points to a
folder StreamingHub can write to. See [Telegram Pipeline](Telegram-Pipeline).

## Didn't find your issue?

Open an issue on the [repository](https://github.com/iluisgm/StreamingHub/issues) with
your StreamingHub version, the platform involved, and the relevant lines from
`streaminghub.log`.
