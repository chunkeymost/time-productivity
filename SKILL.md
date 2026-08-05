---
name: activity-tracker-widget
description: Build single-page action/state tracking widgets with mutually-exclusive control buttons (e.g. START/PAUSE/STOP/BREAK/OVER) and a running activity log with open/closed rows. Use this whenever the user asks for a time tracker, activity tracker, session tracker, work-log timer, stopwatch with states, or any dashboard where clicking one action button should disable/enable others and log a timestamped entry — even if they don't use the word "skill" or name these exact buttons. Also use when asked to add a new action/state to an existing tracker of this kind, or to restyle one. Read BASE_STYLE.md for the visual design system before writing any HTML/CSS.
---

# Activity Tracker Widget

A pattern for building single-page HTML/JS "control panel" widgets that track a user's activity through a small set of mutually-exclusive action buttons, with a live timer readout and a timestamped log table.

Always build this as a single self-contained HTML file (inline `<style>` + `<script>`, no build step, no localStorage — use in-memory JS state). Read `BASE_STYLE.md` in this same folder before writing markup or CSS so new widgets stay visually consistent with previously built ones.

## Core concepts

### 1. State machine, not independent toggles

Model the whole widget as one state variable (e.g. `IDLE`, `RUNNING`, `PAUSED`, `BREAK`, `OVER`, `STOPPED`), never as independently-toggleable buttons. Every button click is an action that:
1. Closes whatever log entry is currently open (see §2)
2. Opens a new log entry for the new action
3. Transitions `state` to a new value
4. Re-renders: buttons, status indicator, timer readout, log table

Derive every button's `disabled` attribute from `state` in one place (an `updateButtons()` function), never by hand-toggling buttons inside individual click handlers. This is what guarantees "only one action runs at a time."

Default rule set to start from (adjust per the user's spec):
- A "primary start" action is enabled only when nothing is running (`IDLE`/`STOPPED`).
- While `RUNNING`, the primary action is disabled and all secondary/pausing actions (`PAUSE`, `BREAK`, `OVER`, ...) plus the terminal action (`STOP`) become enabled.
- Clicking any one secondary/pausing action disables **all** secondary/pausing actions (they're mutually exclusive with each other) but leaves `STOP` enabled and re-enables the primary action.
- The terminal action (`STOP`) is disabled whenever there's nothing to stop (`IDLE`/`STOPPED`).

### 2. Resumable label swap

When the primary action button doubles as "resume," swap its **text label only** (e.g. `START` → `RESUME`) based on state — never its handler or id. Compute the label in the same `updateButtons()` pass:
```js
const isResumable = ['PAUSED', 'BREAK', 'OVER'].includes(state);
btnStartLabel.textContent = isResumable ? 'RESUME' : 'START';
```
The click handler still fires the same underlying action (e.g. `'START'`); branch inside the action handler to decide what the *log* should call it (see §3), not what the button does.

### 3. Log table with open/closed rows

Keep a `log` array of entries:
```js
{ action, message, startTs, startDisp, endTs, endDisp, duration, open }
```
On every action:
1. If the last entry is still `open`, close it: set `endTs`/`endDisp` to now and compute `duration` from `endTs - startTs`.
2. Push a new entry with `open: true`, `endDisp` set to a placeholder like `` `On ${action.toLowerCase()}.` ``, and `duration: 'Calculating....'`.

If an action is really a "resume" (see §2), log it under its own display name (e.g. `RESUME`) rather than reusing the primary action's name — this keeps the log human-readable ("Kamu melakukan aksi RESUME" vs repeating "START").

Render newest entries appended at the bottom (chronological order), auto-scrolling the table container to the bottom after each render.

### 4. Live readout vs. frozen readout

Most secondary states (e.g. `PAUSE`, `BREAK`) should let the readout keep ticking — it's just counting a different segment. But a "hard stop the clock" action (e.g. `OVER`) should **freeze** the readout: capture the elapsed time of the segment that just closed into a module-level variable (`overFrozenMs`), and while `state` equals that frozen state, always render that fixed value instead of `Date.now() - startTs`. Don't special-case this in the shared 1-second `tick()` — branch inside `updateReadout()` so every render path (tick, click, initial load) stays consistent.

### 5. Duration formatting

Format durations in the user's language/units, e.g. Indonesian "X Jam Y Menit" / "Y Menit Z Detik" / "Z Detik" depending on magnitude — don't always show all three units. Keep a separate `formatHMS()` for the live `HH:MM:SS` readout digits, since the log table and the big readout serve different reading needs (log = human summary, readout = precise running clock).

## When extending an existing tracker

If the user asks to add a new button/action to a tracker built this way:
1. Add it to the shared state machine's transition table and to `updateButtons()` — don't write one-off enable/disable logic for just the new button.
2. Decide whether it's resumable (participates in the "resume" label swap and mutual-exclusion group) or terminal (like `STOP`).
3. Decide whether the readout should keep ticking or freeze for this new state, and implement it in `updateReadout()`.
4. Give it its own accent color and log tag color from `BASE_STYLE.md`'s palette conventions — don't reuse an existing action's color.
5. Update the `.controls` grid column count and the mobile breakpoint's column count to fit the new button count.
