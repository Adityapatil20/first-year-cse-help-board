# Bridge2Engg — 1st Year Transition & Student Support

A calm, empathetic orientation portal for first-year B.E. / B.Tech students in Karnataka (VTU) making the jump from PUC to engineering.

Built with **pure HTML and CSS — zero JavaScript**.

## Why this exists

PUC rewards memorising a blueprint for one board exam. Engineering rewards self-study, continuous internals (CIE), lab work, and asking for help early. That shift catches a lot of capable students off guard — academically, financially, and personally. Bridge2Engg names those challenges honestly and gives practical first steps, instead of generic motivation.

## What's inside

- **PUC vs. Engineering reality check** — study style, evaluation, and attendance, side by side
- **4-week bridge course roadmap**
  1. Mathematics refresher (calculus, matrices, vectors, trigonometry)
  2. Programming & logic foundations (flowcharts, C/Python basics)
  3. Engineering physics & basic electronics
  4. Communication & technical drafting
- **Post-joining challenges, by category** — Academic & Study Shock · Family & Hostel Life · Time & Stress Management (pure-CSS radio tabs, no JS)
- **First 30 Days survival checklist** — tickable checkboxes with a CSS-only progress counter
- **Open letters from seniors** — reassurance about first internals, English-medium lectures, and family expectations
- **FAQ accordion** — native `<details>` / `<summary>`, e.g. "What if I didn't take Computer Science in PUC?"
- **Confidential support form** — optional/anonymous name, branch, category of concern, and message. The page stores nothing; submitting drafts the message in the student's own email app.
- **Campus resources strip** — including Tele-MANAS **14416** and the UGC anti-ragging helpline **1800-180-5522**

## How to run

No build step, no dependencies.

1. Download `index.html` and `style.css` into the same folder.
2. Open `index.html` in any browser.

Or host it as a static site (GitHub Pages: repo **Settings → Pages → Deploy from branch → main / root**).

## Project structure

```
.
├── index.html   # All content and structure (semantic HTML5)
└── style.css    # All styling, tabs, checklist and FAQ behaviour
```

## Design notes

- Palette: Deep Navy `#0F2A44`, Warm Off-White `#F8FAFC`, Calm Teal `#0D9488`
- System sans-serif stack, 1.6 line-height, 8–12px card radius
- Responsive, keyboard-navigable, with visible focus states and a skip-to-content link
- Checklist ticks reset on reload — the page says so, rather than pretending to save

## Limitations (honest ones)

- No backend: the support form cannot collect or store submissions.
- Checklist progress is not persisted.
- Helpline numbers should be re-checked before each academic year.

## Future ideas

- Persist checklist progress with a small amount of JavaScript / localStorage
- A real mentorship request backend with privacy safeguards
- Branch-wise bridge modules and Kannada-language support
