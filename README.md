# senior-eye

A senior designer's eye for AI slop, as a skill for coding agents.

AI slop is the set of defaults a model stamps on every first generation: the uppercase label above each title, the `01 / 02 / 03`, the glowing dot, the 1px border on everything, the one italic word in the headline. senior-eye renders your landing page or dashboard, measures it, and reports each of those defaults with where it is, the number behind it and a design solution.

It never edits your code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/report-dark.png">
  <img src="assets/report-light.png" alt="The senior-eye visual report: problems listed by severity on the left, and one open finding with its location, its score and a marked screenshot of the italic word in the headline.">
</picture>

## Install

```bash
npx skills add brenoguerradsgn/senior-eye --skill senior-eye
```

Then ask your agent, in any language:

> Review this page for AI slop

> Tira o slop dessa página

You can point it at a running dev server, an HTML file or a published URL.

**Requirements:** Node 22+ and Google Chrome or Chromium, used headless to render and measure the page. Without Chrome, the review falls back to reading the code, says so at the top, and skips the visual report.

## What a review looks like

Every screenshot here comes from one real run, on a generated landing page for a course that doesn't exist. This is the page:

<img src="assets/reviewed-page.png" alt="The reviewed page: a cream landing page with a serif headline, an orange italic word, a pill with a green dot above it and a tilted terminal.">

It looks finished. The review found 20 problems holding 47 named patterns:

| Severity | Problems | Some of what it found |
| --- | --- | --- |
| Breaks use | 2 | Testimonials and instructor still in `[Name]` placeholders; capital labels over the section titles, down to 2.96:1 contrast |
| Hurts reading | 8 | Muted gray at 3.23:1, body lines of 35 to 39 characters on a phone, 48% of spacing on the 4px grid |
| Cosmetic | 10 | An italic word in four headlines, borders on 96% of surfaces, a FAQ that opens with no transition |

### Each finding is a small design brief

It says where the problem is, what was measured, what the element was trying to do, why it looks AI-made, and how to do that job instead.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/finding-dark.png">
  <img src="assets/finding-light.png" width="720" alt="One complete finding: title, location, score of 0.7, marked screenshot, measurement, function, reason and solution.">
</picture>

For problems the page fails by rule, such as contrast, the finding cites the WCAG criterion and both values.

### You answer before anything is applied

Comment on a finding or refuse it, press **Copy for Claude**, and paste the block back into the conversation. The skill saves your answers next to the report. If you refuse something and say why, it asks whether that should become a project decision, so later reviews know it was deliberate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/answers-dark.png">
  <img src="assets/answers-light.png" alt="The comment dialog open on a finding, with one other finding refused in the side list.">
</picture>

### What you get

| File | For |
| --- | --- |
| `slop-report.md` | You and your agent: the full report as text, in design terms, with no code |
| `.slop/slop-report-visual.html` | You: the visual report, in light and dark, with a marked crop for each finding |
| `.slop/slop-answers.md` | Your agent: what you refused and what you commented |
| `.slop/decisions.md` | Later reviews: the patterns your team chose on purpose |

To keep the decisions in git and the rest out of it, add this to your `.gitignore`:

```gitignore
.slop/*
!.slop/decisions.md
slop-report.md
```

## What it looks for

It walks eight questions on every screen, with 21 main rules in [SKILL.md](skills/senior-eye/SKILL.md) and the rest of the catalog in [patterns.md](skills/senior-eye/references/patterns.md).

| Question | For example |
| --- | --- |
| Is the structure designed, or the obvious arrangement? | Sidebar plus cards, identical card grids, the stock hero |
| Is the background or imagery atmosphere filling space? | Grid lines, blurred radial light, placeholders |
| Is the type a decision, or the default? | One italic or gradient word, letter-spacing that is off |
| Which small texts, numbers, dots and badges have no job? | Uppercase labels, `01 / 02 / 03`, status dots, pills |
| Are strokes, shadows, glows and radius stamped on everything? | A 1px stroke everywhere, a glow under the button |
| Is the palette a default? | AI purple, gradients as mood, stock status colors |
| Do components respond? | Dropdowns with no transition, missing hovers |
| Which readability and access floors break? | Low contrast and control boundaries below 3:1, missing alt text, form labels, link and button names or page language, small text, lines too long or too short, sideways scroll at 320px |

## How it decides

**It measures.** The page is rendered at 1440px, 390px and 320px (the 320px run checks WCAG 1.4.10 reflow). A finding needs a measured value or evidence in the project, and it must match a named pattern. "Looks generic" is not a finding. The JSON also carries layout context — optical balance, painted coverage of the first screen, alignment simplicity and chromatic colour count — used as measured support for structure findings, never as a finding on its own.

**It shows its sources.** The thresholds, rules and their evidence level are mapped to published research in [evidence.md](skills/senior-eye/references/evidence.md): homogenization studies, accessibility prevalence data, readability and typography experiments, motion and touch-target research, and evaluation-reliability work. Where a number is a craft heuristic or the evidence is mixed, the file says so.

**It tells slop from a decision.** A pattern can be deliberate, so each one gets a score:

```
final = S × (1 − R × k)

S  how strong the slop pattern is
R  design evidence: brand colors, visible craft, sound type, a function
k  how far your documented brand or design system covers it
```

| Score | Where it goes |
| --- | --- |
| 0.5 or more | A finding |
| 0.3 to 0.5 | Needs your confirmation |
| Below 0.3 | Present but decided |

Nothing is dropped; the score only decides the list. Problems that hurt whoever uses the page, such as contrast below the floor, skip the score and are always findings. If you have a `DESIGN.md`, a brand guide or a design-system doc, keep it in the project: the review reads it first.

**It solves the function.** Solutions come from [solutions.md](skills/senior-eye/references/solutions.md), use your page's own system, and can't trade one slop pattern for another. When the answer takes a designer, as with a hero background, the finding says "needs human direction" and lists the questions to answer.

## What it doesn't do

- **It doesn't apply the fixes.** It reports and proposes. Removing slop makes a page cleaner, not better; the design decision is still yours.
- **It doesn't rewrite copy** or judge the writing.
- **It isn't a full accessibility audit.** It measures text and control contrast, missing accessible names and page language, small targets, 320px reflow, focus-outline removal, and readability floors, and lists what it did not check (text spacing override, zoom to 200%, color-only signals, keyboard traversal, deeper ARIA and structure).
- **It isn't a general code review.**

## Contributing

Found a pattern it misses, or a deliberate choice it accused? [Open an issue](https://github.com/brenoguerradsgn/senior-eye/issues) with a screenshot and, if you can, the finding's block from `slop-report.md`.

## License

[MIT](LICENSE)
