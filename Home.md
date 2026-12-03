# StreamingHub Wiki

StreamingHub is a Windows desktop app that watches your favourite **Twitch**, **Kick**
and **YouTube** streamers and records them automatically, at the highest quality they
broadcast, the moment they go live.

This wiki goes deeper than the [README](https://github.com/iluisgm/StreamingHub#readme)
on setup, day-to-day usage, and the internals of the recording pipeline. If you just want
to get the app running, the README's Installation section is the fastest path — come here
when you need more detail than fits there.

## Pages

- **[Installation](Installation)** — requirements, install steps, the browser extension,
  and the optional `libmpv-2.dll` embedded player.
- **[Usage Guide](Usage-Guide)** — adding streamers, quality caps, ranks, linked
  identities, the Player tab, and accepted link formats per platform.
- **[Recording Internals](Recording-Internals)** — the full technical reference: how each
  resolver works, the stitched-ad filter, live-edge anchoring, and container detection.
- **[Local Control API](Local-Control-API)** — every endpoint on port 5300, with request
  and response bodies, for scripting or chat-bot control.
- **[Browser Extension](Browser-Extension)** — loading it in Chromium/Firefox, what it
  does, and how it talks to the local API.
- **[Telegram Pipeline](Telegram-Pipeline)** — the optional convert + upload stage that
  ships finished recordings to a Telegram chat or topic.
- **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — symptom → likely cause, pulled
  from the project's own debugging notes.
- **[Contributing](Contributing)** — the documentation discipline this project follows and
  the house rules behind it.

## Why this isn't just a wrapper around a downloader

The interesting part of this project is the **local HLS relay** — ffmpeg never talks to a
CDN directly. Every byte is pulled through a relay running on `127.0.0.1`, which does
parallel segment prefetching, highest-quality pinning, and survives the mid-segment TLS
resets that live CDN edges throw at long-running connections. See
[Recording Internals](Recording-Internals) for the full story.

## License

MIT — see [LICENSE](https://github.com/iluisgm/StreamingHub/blob/main/LICENSE).
