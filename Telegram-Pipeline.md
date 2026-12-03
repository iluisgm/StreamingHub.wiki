# Telegram Pipeline

An optional background stage that picks up finished recordings, converts/splits them, and
uploads them to a Telegram chat or forum topic via TDLib. It runs independently of
recording itself — you can leave it off and just keep local files, or turn it on later.

## What it does

1. **Watches** your recordings output folder for finished files (`.ts` from Kick/YouTube,
   `.mp4` from Twitch).
2. **Converts/splits** them with ffmpeg into `.mp4` files under your configured "Max File
   Size", capped at Telegram's hard per-file upload limit (**3.8 GB**).
3. **Uploads** each resulting file to a Telegram chat, optionally into a specific forum
   topic, using [TDLib](https://core.telegram.org/tdlib) via the `tdjson` bindings.

The two stages (Convert / Upload) can be toggled independently — from the app or via
[`POST /pipeline/stage`](Local-Control-API#post-pipelinestage) — so you can, for example,
convert everything locally without uploading anywhere.

## Setup

### 1. Get Telegram API credentials

Telegram requires an **api_id** and **api_hash** for any client, including TDLib-based
ones. Get a free pair at [my.telegram.org](https://my.telegram.org) under *API
development tools* — this is a one-time step tied to your Telegram account, not to
StreamingHub.

### 2. Find your target chat and topic

- **Chat ID** — the numeric id of the group/channel you want recordings uploaded to.
- **Topic ID** — if the chat has forum topics enabled and you want uploads routed to a
  specific one; otherwise leave it at the default.

### 3. Configure StreamingHub

Fill in the Telegram fields in Settings, or edit
`Pipeline/pipeline_settings.json` directly (an example is at
[`Pipeline/pipeline_settings.example.json`](https://github.com/iluisgm/StreamingHub/blob/main/Pipeline/pipeline_settings.example.json)):

```json
{
  "pipeline_enabled": false,
  "pipeline_converted_dir": "C:\\Users\\you\\Downloads\\VIDS",
  "telegram_api_id": "YOUR_API_ID_HERE",
  "telegram_api_hash": "YOUR_API_HASH_HERE",
  "telegram_group_id": "YOUR_GROUP_ID_HERE",
  "telegram_topic_id": "1",
  "telegram_session_dir": "C:\\Users\\you\\Downloads\\VIDS\\.tdlib"
}
```

This file is **not** committed to the repository (`Pipeline/pipeline_settings.json` is
git-ignored) — treat your `api_hash` like a password.

### 4. First login

The first time the pipeline connects, TDLib needs to authenticate the Telegram account
that will do the uploading: StreamingHub prompts for the phone number (international
format, e.g. `+1555…`) and then the login code sent to that account. The resulting session
is cached under `telegram_session_dir` (as `clientN/` subfolders), so this is normally a
one-time step per machine.

## Toggling it

- From the app's Pipeline panel.
- Via the API: `POST /pipeline {"enabled": true}` to start/stop the worker, and
  `POST /pipeline/stage {"convert": true, "upload": true}` to toggle stages independently
  — see [Local Control API](Local-Control-API).

## See also

- [Local Control API](Local-Control-API) — the `/pipeline` and `/pipeline/stage`
  endpoints.
- [Installation](Installation) — where pipeline config and logs live on disk.
