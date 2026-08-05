# BASE_STYLE — "Control Panel" design system

Visual language for activity/state-tracking widgets: a dark hardware control-panel aesthetic (LED indicators, physical toggle-style buttons, mono-spaced telemetry). Reuse these tokens verbatim so multiple widgets in a conversation/project look like one product family. Only diverge on explicit user request.

## Fonts

Load via Google Fonts:
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=JetBrains+Mono:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

| Role | Font | Used for |
|---|---|---|
| Display | `Space Grotesk` (600–700) | Panel/page title only |
| Mono | `JetBrains Mono` (400–700) | Eyebrow labels, status chip, big timer readout, all log/table data, tags |
| Body | `Inter` (400–600) | Button labels, running prose (if any) |

Numeric displays (timer, table) should set `font-variant-numeric: tabular-nums` so digits don't jitter as they change.

## Color tokens

```css
:root{
  --bg-0:#0B0D10;              /* page background base */
  --bg-1:#14171B;              /* sticky table header bg */
  --panel:#1B1F24;             /* card background (bottom of gradient) */
  --panel-raised:#20252B;      /* card background (top of gradient) / hover */
  --line:rgba(255,255,255,0.08);
  --line-strong:rgba(255,255,255,0.14);
  --text-hi:#EDEFF2;           /* primary text */
  --text-mid:#9BA3AE;          /* secondary text */
  --text-lo:#5C6470;           /* tertiary / disabled / eyebrow text */

  /* state/action accents — one per action, never reused */
  --c-idle:#5C6470;   /* gray */
  --c-run:#3DDC84;    /* green  — START / RUNNING / RESUME */
  --c-pause:#F2A93B;  /* amber  — PAUSE */
  --c-break:#5B9DF2;  /* blue   — BREAK */
  --c-stop:#E5484D;   /* red    — STOP */
  --c-over:#7FD1D1;   /* teal   — OVER / any "hard freeze" action */
}
```
When adding a new action, pick an unused hue at similar saturation/lightness (~55–70% lightness, medium-high saturation) so it reads clearly against the dark background and doesn't collide with an existing action's meaning (green=go, red=stop, amber=caution/pause, blue=secondary pause, teal=freeze).

## Background & overlay box (base pattern)

This is the reusable foundation for *any* single-panel artifact in this style — not just trackers. Full page is a dark instrument backdrop; content sits inside one centered "kotak" (box) that reads as an overlay floating above it.

```css
body{
  min-height:100vh;
  background:
    radial-gradient(circle at 20% 0%, rgba(91,157,242,0.08), transparent 45%),
    radial-gradient(circle at 85% 100%, rgba(61,220,132,0.06), transparent 40%),
    repeating-linear-gradient(0deg, rgba(255,255,255,0.02) 0px, rgba(255,255,255,0.02) 1px, transparent 1px, transparent 40px),
    repeating-linear-gradient(90deg, rgba(255,255,255,0.02) 0px, rgba(255,255,255,0.02) 1px, transparent 1px, transparent 40px),
    var(--bg-0);
  display:flex;
  align-items:center;
  justify-content:center;
  padding:32px 16px;
}

.panel{
  width:100%;
  max-width:760px;              /* widen/narrow per content, keep the rest */
  background:linear-gradient(180deg, var(--panel-raised), var(--panel));
  border:1px solid var(--line);
  border-radius:18px;
  box-shadow:
    0 40px 90px rgba(0,0,0,0.55),   /* the "floating overlay" depth cue */
    0 1px 0 rgba(255,255,255,0.04) inset;
  overflow:hidden;
}
```

What makes this the "overlay kotak" effect, in order of importance:
1. **Dark backdrop, not flat black** — two soft radial color washes (blue + green, low opacity) plus a faint 40px grid give the background depth without competing with the panel.
2. **One box, centered** — flexbox-centered on the viewport; the box is the only light-bordered shape on the page, so the eye lands there immediately.
3. **Heavy, soft shadow** — a large-blur, low-opacity shadow (`0 40px 90px rgba(0,0,0,.55)`) is what sells "floating overlay" rather than "inline card." Don't use a tight/sharp shadow here.
4. **Gradient fill, not flat fill** — `--panel-raised` → `--panel` (top-to-bottom) gives the box a subtle physical thickness.
5. **Internal sections separated by hairline rules** (`1px solid var(--line)`), not by extra spacing/margins — keeps the box feeling like one solid unit rather than stacked cards.

Reuse this block as-is for new artifacts (dashboards, forms, single-tool widgets, etc.); only change `max-width` and what goes inside `.panel`. The action-specific pieces below (readout, controls, log) are tracker-specific — swap them out for whatever the new artifact needs, but keep this outer shell.

## Section patterns

**Head**: eyebrow (mono, 11px, uppercase, letter-spacing 0.14em, `--text-lo`) + title (Space Grotesk 700, 24px) on the left; a pill-shaped status chip on the right with an 8px LED dot (`background: var(--c-<state>)`, pulsing animation only while in an active/running state) and mono status text.

**Readout**: centered big mono number (56px, 600 weight, `tabular-nums`) with a small uppercase mono label above and a small mono subtitle below explaining what it's counting.

**Controls**: CSS grid, one column per button, `gap: 1px` with `background: var(--line)` behind so the 1px gaps render as dividers. Each button: stacked small color-coded square "dot" (10px, 3px radius) above a bold uppercase Inter label (13px, letter-spacing 0.06em). Hover (enabled only): background lightens to `--panel-raised`, text brightens, dot gains a matching-color glow (`box-shadow: 0 0 10px var(--c-x)`). Disabled: `opacity:.45`, `cursor:not-allowed`, no hover effects. On narrow viewports (`≤520px`) reflow the grid to fewer columns (3 fits 4–5 buttons reasonably) rather than shrinking buttons past legibility.

**Log**: mono table inside a bordered, rounded, `max-height`-capped scroll container with a sticky header (`background: var(--bg-1)`). Each row: a small colored pill "tag" (action name, 10px, that action's accent at ~14% opacity background / full accent text) followed by the human-readable message. The still-open row gets a subtle highlight (`background: rgba(255,255,255,0.02)`) and brighter text than closed rows.

## Interaction feel

- All color use should trace back to the accent tokens above — don't introduce ad-hoc colors for new UI bits.
- Keep copy in the language the user is using (this family currently uses Indonesian log/status copy); keep code/CSS/identifiers in English regardless.
- No browser storage APIs — all state lives in JS variables for the session, per artifact constraints.
