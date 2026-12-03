# Browser Extension

A Chromium (Manifest V3) and Firefox extension for adding streamers to StreamingHub
straight from their channel page, without switching to the desktop app.

## What it does

- **One-click add** from any Twitch, Kick or YouTube channel page — the popup detects the
  streamer from the current tab.
- **Star rating** directly from the popup, kept in sync with the app.
- **Live toolbar badges** showing recording state, polled from the app every 1.2 s while
  the popup is open.
- **Optional API token** — if you've set one in StreamingHub Settings → Local API, the
  popup prompts for it on first use (a 401 response triggers the token form) and stores it
  in extension storage, sending it as `X-Api-Token` on every call thereafter.

The extension talks exclusively to the [Local Control API](Local-Control-API) at
`http://localhost:5300` — it has no other backend and does nothing without StreamingHub
running locally.

## Installing

**Chrome / Edge / other Chromium browsers:**

1. Go to `chrome://extensions` (or `edge://extensions`).
2. Enable **Developer mode** (top right).
3. Click **Load unpacked**.
4. Select the `extension/Chromium` folder from your clone of the repo.

**Firefox:**

1. Go to `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select `extension/Firefox/manifest.json`.

Firefox temporary add-ons unload when the browser restarts, so you'll need to reload it
each session unless you package it as a permanent (signed or self-distributed) add-on.

## Permissions

The extension requests `activeTab`, `scripting`, `storage`, `tabs`, `alarms` and
`contextMenus`, plus host permissions for `localhost:5300` and the three streaming
platforms' domains. It needs the platform domains to detect which streamer is on the
current tab, and `localhost:5300` to talk to StreamingHub.

## Keeping both builds in sync

`extension/Chromium/*.js` and `extension/Firefox/*.js` are kept identical except for
`chrome.` vs `browser.` API calls — the one deliberate exception is
`contextMenus.removeAll`, which is promise-based on Firefox and callback-based on
Chromium. If you're modifying the extension, mirror every change into both folders.

## See also

- [Local Control API](Local-Control-API) — every endpoint the popup calls.
- [Usage Guide](Usage-Guide) — accepted link formats per platform, which the extension
  relies on for detection.
