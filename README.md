# Via Nova — First-Year Transition and Student Support Guide

**Via Nova** is Latin for “new way.” Tagline: *A new way into engineering.* Logo: **Nova Compass** — an off-white four-point nova/compass star with a teal V inside a near-black rounded square.

**Live website:** https://adityapatil20.github.io/first-year-cse-help-board/

Via Nova is an independent student guide for first-year B.E. / B.Tech students in Karnataka (VTU) moving from PUC to engineering. It explains how a semester is structured and gives specified, practical actions for attendance, CIE/SEE, study routine, hostel and family adjustment, scholarships, and asking for help early.

Built with **pure HTML5 and CSS3 — zero JavaScript**, no frameworks, and no build step.

> Independent student guide, updated December 2026. Via Nova is not an official VTU, university, or college portal. Attendance thresholds, CIE minimums, condonation provisions, scholarship eligibility, and dates are institution- and scheme-dependent; verify every rule with your college handbook, department, and faculty mentor.

## Why this exists

PUC rewards memorising a blueprint for one board exam. Engineering rewards self-study, continuous internals (CIE), laboratory work, and asking for help early. That shift catches capable students off guard — academically, financially, and personally. Via Nova names those challenges plainly and states the next action, instead of offering generic motivation.

## What is inside

The website follows a systematic 01–10 structure:

1. **Quick Answers** — identify the problem and follow the specified action, with worked attendance and CIE examples
2. **Reality Check** — PUC versus engineering: study style, evaluation, and attendance
3. **Biology Background Pathway** — facts, myth-vs-fact, diagnostic questions, subject-wise solutions and a 30–60–90 day catch-up plan for biology/PCB-background students
4. **Bridge Modules** — a four-week plan to close the gap left by PUC: mathematics, programming and logic, engineering physics and basic electronics, communication and technical drafting
4. **Study Routine** — a realistic weekly routine and subject rotation
5. **Student Life** — common problems by category (academic difficulty; family, hostel and finance; time, stress and wellbeing) using pure-CSS radio tabs
7. **Examination Preparation** — CIE, SEE, laboratory records, and viva voce
8. **FAQ** — native `<details>` / `<summary>` accordions, including attendance shortage, low CIE, backlog, language difficulty, and scholarship questions
9. **Resources** — verified help beyond the page, including clickable SSP, SWAYAM, NPTEL, Khan Academy, and freeCodeCamp links
10. **Support** — draft a support email, correctly addressed to a faculty mentor, counselling centre, or scholarship desk

Helplines shown on the site: Tele-MANAS **14416**, UGC anti-ragging **1800-180-5522**, Emergency **112**.

## How to run

No build step and no dependencies.

1. Download `index.html` and `style.css` into the same folder.
2. Open `index.html` in any browser.

Or host it as a static site (GitHub Pages: repo **Settings → Pages → Deploy from branch → main / root**).

## Project structure

```
.
├── index.html   # All content and structure (semantic HTML5)
└── README.md    # This file
```

## Design notes

- **Style: Premium Minimal** — calm, spacious layout with a soft off-white background, near-black text, and restrained navy/teal accents used only for action and priority
- Slim translucent sticky header, pill-shaped actions, large rounded cards, and a centered hero: “Begin with clarity.”
- System sans-serif stack with a clear type hierarchy and comfortable line-height
- Responsive layout with a compact mobile header; headline and both primary actions are visible in the first mobile viewport
- System light/dark mode, visible focus states, reduced-motion support, and print styles
- Structured technical English throughout, with consistent CIE / SEE / IA / viva voce / mentor / counselling terminology

## Limitations (stated honestly)

- No backend and no JavaScript: the support section drafts an email in the student's own email app. It stores nothing, sends nothing by itself, and is **not anonymous** — the student adds the correct official recipient before sending.
- Helpline numbers, scholarship dates, and academic rules should be re-checked each academic year.

## Future ideas

- A real mentorship request backend with privacy safeguards
- Branch-wise bridge modules and Kannada-language support

## Quality upgrade

- Sticky Contents 01–10 bar with mobile collapsible toggle
- “Start here in 5 minutes” route and key-point summary boxes
- Inline SVG diagrams for the PUC-to-engineering pathway, attendance/CIE examples, and Biology 30–60–90 timeline
- Dated source notes: sources checked December 2026; verify current rules with your institution/VTU
- About/maintainer line and GitHub issues feedback route with public-posting privacy warning
- Back-to-top, improved focus, reduced-motion and print behaviour
- Still pure HTML/CSS with zero JavaScript

- CSS-only animations: hero entrance, floating Nova stars/orbs, staggered cards, animated SVG diagrams, hover lift/shine, nav underline sweeps; prefers-reduced-motion respected; zero JavaScript.

- Opens with a dark glowing cover page explaining Via Nova (Latin for “new way”: Via = way/path, Nova = new star), with Enter Via Nova and Biology Pathway actions plus glass feature cards; pure CSS animations, zero JavaScript.

- The whole website uses a dark glowing student-platform design: near-black navy background, pink/purple/blue/teal aurora glow, starfield, glass cards/header/contents, gradient headlines/buttons, dark tables/tabs/FAQ/support form; content preserved, pure CSS animations, zero JavaScript.

- Typography is upright and proper throughout: no italic/oblique/slanted text, clean sans headings/body/buttons/cards/FAQ/form/code text with normal letter-spacing.

- Mobile text wrapping is protected so headings/labels such as Attendance never break letter-by-letter vertically; comparison tables stack into full-width readable rows on small screens.

- 11/10 upgrade: 14 guided sections with Choose Your Path (6 personalised paths), Branch Explorer, Coding Starter Roadmap, Campus Life Essentials with Kannada phrases, Semester Survival Kit, subject-wise Resource Hub and mentor message templates. Pure HTML/CSS only, zero JavaScript; run by opening index.html with style.css in the same folder, or use the single via-nova.html file.
- Mobile Contents navigation fix: contents bar scrolls away on phones, compact two-column contents grid, sections land below sticky header.
