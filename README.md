# Meeting Room Dashboard

A single-file web app for managing a pool of Google Meet rooms: see every room's status at a glance, get alerted when a scheduled room has not been opened, and join or copy a room link in one click.

## Features

- Room board grouped by category (admin, English, Korean, interview, recording, reserved, spare) with add, edit, delete and status toggle.
- Alarm: during a room's working hours, an unopened room triggers a repeating beep until acknowledged.
- Auto-join per room: opens the room at its start time, with a reminder 5 minutes before.
- Accounts with two roles (admin, manager) and an optional Google sign-in button.
- External links list (admin only), audit log, notification sounds, brand name and logo, font and theme (light, dark, system).
- Languages: English, Korean, Vietnamese; time zone setting.

## Stack

Plain HTML, CSS and JavaScript in one file (`index.html`), i18next (vendored in `assets/vendor/`), Web Audio API for alarms. No build step, no backend: data is kept in the browser's `localStorage`.

## Run

Open `index.html` in a browser, or serve the folder with any static host:

```bash
python -m http.server 8080
```

It starts with 12 sample rooms (placeholder Meet links). Sign in with `admin` / `1234`, then replace the sample rooms with your own.

## Data

Keys in `localStorage`: `gmeet_rooms`, `gmeet_auth`, `gmeet_accounts`, `gmeet_extlinks`, `gmeet_alarm_ack`, `gmeet_autojoin`, plus settings keys (`gmeet_lang`, `gmeet_brand`, `gmeet_tz`, ...).

```js
// room
{ id: Number, cat: String, name: String, time: String, url: String, status: String }
// cat: admin | english | korean | interview | recording | reserved | spare
// status: active | reserved | spare | away | recording
```
