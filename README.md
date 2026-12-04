# Lifetime Launcher

A minimalist Android launcher that keeps distractions out of the way and lets you handle tasks, your calendar and messages quickly, with Claude.

**Status:** design stage, v0.1.0 (work in progress). The screens and interactions are designed as a clickable prototype. There is no Android code yet.

![Three screens of the Lifetime Launcher prototype: Today (to-do, Claude schedule widget, day schedule, Pomodoro), Home (clock, date, weather, notification count, phone and camera), and Apps (folders and app list)](docs/images/screens.png)

## Why

Phones are built to pull you in: one YouTube or Instagram open becomes an hour. Lifetime Launcher turns that around. The home screen shows what matters today, distracting apps open only after a short pause, and everything you do need (to-do, schedule, focus timer, replies to messages) is one swipe away.

Productivity launchers with similar ideas exist, but the useful parts are usually behind a subscription. This one is meant to stay free and focused on one person's daily use.

## What it looks like

| Screen | What it does |
|---|---|
| **Home** (center) | Large clock, date, weather, today's one goal, a quiet notification count. Phone bottom-left, camera bottom-right: drag either icon to open it. |
| **Today** (swipe right) | To-do list with a **+** sheet, a Claude schedule widget for voice edits to Google Calendar, today's schedule with a full-screen week view, Pomodoro with adjustable sessions. |
| **Apps** (swipe left) | Folders (Communication, Work & Study, Tools, Distractions), search, edit mode to move apps between folders, reorder, rename, add and delete folders. Settings gear bottom-right. |
| **Pull-down shade** | Top-left: notifications. Reply by voice, by keyboard or with a call without opening the app, swipe to dismiss, load earlier ones on demand. Top-right: Android-style controls in round tiles, editable. |
| **Friction** | Opening YouTube, Instagram or Facebook shows a countdown, asks why, and shows the daily budget. |
| **Focus** | Pomodoro session with a progress ring. Apps stay locked until it ends. |

More detail, including the gestures and the decisions behind them, is in [docs/design-notes.md](docs/design-notes.md).

## How to view the design

The prototype is built in Claude's Design canvas. Each file in `design/` is one artboard (`*.dc.html`), and `design/canvas.json` places them on the canvas.

- **Owner:** open the live canvas in Claude and press Play on "▶ Swipe prototype". That artboard (`Main.dc.html`) combines Today, Home, Apps and the pull-down shade with real swipe gestures.
- **From this repo:** the `.dc.html` files are not standalone web pages. They need the Claude Design runtime (`support.js`), so opening them directly in a browser shows template text, not the design. To view them, add the files to a new Claude Design canvas under `project/`.

## Repository layout

```
design/            Claude Design canvas: one .dc.html file per artboard + canvas.json
  Main.dc.html       swipe prototype that combines the three pages and the shade
  Home.dc.html       home screen
  Productivity.dc.html  Today page
  Week.dc.html       full-screen week calendar
  Apps.dc.html       app folders and edit mode
  Shade.dc.html      pull-down notifications, controls and settings
  Friction.dc.html   pause before a distracting app
  Focus.dc.html      Pomodoro focus session
docs/
  design-notes.md    screens, gestures, decisions, market research summary
  images/            README images
android/           reserved for the Android app (empty for now)
```

## Planned next steps

- Pick the stack (Kotlin + Jetpack Compose is the current plan) and start the launcher in `android/`.
- Home and swipe navigation first, then the notification shade (Notification access with direct reply), then friction (UsageStats; AccessibilityService for opens outside the launcher).
- Claude integration for voice replies and schedule edits, with Google Calendar.

## Limitations

- Design only: every interaction is simulated. Notifications, recordings, Claude drafts, calendar data and weather are sample data.
- The design files only render inside Claude Design (see above).
- The screenshot above was rendered without the Inter and Space Grotesk web fonts, so the type differs slightly from the live canvas.

## Background

A personal project by Ofir Kabel, started December 2026: a launcher to stop drifting into YouTube and endless scrolling, and to put time into goals instead.

Released under the [MIT License](LICENSE).
