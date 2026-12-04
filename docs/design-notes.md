# Design notes

Snapshot of the design as of 2026-12-04. Everything below describes the prototype in `design/`. Data shown in the screens is sample data.

## Principles

- **Turn away from what distracts, toward what matters.** The home screen shows the day's goal, not apps.
- **Calm by default.** Dark (near-black) theme, one muted amber accent, text instead of colorful icons, no scrollbars.
- **Friction for distractions, speed for everything else.** Distracting apps pause before opening. Replies, tasks and schedule changes take one or two gestures.

## Navigation

| Gesture | Result |
|---|---|
| Swipe right from Home | Today page |
| Swipe left from Home | Apps page |
| Pull down from the top-left | Notifications shade |
| Pull down from the top-right | Controls shade |
| Swipe up inside the shade | Closes it if the content fits on screen; scrolls it if the content is longer. A long list closes only from the bottom edge. |
| Drag the phone or camera icon on Home | Opens Phone or Camera (a tap only shows a hint) |
| Swipe up from the handle at the bottom of Home | Quick actions sheet |
| Swipe a pop-up sideways | Dismisses it |
| Tap a pop-up | Expands it in place with Call, Record and Type |

## Screens

**Home** (`Home.dc.html`): clock, date and weather; today's one goal; a one-line notification count with sender initials (read-only, no list); phone bottom-left, camera bottom-right, and a swipe-up handle between them for the quick actions sheet. Pop-ups for new notifications appear under the notifications line, only on Home, and expand in place for a reply.

**Quick actions sheet** (inside `Home.dc.html`): half-height sheet with shortcuts (for example a Spotify playlist, a focus timer, call a contact, navigation, and Add shortcut) and a voice capture that saves an idea to Notion (mock; no real connection).

**Phone** (inside `Home.dc.html`): bottom bar with Calls (recents, with a keypad button that opens the dial pad at the bottom), Contacts and Messages.

**Today** (`Productivity.dc.html`): to-do with a **+** button that opens an add sheet (Today / Tomorrow / Someday); a Claude widget for a schedule session (voice in, proposed calendar changes out, Apply or Undo); today's schedule with **Week ›** opening a full-screen week view (`Week.dc.html`) where you add events and, in Edit mode, drag to move between hours and days or stretch them; Pomodoro at the bottom with settings for focus length, breaks and sessions.

**Apps** (`Apps.dc.html`): four folders, search, and Edit mode to reorder apps by drag, move an app to another folder (tap the app, then the folder), rename, add and delete folders. The Distractions folder cannot be deleted. The settings gear sits bottom-right.

**Shade** (`Shade.dc.html`):
- Notifications: the three newest, then "Earlier notifications" to load more. Swipe a card sideways to dismiss. WhatsApp: call, record or type a reply. Email: record or type. Typing opens the regular keyboard inline. Replies are sent without opening the app.
- Controls: battery and edit / settings / power on top, brightness, round tiles four per row (Internet and Bluetooth open detail lists), Lifetime status (distractions blocked, time spent today). Edit mode: drag to reorder, remove, add from Available.
- Settings: launcher settings with Notifications & pop-ups (master switch, per-app pop-ups, preview, duration 3/5/10 seconds, pause in Focus, quiet hours, test pop-up) and Distractions (countdown hurdle).

**Friction** (`Friction.dc.html`): countdown that grows with each open, "Why are you opening YouTube?", daily budget, and a primary button back to the current task.

**Countdown hurdle** (`Hurdle.dc.html`): a countdown before a distracting app opens. **Leave** is always available; **Continue** unlocks when the count ends. Configured in Settings > Distractions (on or off, 5/10/15/30 seconds, per app). It is a mental hurdle, not a lock.

**Focus** (`Focus.dc.html`): Pomodoro ring; apps locked except Phone and Messages; ending early needs a 10-second wait.

## Decisions

- 2026-12-03: Goal widened from blocking YouTube to a productivity launcher with friction for distractions.
- 2026-12-03: English UI, dark theme, Today ← Home → Apps.
- 2026-12-03: No Claude suggestions on notifications; the user replies by voice, keyboard or call.
- 2026-12-03: Home stays clean; notifications live only in the pull-down shade.
- 2026-12-04: Pop-ups stay about 10 seconds by default, show only on Home, and fade out slowly.
- 2026-12-04: Distraction countdown is a hurdle (Leave or Continue), not a forced wait.
- 2026-12-03: Disabling friction should require a wait (for example 24 hours), so it is not easy to bypass.

## Market research (summary)

Closest existing apps are paid or freemium: Flow Launcher (Pomodoro, agenda and tasks panel) and MonoPhone (day planner, focus timer, app blocker). Free and open-source parts exist separately: Olauncher (GPLv3), Escape Launcher (MIT, countdown and screen time) and ScreenZen (free friction, not a launcher). No single free launcher combines a productivity panel with friction for distracting apps, which is the gap this project targets. The full research is in a private Claude doc owned by the author.

## Implementation notes for the Android app

- Launcher: an Activity with the HOME category.
- Screen time: `UsageStatsManager` (usage access, granted by the user).
- Notification replies: `NotificationListenerService` plus the notification's direct-reply action (`RemoteInput`).
- Friction for opens outside the launcher (links, notifications, recents) needs an `AccessibilityService`, which Google Play restricts. Sideloaded builds are not affected.
