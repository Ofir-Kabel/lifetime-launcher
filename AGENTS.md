# AGENTS.md

Lifetime Launcher: a minimalist Android launcher that blocks distractions by default and makes tasks, schedule and message replies fast, with Claude. Current stage: design only (no app code yet).

## Layout

- `design/`: Claude Design canvas. One `*.dc.html` file per artboard plus `canvas.json`. `Main.dc.html` is the swipe prototype that imports `Productivity`, `Home`, `Apps` and `Shade` with `<dc-import>`.
- `docs/design-notes.md`: screens, gestures, decisions. `docs/images/`: README images.
- `android/`: reserved for the Android app (Kotlin + Jetpack Compose planned).

## Commands

None yet. The design files have no build or test step and render only inside Claude Design (they need its `support.js` runtime). Add the real setup, run, test and lint commands here when the Android project is created.

## Rules

- Read the relevant files first and follow the existing patterns: dark theme (`#000` ground, `#E8E8E8` text, accent `#C9A24D`), Inter and Space Grotesk, English UI, no scrollbars, touch targets of at least 44 px.
- In `.dc.html` files: `{{hole}}` is a dotted lookup only; compute values in `renderVals()`. Imported artboards keep their `<helmet>` to the font link and `body{margin:0}`.
- Keep `docs/design-notes.md` in sync when a screen or gesture changes, and add a dated line under Decisions.

## Forbidden

- Committing or pushing without the owner's approval.
- Generated files, build output, keystores, `local.properties`, API keys.
- New dependencies without a reason.

## Common agent mistakes

- Treating `.dc.html` files as standalone HTML pages. They are not.
- Editing a stale local copy of an artboard: the canvas is also edited from its own page, so re-read the latest version before changing it.

## Definition of done

The change is in the design (or app), `docs/design-notes.md` matches it, and nothing in the README is out of date.
