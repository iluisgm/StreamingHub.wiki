# Recording Internals

The deep reference for how StreamingHub turns a channel name into a playable file. This
mirrors [docs/RecordingLogics.md](https://github.com/iluisgm/StreamingHub/blob/main/docs/RecordingLogics.md)
in the repo, written so another engineer can pick the pipeline up cold. Every platform
fact below was verified against the live services, not inferred from documentation.

## The pipeline in one line

```
resolver (channel name → manifest URL) → hls_relay (127.0.0.1) → ffmpeg -c copy → file
```

The division of labour matters: **a resolver never downloads anything.** It returns an
HLS master-playlist URL and nothing else. The relay owns every byte. This is what keeps
prefetching, quality pinning and bandwidth metering working uniformly across platforms
instead of being reimplemented per site — and it's why `yt-dlp` is imported as a library
for YouTube rather than invoked as a downloader.

## Resolver contract

Each of `twitch.py`, `kick.py`, `youtube.py` exposes exactly:

```python
def is_live(username: str) -> Optional[bool]
def get_stream_url(username: str, max_retries: int = 1) -> Optional[str]
def parse_username(raw: str) -> Optional[str]
```

### The tri-state `is_live` is the important part

| Return | Meaning | Monitor behaviour |
|---|---|---|
| `True` | live now | start recording |
| `False` | confirmed offline | keep polling |
| `None` | **the check failed** | keep polling, do not treat as offline |

Collapsing `None` into `False` is the single easiest way to break this app: a channel
whose check errored (network blip, extractor breakage, rate limit) would be recorded as
offline, and a transient failure at the wrong moment silently loses a broadcast.

`recorder.py` dispatches on the site key (`twitch` / `kick` / `youtube`) and never
imports a platform module directly at module scope.

## Twitch

**Resolve:** POST `https://gql.twitch.tv/gql` with header
`Client-ID: kimne78kx3ncx6brgo4mv6wki5h1ko` — the public client id the site's own web
player uses. No account, no registered application, no API key.

Persisted query `PlaybackAccessToken` builds the `usher.ttvnw.net` master playlist URL
from the returned `{value, signature}` pair.

**Liveness:** usher returns **HTTP 404** when the channel is offline — cheaper and more
reliable than scraping the channel page. A null `streamPlaybackAccessToken` means the
channel doesn't exist or is banned, which is logged distinctly from offline.

**Token lifetime:** the access token expires in roughly 20 minutes, but this does *not*
cap recording length — the variant playlist URL returned by usher carries no token, so a
session keeps working long after the access token would have expired.

### Three Twitch-specific playlist quirks

**Container varies per channel.** Some Twitch channels serve fMP4/CMAF (the media
playlist carries `#EXT-X-MAP` pointing at an init segment); others serve plain MPEG-TS —
both observed across different channels on the same day. The container is therefore
**detected, not assumed**: `hls_relay.stream_container(label)` reports `"mp4"` / `"ts"` /
`None` based on whether `#EXT-X-MAP` was seen, and `recorder.detect_container()` prefers
that observation. Twitch defaults to `.mp4` for the first moments of a recording before
that detection lands, since ffmpeg remuxes TS into MP4 without complaint (the reverse
fails).

**`#EXT-X-TWITCH-PREFETCH`.** Twitch's low-latency hint lines carry URIs for segments
still being written. They aren't normal segments — recording them would duplicate data
that arrives moments later in a regular `#EXTINF` entry. The relay strips them alongside
the standard LL-HLS tags.

**Ads are stitched into the stream itself** — see below.

### Stitched ads

Twitch splices its ads into the HLS stream server-side. An ad break isn't a separate URL a
player can skip; it's ordinary segments in the ordinary media playlist. **Every new
anonymous playback session gets a ~30 s preroll**, so without filtering the first half
minute of *every* Twitch recording was the purple "Commercial break in progress" slate,
and each mid-roll landed in the middle of the file.

There's no request-side opt-out — `PlaybackAccessToken` was tested with `playerType` set
to `site`, `embed`, `autoplay`, `picture-by-picture` and `thunderdome`; all five return
`server_ads=True`, and the token is signed so it can't be edited. The ads are removed in
the relay instead, in the playlist itself.

What the markers look like:

```
#EXT-X-DATERANGE:ID="stitched-ad-…",CLASS="twitch-stitched-ad",DURATION=30.235,
                 X-TV-TWITCH-AD-ROLL-TYPE="PREROLL",X-TV-TWITCH-AD-POD-LENGTH="1",…
#EXT-X-DISCONTINUITY
#EXTINF:2.000,Amazon|2474283100494      ← ad: the title is the ad's creative id
#EXTINF:2.000,live                      ← broadcast: the title is "live"
```

The **`#EXTINF` title** is the discriminator; the `CLASS="twitch-stitched-ad"` DATERANGE
is the safety gate — filtering only arms for a rendition once one has actually been seen,
so if Twitch ever changes the title convention the filter degrades to a no-op instead of
discarding the whole broadcast.

Five things the filter has to get right, each of which fails silently if skipped:

- **`#EXT-X-MEDIA-SEQUENCE` is recomputed** per rendition, once per segment URL, so a
  segment keeps one number for the life of the recording — reverting to upstream's
  numbering once ad segments scroll out of the window would snap the sequence mid-recording.
- **`#EXT-X-MAP` follows its own segments** — on an fMP4 channel the ad pod has its own
  init segment, and emitting it for live segments hands ffmpeg the wrong init section.
- **The container is latched from live segments only** — an ad-only playlist filters down
  to zero segments, so latching a container off a preroll never happens.
- **A zero-segment playlist is never served** — ffmpeg exits in well under a second on one.
  When filtering leaves nothing, the relay holds the playlist request open (up to 120 s)
  and re-polls upstream until real content appears, rather than handing ffmpeg an empty
  window.
- **The gap is marked, not bridged** — a dropped ad leaves a real hole in the timeline, so
  an `#EXT-X-DISCONTINUITY` is guaranteed at the boundary. The content that played during
  the ad is genuinely gone; that's the intended outcome.

**Companion change in the recorder:** the stall detector normally hard-kills ffmpeg after
60 s without the output file growing. A filtered ad break means zero bytes for its full
length, so while the newest segment in the window is an ad, the stall clock is pushed
forward instead of firing (bounded to 300 s per break).

**Preview and Player tiles opt out of ad-holding** — those consumers are hls.js, whose
manifest timeout (10 s) is well under the ~30 s a preroll runs, so holding the request
would give a preview that never loads instead of one without ads. Previews show the ad and
start immediately, exactly like twitch.tv; only recordings are worth waiting for.

Kick and YouTube are untouched: the filter is gated on the relay's mode.

## Kick

**Resolve:** GET `https://kick.com/api/v2/channels/<slug>` with an ordinary desktop
User-Agent. **Plain `requests` passes Cloudflare** — verified against multiple channels.
No TLS-fingerprint impersonation or headless browser needed.

**The trap:** the response's `playback_url` (an Amazon IVS master playlist) stays
populated even when the channel is *offline*. Gating on its presence would report every
known channel as live forever — liveness is gated solely on `livestream` being a non-null
object with `is_live` true.

**404 handling:** a nonexistent channel returns HTTP 404 with a **valid JSON** body. A
"catch JSONDecodeError → check failed" strategy never fires on it, so the resolver checks
the status code first: 404 → `False` (confirmed absent), other non-200 → `None`, non-JSON
body → `None`.

Segments are MPEG-TS with no `#EXT-X-MAP`, so Kick needs none of Twitch's fMP4 handling.

## YouTube

**Resolve:** `yt_dlp.YoutubeDL(...).extract_info(f"https://www.youtube.com/@{handle}/live", download=False)`
→ `is_live`, the current live video id, and the HLS master playlist URL.

**Store the handle, never a video id** — the id changes with every broadcast, so a stored
watch URL resolves to a stale or deleted video.

**A pasted video/live link still names a channel.** `channel_from_video_url()` accepts
`watch?v=…`, `youtu.be/…`, `/live/…` and `/shorts/…`, and asks yt-dlp (in a mode that skips
format enumeration) who published it — returning the **handle**, not the `UC…` id, since
the recorder lowercases every stored streamer name and a lowercased channel id matches no
channel.

**Never guess a name from a URL path.** When a platform's own `parse_username()` returns
`None`, it has already decided the URL isn't a channel; falling back to the first path
segment is how `youtube.com/watch?v=…` once became a streamer literally named `watch`,
permanently offline.

**Case sensitivity** — YouTube handles and `UC…` channel ids are case-sensitive and are
never lowercased, unlike Twitch and Kick logins.

**Offline vs. failure** — a non-live channel raises `yt_dlp.utils.UserNotLive`, keyed on
the exception class rather than message text, so an extractor breakage or network error
surfaces as `None` (check failed) instead of being misreported as offline.

**Cost** — `extract_info` is slow (1.7–3.0 s live, 0.7–0.8 s offline). A 20 s
single-flight cache keyed by handle means a status check followed immediately by a
stream-url fetch pays the cost once.

**The DVR window is the most important relay consequence** — YouTube's media playlist
lists roughly **2880 segments at 5 s each: a 4-hour window**, where Twitch and Kick
publish 10–15. See live-edge anchoring below.

## The relay (`hls_relay.py`)

ffmpeg is pointed at `http://127.0.0.1:<port>/…` and never at a CDN. The relay:

1. **Prefetches segments in parallel.** ffmpeg's HLS demuxer fetches strictly serially; if
   a segment download exceeds the segment duration, the demuxer falls behind and segments
   expire from the live window — the source of 1–2 s jumps. The relay parses each media
   playlist, knows the upcoming URLs before ffmpeg asks, and fetches them across 64 shared
   workers into an in-memory cache. Workers are shared by *all* streams: at N concurrent
   recordings the pool must sustain ~N/2 downloads per second.
2. **Pins the highest variant** within the quality cap on the master playlist, so quality
   cannot silently change mid-recording.
3. **Rewrites every URI** — segments, `EXT-X-MAP`, `EXT-X-MEDIA` — back through itself.
4. **Counts every upstream byte** for the bandwidth meter.
5. **Detects expired segments** (present in a previous refresh, gone before being fetched)
   and reports them as gaps.

### Live-edge anchoring

Naively prefetching every segment in a playlist works fine at 10–15 segments and is a
disaster at 2880: the recording would download four hours of backlog before reaching live.

`_track_media_playlist` only ever considers the part of the playlist at or after where it
left off:

- **First refresh** — keep only the newest 4 segments; anything older is logged and
  skipped.
- **Later refreshes** — resume immediately after the last segment seen (segment URLs are
  stable across refreshes — measured 2878/2880 identical over an 8 s gap — so this is an
  exact resume, not an approximation).
- **Fallback** — if the last-seen segment has scrolled out of the window entirely (a long
  stall), re-anchor to the live edge rather than downloading everything in between. This
  can lose a few seconds; it never corrupts a file.

### Ad breaks on Kick/YouTube

All three platforms emit `#EXT-X-DISCONTINUITY`/`#EXT-X-DATERANGE` (and, on YouTube,
`#EXT-X-CUEPOINT`) around ad breaks. On Kick and YouTube these markers are purely
informational and nothing is dropped — the gap detector counts only segments that
vanished *without being fetched*, so a discontinuity never registers as a dropped segment.
Twitch is the exception (see Stitched ads above).

## Output

| Platform | Segments | Container | ffmpeg flags |
|---|---|---|---|
| Twitch | fMP4 or TS (varies) | `.mp4` | `-c copy -movflags +faststart+frag_keyframe` |
| Kick | MPEG-TS | `.ts` | `-c copy` |
| YouTube | MPEG-TS | `.ts` | `-c copy` |

Filenames: `<TAG>_<streamer>_<YYYY-MM-DD_HH-MM-SS>[_partN].<ext>`, tags `TW` / `KK` / `YT`.

**File splitting** starts a new part at the configured size limit. `.ts` splits trivially;
`.mp4` must split on a fragment boundary — `+frag_keyframe` is what makes that possible.

## Troubleshooting

See [Troubleshooting & FAQ](Troubleshooting-and-FAQ) for the full symptom → cause table.
