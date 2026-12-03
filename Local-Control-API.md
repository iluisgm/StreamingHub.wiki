# Local Control API (port 5300)

StreamingHub runs an HTTP control server on `127.0.0.1:5300`, loopback-only, used by the
[browser extension](Browser-Extension) and by `src/shub_ctl.py` for chat-bot control. It's
open by default; set an API token in Settings to require it on every request.

**Authentication:** when a token is set, send it as header `X-Api-Token: <token>` on POST
requests, or as `?token=<token>` on GET requests. An unauthenticated request gets
`401 {"ok": false, "error": "unauthorized — set the API token from StreamingHub Settings in this client"}`.

Every response is JSON. Mutating endpoints generally return quickly with `{"ok": true}`
and perform the actual work asynchronously on the app's main thread — the response
confirms the request was accepted and validated, not that (e.g.) a recording has already
started.

## GET endpoints

### `GET /status?name=&site=`

One streamer's live state.

```json
{
  "in_recorder": true,
  "in_saved": false,
  "status": "recording",
  "auto": true,
  "rank": 4,
  "aka": [{"name": "other_handle", "site": "kick", "status": "offline",
           "in_recorder": false, "in_saved": true, "rank": 4}],
  "linked_recording": null
}
```

`status` is one of the values below. `aka` lists every linked identity (see
[Usage Guide § Linked identities](Usage-Guide)); `linked_recording` is set if a linked
alias is currently recording.

### `GET /streamers`

Bulk snapshot of every tracked streamer (Recorder + Watchlist), same per-entry shape as
`/status`, in one call — used by the extension for toolbar badges instead of polling
`/status` per channel.

```json
{"ok": true, "recording": 2, "streamers": [ {"name": "...", "site": "...", "status": "...", ...} ]}
```

### `GET /dashboard`

Per-platform totals (`TW` / `KK` / `YT`) plus overall counts.

### `GET /links`

Identity groups (which streamers are linked together) and same-name suggestions across
platforms.

## POST endpoints

All POST bodies are JSON.

### `POST /add`

```json
{"name": "someone", "site": "twitch", "target": "recorder"}
```

`target` is `"recorder"` (default) or `"saved"` (Watchlist). Fails with a clear error if
already present on that list.

### `POST /record`

```json
{"name": "someone", "site": "twitch", "action": "start"}
```

`action` is `"start"` or `"stop"`. The streamer must already be in the Recorder list.

### `POST /auto`

```json
{"name": "someone", "site": "twitch", "enabled": true}
```

Toggles AUTO for a streamer already in the Recorder list.

### `POST /rank`

```json
{"name": "someone", "site": "twitch", "rank": 4}
```

`rank` is an integer 0–5. Rank 0 always clears; setting a rank above 0 requires the
streamer to already be on the Recorder or Watchlist.

### `POST /remove`

```json
{"name": "someone", "site": "twitch", "target": "recorder"}
```

`target` is `"recorder"` or `"saved"`. Removing an actively recording streamer is refused
— stop the recording first.

### `POST /link` / `POST /unlink`

```json
// link
{"a": {"name": "someone", "site": "twitch"}, "b": {"name": "someone_kick", "site": "kick"}}
// unlink
{"name": "someone", "site": "twitch"}
```

Both sides of a `/link` must already be tracked (Recorder or Watchlist) — a link is
metadata about streamers you keep, not a free-floating note.

### `POST /stop_all`

No body. Force-stops every active recording and clears AUTO everywhere. No confirmation
dialog — this is the API path, which must never block on a modal.

### `POST /clear`

No body. Clean-slates the Recorder: stops the monitor, stops every recording, clears AUTO,
removes every streamer. The Watchlist is untouched.

### `POST /monitor`

```json
{"target": "recorder", "enabled": true}
```

`target` is `"recorder"` or `"saved"`.

### `POST /pipeline`

```json
{"enabled": true}
```

Starts or stops the [Telegram pipeline](Telegram-Pipeline) worker.

### `POST /pipeline/stage`

```json
{"convert": true, "upload": false}
```

Toggles the Convert/Upload stages independently — either key may be omitted. Works whether
the pipeline is running or stopped.

### `POST /quit`

No body. Replies `{"ok": true}` first, then shuts the app down gracefully (the response is
sent before the server that's serving it stops).

## Status values

| Value | Meaning |
|---|---|
| `offline` | not live |
| `online` | live, but not currently being recorded |
| `recording` | actively recording |
| `checking` | a liveness check is in flight |
| `error` | the last recording attempt failed |

## The CLI wrapper

`src/shub_ctl.py` wraps the whole API for scripting or bot control:

```bash
python src/shub_ctl.py --help
```

## See also

- [Browser Extension](Browser-Extension) — the primary consumer of this API.
- [Recording Internals](Recording-Internals) — what `is_live` tri-state means for status
  reporting.
