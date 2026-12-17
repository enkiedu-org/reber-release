<img src="icon.png" width="96" height="96" alt="Reber icon">

# Reber

**Reber – Your Privacy First, Full Customizable and Lean Dashboard.** A Firefox new-tab page with clock, search,
weather, Markdown notes, shortcuts, Super Productivity tasks and a Pomodoro timer. It costs no
more resources than a static HTML page: no UI framework, no background work while the tab is
hidden, no telemetry. Developed by Enkiedu Development (Mesut Dalin), MIT licence.

This repository holds only the signed releases. Deutsch: [README.de.md](README.de.md)

## What you get

*Privacy first. Lean. Fully customisable. Make it yours.*

- Clock with the date in your language's format (long, short or numeric) and a greeting for
  the time of day: friendly, nerdy, funny or motivating phrases, with your name if you like.
- Search with the engines installed in your Firefox; weather from Open-Meteo, compact with three
  days in a narrow sidebar.
- Markdown notes with a trash that keeps deleted notes for 30 days.
- Shortcuts with the site's name and icon: round or rounded square, names always or on hover,
  centred or aligned left or right.
- Super Productivity tasks and a Pomodoro timer; wallpapers from Wallhaven or your own images.
- Layout: sidebars locked to the same width keep the centre centred, the gap is adjustable and
  the page never scrolls. Light and dark theme, German and English, Firefox Sync.

## Install

Reber needs Firefox 140 (ESR) or newer on Linux, Windows or macOS.

1. Open [Reber on addons.mozilla.org](https://addons.mozilla.org/firefox/addon/reber_dashboard/)
   and click **Add to Firefox**.
2. Confirm with **Add**. Open a new tab. If Firefox asks whether to keep the changed new-tab
   page, choose **Keep changes**.

Updates install themselves from addons.mozilla.org. To check right away, open `about:addons`,
click the gear icon and choose **Check for Updates**.

Alternatively, every version is also available as signed file `reber-X.Y.Z.xpi` on the
[download page](https://github.com/enkiedu-org/reber-release/releases/latest): drag it into a
Firefox window. Copies installed this way before version 1.4.0 move to addons.mozilla.org with
their next update by themselves.

## Connect Super Productivity

The task widget talks to the local REST API of the
[Super Productivity](https://super-productivity.com/) desktop app (SP), which must be running.
Nothing leaves your computer: Reber only contacts `http://127.0.0.1:3876`.

Every SP release with the local REST API works. SP refuses requests that carry a web page's
origin; Reber removes the origin from its own requests to `127.0.0.1` and `localhost` only, so
web pages stay refused. This is why Firefox asks for access to these two hosts; after an update from an older version
Reber shows **Allow access** once in the task tile.

To connect:

1. In SP open **Settings → Misc**, switch on **Enable local REST API** and copy the
   **Access Token** shown there.
2. In Reber click the gear icon (**Open settings**) → **Super Productivity**. Keep the address
   `http://127.0.0.1:3876`, paste the token into **Access token** and click
   **Test connection**. Reber answers "Connected to Super Productivity."
3. Click **Edit mode**, then the dashed **+** box where the widget should go → **Tasks**.

## Permissions

| Permission | Why |
|------------|-----|
| `storage`, `unlimitedStorage` | settings, notes, wallpapers and caches in your Firefox profile |
| `search` | lists your installed search engines and runs a search with the one you pick |
| `alarms` | weekly wallpaper refresh and the Pomodoro phase end without a background timer |
| host permissions (below) | download wallpapers and their pool from Wallhaven; reach Super Productivity on your computer |
| `declarativeNetRequestWithHostAccess` | removes the origin from Reber's own requests to Super Productivity, nothing else |
| `notifications` (optional) | asked when you switch on Pomodoro notifications |
| site access `<all_urls>` (optional) | asked when you add a shortcut, to read that site's name and icon once |

Host permissions in the manifest:

- `https://wallhaven.cc/*`
- `https://w.wallhaven.cc/*`
- `https://icons.duckduckgo.com/*` (the icon fallback sends no CORS headers)
- `http://127.0.0.1/*`, `http://localhost/*` (Super Productivity on your computer)
- `<all_urls>` (optional, see above)

## Privacy: which hosts Reber contacts and when

Reber sends no telemetry and has no server of its own. Opening a tab causes no network request
while the caches are fresh.

| Host | Purpose | When |
|------|---------|------|
| `127.0.0.1:3876` (Super Productivity on your computer) | read, add and complete tasks, time tracking | when a tab opens or becomes visible and the task list is stale, on refresh, on your actions |
| `wallhaven.cc`, `w.wallhaven.cc` | wallpaper search and images | weekly pool refresh, and "Change wallpaper now" when the pool is used up |
| `api.open-meteo.com`, `geocoding-api.open-meteo.com` | weather and place search | at most once per hour while a tab is open; place search in the settings |
| the site of a shortcut | its name and icon | once, when you add a shortcut or change its address, and only with site access |
| `cdn.jsdelivr.net` (dashboard-icons) | coloured logo if the site has no large icon | once, as above |
| `icons.duckduckgo.com` | small icon as the last fallback | once, as above |

Search engines are contacted only when you submit a search, as in Firefox itself.

**Data at rest.** Settings, notes, task cache and wallpapers are stored unencrypted in your
Firefox profile, like the rest of your browser data. Full-disk encryption of your computer is
recommended. Firefox Sync, if you use it, encrypts end to end. The SP token is never
synced and never part of an export.
