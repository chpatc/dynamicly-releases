# Notchglow

A Dynamic Island for your MacBook's notch. The black area around the camera comes alive: it shows what's playing,
what Claude Code is doing, timers, messages and short system notices – and opens into a small panel when you hover
over it.

<p align="center"><img src="images/expanded-music.png" width="340" alt="Expanded island with music controls"></p>

**[⬇ Download the latest version](https://github.com/chpatc/notchglow-releases/releases/latest)** · macOS 14 or later ·
English and German

## Install

1. Download `Notchglow-x.y.z.dmg` from the [latest release](https://github.com/chpatc/notchglow-releases/releases/latest).
2. Open it and drag **Notchglow** into **Applications**.
3. Start Notchglow. It lives in the notch and in the menu bar (no Dock icon).

The app is signed and notarized by Apple, so it opens without security warnings.

On first launch the **Settings** window opens. It lists every permission Notchglow can use, shows which ones are
missing and has a button to grant each. You can open it again any time via the menu bar icon → **Settings …** (⌘,).

## What it shows

### In the notch (collapsed)

<p align="center">
  <img src="images/collapsed-music.png" width="280" alt="Music playing while Claude Code works">
  &nbsp;
  <img src="images/collapsed-timer.png" width="338" alt="Timer running">
</p>
<p align="center"><img src="images/claude-done.png" width="410" alt="Banner when Claude Code is done"></p>

| When | Left of the camera | Right of the camera |
|---|---|---|
| Music is playing | Album cover | Equalizer |
| Claude Code is working | ✦ spinning | Elapsed time |
| Claude needs you | ✦ pulsing | "Allow?" / "Waiting" |
| Claude is done | Banner with the project and the first line of Claude's reply | |
| Timer running | Progress ring | Remaining time |
| Volume / brightness changed | Icon filling with the level | Level bar |
| Charger, low battery, headphones, focus | Icon | Status |
| New Discord / WhatsApp / Threema message | Banner with sender and message – click to open the app | |

### Expanded (hover over the notch)

One page per area – swipe with two fingers or click the dots:

- **Music** (Apple Music and Spotify): cover, progress (click to seek), play/pause, next/previous.
- **Claude Code**: your 5-hour and weekly usage limits, all running sessions with their recent steps, and
  permission requests you can **Allow** or **Deny** right in the notch.
- **Calendar**: the next 7 days; click a day for its events.
- **Timer & alarm**: timers from 1 minute to 1 hour (+1 min, pause, cancel) and a one-time alarm. Both ring until
  you stop or snooze them.
- **Shelf**: drag files onto the notch to park them there, drag them out again later.

<p align="center">
  <img src="images/expanded-calendar.png" width="320" alt="Calendar page">
  &nbsp;
  <img src="images/expanded-timer.png" width="330" alt="Timer page">
</p>

### Lock screen

Glass cards below the clock, each only when relevant: music with controls, Claude status, your next event and
the charging level.

Everything can be switched on and off individually in Settings.

## Permissions

All optional – Notchglow works without them, the related feature is simply missing.

| Permission | Used for |
|---|---|
| **Accessibility** | Showing volume/brightness in the notch instead of the macOS overlay; reading message banners instantly |
| **Full Disk Access** | Messages from Discord, WhatsApp and Threema; the name of the active focus mode |
| **Calendar** | Calendar page and next event |
| **Automation: Music / Spotify** | Showing and controlling what's playing |

## Claude Code

If [Claude Code](https://claude.com/claude-code) is installed, Notchglow offers once to connect to it. It then adds
a few hooks and a status line to `~/.claude/settings.json` – after making a backup and without touching your own
hooks. Connect or disconnect any time via the menu bar icon → **Connect to Claude Code**.

Supported is Claude Code in the terminal and in IDEs, not the Claude desktop app or claude.ai.

## Updates

Notchglow checks for new versions once a day and offers to install them with one click. **Check for Updates …** in
the menu checks right away; Settings → Updates has the options. Your permissions stay granted across updates.

## Privacy

Everything stays on your Mac. Notchglow has no account, no analytics and sends no data anywhere. The only network
requests are the daily update check against this repository and loading Spotify cover images.

## Uninstall

Quit Notchglow from the menu bar, then move it from Applications to the Trash. If you connected Claude Code,
disconnect it first via the menu so the hooks are removed from `~/.claude/settings.json`.
