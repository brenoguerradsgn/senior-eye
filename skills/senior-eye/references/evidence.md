# Evidence behind the rules and numbers

Every rule, threshold and measured key in this skill, with the source that supports it and how strong that support is. Read this before changing a number.

**Evidence levels used here**

| Tag | Meaning |
| --- | --- |
| **Peer-reviewed** | Published in a peer-reviewed venue (journal, ACM CHI/UIST/DIS/ASSETS, ACL, NeurIPS, etc.) |
| **Preprint** | arXiv or similar, not yet peer-reviewed; useful and current, cite with that caveat |
| **Standard** | W3C normative specification or note |
| **Industry guideline** | Widely used guidance from NN/g, OWASP, design-tool docs; not an experiment by itself |
| **Craft heuristic** | A design convention from practice with no direct measurement behind it. Report it as the named pattern and let the designer score place it; never present it as a WCAG rule. |

When this file and SKILL.md disagree on a threshold, the measured value in the script is the one executed; update both together.

---

## 1. Why the catalog exists: AI slop and design homogenization

| Source | What it shows | Level |
| --- | --- | --- |
| Goree, Doosti, Crandall & Su, *Investigating the Homogenization of Web Design: A Mixed-Methods Approach*, CHI 2021 — <https://doi.org/10.1145/3411764.3445156> | Across real websites, colour distance declined **32%** (2008–2019) and layout distance declined **44%** (2010–2019); interviews with 11 designers help explain why. The strongest direct evidence that web design converges. | Peer-reviewed |
| Doshi & Hauser, *Generative AI enhances individual creativity but reduces the collective diversity of novel content*, Science Advances 2024 — <https://pmc.ncbi.nlm.nih.gov/articles/PMC11244532/> | GenAI ideas raised individual creativity but AI-assisted outputs became **more similar to each other**; a controlled causal experiment (stories, not UI). | Peer-reviewed |
| Wadinambiarachchi et al., *Homogenization Effects of LLMs on Human Creative Ideation*, C&C 2024 — <https://dl.acm.org/doi/10.1145/3635636.3656204> | 36 participants: ChatGPT users generated less semantically distinct ideas at group level (d = 0.47). | Peer-reviewed |
| *The Effects of Generative AI on Design Fixation and Divergent Thinking*, CHI 2024 — <https://dl.acm.org/doi/10.1145/3613904.3642919> | N = 60: GenAI support increased design fixation (Bayes factor 124) and reduced fluency, variety and originality of ideas. Supports "report and propose, never edit". | Peer-reviewed |
| Guriță & Vatavu, *Good Accessibility, Handcuffed Creativity: AI-Generated UIs Between Accessibility Guidelines and Practitioners' Expectations*, DIS 2025 — <https://dl.acm.org/doi/10.1145/3715336.3735691> | 90 UIs from FigmaAI and Galileo: mean structural similarity **0.88–0.93**; basic WCAG compliance was mostly met. Passing accessibility checks is not design quality. | Peer-reviewed |
| Shin et al., *Interrogating Design Homogenization in Web Vibe Coding*, arXiv 2026 — <https://arxiv.org/abs/2603.13036> | Maps homogenization risks across the vibe-coding lifecycle and proposes **productive friction** as mitigation. The skill's "report only, your decision" and `.slop/decisions.md` are productive friction. | Preprint |
| Kommers et al., *Why Slop Matters*, arXiv 2025 — <https://arxiv.org/abs/2601.06060> | Prototypical slop: superficial competence, asymmetric effort, mass producibility. | Preprint |
| *AI-Generated "Slop" in Online Biomedical Science Educational Videos*, JMIR Med Educ 2025 — <https://mededu.jmir.org/2025/1/e80084> | Defines slop through degree of human care ("careless speech"); 1,082 videos screened, 5.3% probably low-quality AI. | Peer-reviewed |

**What this does not prove:** that every named pattern (uppercase eyebrow, 0-prefixed ordinal, italic headline word, glow, pill, dot) is individually more common in AI outputs than in human work. That is a testable hypothesis: run `measure.mjs` on a corpus of LLM-generated pages and human-designed pages and compare prevalence. Until then, those patterns are collected observations, not measured frequencies.

---

## 2. Why the skill measures by rules instead of trusting a model's eye

| Source | What it shows | Level |
| --- | --- | --- |
| Wu et al., *UIClip: A Data-driven Model for Assessing User Interface Design*, UIST 2024 — <https://dl.acm.org/doi/10.1145/3654777.3676408> | 12 designers, 2.3M UI screenshots. GPT-4V pair accuracy on design quality was **51.58%** (near chance); UIClip reached 75.12%; human inter-rater reliability was modest (Krippendorff α = 0.37). The synthetic **jitter** method (degrade one property at a time with known defects) is the template for testing this skill's detector. | Peer-reviewed |
| *DesignPref: Capturing Personal Preferences in Visual Design Generation*, arXiv 2025 — <https://arxiv.org/abs/2511.20513> | 12k pairwise UI comparisons from 20 professional designers: binary preference Krippendorff **α = 0.248** (mean agreement 0.624); personalized models beat aggregate judges. Designer "taste" is not one truth. | Preprint |
| Li et al., *WebDevJudge: Evaluating (M)LLMs as Critiques for Web Development Quality*, arXiv 2025 — <https://arxiv.org/abs/2510.18560> | Rubric trees raised inter-annotator agreement from **65% to 92%** (with ties; 95.5% human-written / 96.9% LLM-generated without ties). Best LLM judges stayed >15% behind experts. Binary rubric grading calibrated better than Likert for single answers; pairwise comparison was more consistent than absolute scoring. | Preprint |
| Guerino et al., *Can GPT-4o Evaluate Usability Like Human Experts?*, INTERACT 2025 — <https://arxiv.org/abs/2506.16345> | GPT-4o found only **21.2%** of the issues human experts found, produced 27 new ones, and several false positives from hallucination. Supports hard rule 3 (only report with measurement) and a verification pass. | Peer-reviewed |
| Nielsen & Molich, *Heuristic Evaluation of User Interfaces*, CHI 1990 — <https://dl.acm.org/doi/10.1145/97243.97281> · Nielsen, *Reliability of severity estimates…*, 1992 — <https://dl.acm.org/doi/10.1145/1125021.1125117> | One evaluator finds 20–51% of problems; five find 55–90%. Single-rater severity is unreliable; the mean of four raters lands within half a point 95% of the time. Calibration needs multiple raters. | Peer-reviewed |
| *UI-Bench: A Benchmark for Evaluating Design Capabilities of AI Text-to-App Tools*, arXiv 2025 — <https://arxiv.org/abs/2508.20410> | 4,075 blinded expert pairwise judgments; argues CLIP/FID are weak proxies for aesthetic preference. Reference protocol for expert pairwise ranking. | Preprint |
| *WebVR: Benchmarking Multimodal LLMs for WebPage Recreation…*, 2026 — <https://webvr-benchmark.github.io/assets/paper.pdf> | Atomic binary visual rubrics ("visual proof only") reached **96%** agreement with human preferences; interaction/motion was the weakest dimension (~60). Matches this skill's atomic measured rules; Q7/Q8 need the most care. | Preprint |
| Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*, NeurIPS 2023 — <https://arxiv.org/abs/2306.05685> | Documents position, verbosity and self-enhancement biases; GPT-4 agreement with humans ~85% vs 81% between humans. | Peer-reviewed |

**Not yet validated in this skill:** the `S × (1 − R × k)` formula, its weights (0.8/0.6, +0.15, +0.10, 0.25 each, `k` 0.5/0.9/1), the cut-offs 0.5 and 0.3, and the design-craft seal's point rules. They are explicit engineered heuristics, not measured laws. See §6 for how to calibrate them.

---

## 3. Rule-by-rule and threshold map

### Q1–Q6: structure, background, type, markers, strokes, palette

| Rule / key | What is measured | Evidence | Level / notes |
| --- | --- | --- | --- |
| Rule 1 dashboard structure, `identicalCards`, `heroTemplate`, `cardOffRhythm` | Layout variety and template assembly | Homogenization sources in §1; Ngo et al. 2003 measures (balance, regularity, simplicity) — <https://doi.org/10.1016/S0020-0255(02)00404-8>; Tuch et al. 2012 on complexity and prototypicality — <https://dl.acm.org/doi/10.1016/j.ijhcs.2012.06.003> | The patterns are observational; the 3+ identical-card and ≥3 hero-piece thresholds are craft heuristics. |
| Rule 2 shared grid, `nearMissAlignment` (2–6px off a line shared by 3+ blocks) | Edge alignment | Gestalt grouping and alignment (Wagemans et al. 2012 — <https://doi.org/10.1037/a0029333>; Ngo et al. 2003 alignment/regularity measures) | 2–6px window and 3+ blocks are engineering tolerances, not measured laws. |
| Rule 3 spacing, `headingCloserToPrevious`, `spacing.shareOn4pxGrid` (< 0.6), `mostUsed` | Grouping and spacing scale | Proximity is the strongest grouping cue (Wagemans et al. 2012; Elder & Goldberg report ~75% entropy reduction vs ~10% for continuation/similarity). White-space studies: ~55% preferred in news pages (<https://doi.org/10.1109/ACCESS.2019.2913407>); >50% white space hurt perceived usability in one e-commerce experiment (<https://www.igi-global.com/gateway/article/62277>). | Grouping is evidence-backed; the 4px grid share and the 0.6 cut-off are craft heuristics. Do not prescribe "more whitespace" in general. |
| Rule 4 `cornerButtonOff` | Corner control alignment vs frame padding and title centre | No direct experimental source; alignment craft | Craft heuristic. |
| Rule 5 backgrounds, `gridLines`, `radialBackground`, `blurBlob` | Decorative backgrounds and blurred radial light | Indirect: visual complexity reduces appeal (Reinecke et al. 2013 — <https://dl.acm.org/doi/10.1145/2470654.2481281>); homogenization §1. No study measures "radial light = AI". | Craft heuristic / observational tell; the old "~90%" figure was unsourced and was removed. |
| Rule 6 placeholders, `placeholderText`, `skeletonPlaceholder`, `stripes` | Empty or fake content standing in for real content | No direct experiment; usability craft (fake testimonials/names hurt trust) | Craft heuristic. |
| Rule 7 `italicHeadlinePart`, `flatGradientText` | Italic word or flat gradient inside a headline | No legibility evidence that either is bad; observational AI tell | Craft heuristic / corpus hypothesis in §1. |
| Rule 8 `sizePair` (≥ 1.5×) | Large text with a small tracked/uppercase/low-contrast label | No direct source for the 1.5× ratio; hierarchy craft | Craft heuristic. |
| Rule 9 wide/crushed tracking (> 0.05em; < −0.04em ≥48px, < −0.03em 28–47px) | Letter-spacing | No direct peer-reviewed threshold found; WCAG 1.4.12 text spacing override uses 0.12em letter-spacing as a testable floor — <https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html> | **Craft heuristic.** Treat the thresholds as heuristics and say so if challenged. |
| Rule 10 `uppercaseOnHeading`, `uppercaseElsewhere` | All-caps text | Arditi & Cho, *Letter case and text legibility in normal and low vision*, Vision Research 2007 — <https://pubmed.ncbi.nlm.nih.gov/17675131/>: mixed/lower case is more legible than all caps at normal sizes; caps help only near the acuity limit. | Readability claim is evidence-backed for long uppercase text. "Eyebrow caps = AI" is a stylistic tell, not proven by readability research. |
| Rule 11 `zeroOrdinals`, `plainOrdinals` | 0-prefixed and decorative numbering | No empirical source | Craft heuristic. The old "100% have no purpose" claim was removed. |
| Rules 12–13 `dots`, `pills` | Glowing/pulsing dots; statusless pills | No empirical source | Craft heuristic. |
| Rule 14 `strokes.share` > 0.5 | Borders stamped on surfaces | No direct source; Ngo 2003 regularity/cohesion framework | Craft heuristic. |
| Rule 15 `glowUnderButton`, `coloredGlow` | Coloured glow under buttons/cards | No direct source; Reinecke 2013 complexity/colourfulness supports reducing visual noise generally | Craft heuristic. |
| Rule 16 transitions | Missing motion, timing range, reduced motion | NN/g, *Executing UX Animations* (2020) — <https://www.nngroup.com/articles/animation-duration/>: most animations 100–500ms, simple feedback ~100ms, screen changes 200–300ms, >500ms drags, ease-out, exits slightly shorter. Mattes et al., INTERACT 2011 — <https://dl.ifip.org/db/conf/interact/interact2011-4/MattesSHF11.pdf>: mean preferred durations 245–341ms, >70% find animations useful, large individual differences → allow disabling. IVIS animated transitions study, IJHCI 2022 — <https://doi.org/10.1080/10447318.2022.2041886>: ~150ms appropriate, >450ms too slow. WCAG 2.3.3 Animation from Interactions (AAA). | The range 100–500ms and the 80ms/500ms report window are grounded in these guidelines/studies. Easing is guideline-level. |
| Rule 17 hover and focus | Hover state, focus indicator | NN/g *Button States* (2025) — <https://www.nngroup.com/articles/button-states-communicate-interaction/>: hover signals clickability; hover does not exist on touch and is emulated inconsistently (React Aria — <https://react-aria.adobe.com/blog/building-a-button-part-2>; Smashing hover/pointer guide — <https://www.smashingmagazine.com/2022/03/guide-hover-pointer-media-queries/>). WCAG 2.4.7 Focus Visible (AA). | Hover existence is guideline-level; "hover only of a stroke" and "border kept on hover" are craft heuristics. `focusRemoved` maps to WCAG 2.4.7 and must be confirmed in code. |

### Q8: readability, accessibility and inclusive use

| Rule / key | What is measured | Evidence | Level / notes |
| --- | --- | --- | --- |
| Rule 18 `lowContrast` | Text contrast vs real background, 4.5:1 / 3:1 | WCAG 2.2 1.4.3 — <https://www.w3.org/TR/WCAG22/> (large text: 24px, or 18.66px bold). WebAIM Million 2025 — <https://webaim.org/projects/million/2025/>: **94.8%** of home pages had detectable WCAG failures, **79.1%** low-contrast text, average 51 errors/page, six categories = 96% of errors. | Standard + prevalence data. APCA is not standardized and has limited published validation (Ulitin, HCII 2023 — <https://link.springer.com/chapter/10.1007/978-3-031-35992-7_53>; W3C subgroup inactive/not approved — <https://www.w3.org/WAI/GL/task-forces/silver/wiki/Visual_Contrast_of_Text_Subgroup>); keep the WCAG ratio as normative. |
| Rule 19 `missingAlt`, `missingLabel`, `emptyLink`, `emptyButton`, `missingLang` | Accessible names and page language | WCAG 1.1.1, 3.3.2, 2.4.4, 4.1.2, 3.1.1. WebAIM Million 2025 prevalence: missing alt **55.5%**, missing form labels **48.2%**, empty links **45.4%**, empty buttons **29.6%**, missing document language **15.8%**. | Standard + prevalence data. Decorative `alt=""` is valid and not reported. |
| Rule 20 `lowControlContrast` | Border or fill that identifies a control vs surrounding surface, 3:1 | WCAG 2.2 1.4.11 Non-text Contrast (AA) — <https://www.w3.org/TR/WCAG22/>. | Standard. Scope is buttons/inputs/selects/textareas; icons, charts and state indicators remain under "Not verified". |
| Rule 21 `reflow` | 320px horizontal scroll or layout wider than the screen | WCAG 2.2 1.4.10 Reflow (AA): content can be presented without 2D scrolling at a 320 CSS px width. | Standard. Measured by the 320px run. |
| `smallBodyText` | Body text under 16px (or <14px) | Rello, Pielot & Marcos, *Make It Big!*, CHI 2016 — <https://dl.acm.org/doi/10.1145/2858036.2858204>: 104 participants on Wikipedia; font sizes 10–26pt, line spacing 0.8–1.8; **18pt or larger** improved readability and comprehension, extremes of spacing impaired. | Peer-reviewed, though "18pt" on a text-heavy site does not mean every dashboard label. |
| `longFormSmall` (advisory) | Text-heavy page (≥1,200 prose chars) with main prose averaging <18px | Same as `smallBodyText`; advisory because 16px is a valid common body size — list under "Needs your confirmation". | Peer-reviewed evidence, advisory threshold. |
| `bodyLeading` | Line height <1.35 or >1.8 | Petrie et al., ASSETS 2013 — <https://dl.acm.org/doi/10.1145/2513383.2513414>: 1.5 or double spacing was preferred by younger and older adults (no performance difference). Rello 2016: 0.8 and 1.8 line spacing impaired readability/comprehension. | Preference/support evidence; thresholds are an operational band around ~1.5. |
| `lineLength` | Chars per line <40 or >95 | Dyson & Haselgrove, IJHCS 2001 — <https://dl.acm.org/doi/10.1006/ijhc.2001.0458>: 55 cpl gave the best comprehension and rate; 100 cpl gave worse comprehension than 55. Shaikh & Chaparro, 2005 — <https://doi.org/10.1177/154193120504900514>: 95 cpl was read **faster**. Dyson, 2004 review — <https://gwern.net/doc/design/typography/2004-dyson.pdf>: longer lines generally faster reading. | Peer-reviewed but **mixed** (speed vs comprehension). Target 55–75; report <40 or >95 as the outer band. |
| `smallTarget` | Targets under 24×24px whose 24px circle touches another target | WCAG 2.2 2.5.8 Target Size (Minimum) (AA), with spacing exception. | Standard. |
| `smallTouchTarget` (advisory) | Controls under ~36px at phone widths (390/320) | Parhi, Karlson & Bederson, MobileHCI 2006 — <https://dl.acm.org/doi/10.1145/1152215.1152260>: 9.2mm (discrete) and 9.6mm (serial) for one-handed thumb use, ≈35–36 CSS px. | Peer-reviewed; advisory only — WCAG 24px remains the always-reported floor. |

### Layout context (not a pattern)

| Key | What it approximates | Evidence | Level |
| --- | --- | --- | --- |
| `layout.balance` | Optical weight left/right and top/bottom of the first viewport | Ngo, Teo & Byrne, *Modelling interface aesthetics*, Information Sciences 2003 — <https://doi.org/10.1016/S0020-0255(02)00404-8>: 14 computable measures (balance, equilibrium, symmetry, simplicity, density, regularity, order/complexity…). | The measure family is peer-reviewed; this implementation is an approximation and has no validated threshold. Asymmetric editorial layouts are intentional — never a finding alone. |
| `layout.coverage` | Share of the first viewport painted by a surface or content | Reinecke et al., CHI 2013 — <https://dl.acm.org/doi/10.1145/2470654.2481281>: visual complexity and colourfulness explained **48%** of aesthetic appeal ratings after 500ms; complexity reduced appeal. Ngo 2003 density (optimum ~50% for object areas). | Peer-reviewed concept; our grid-sampling value is a coarse proxy. Read with the screenshot. |
| `layout.simplicity` | Fewer alignment points and blocks → higher value | Ngo et al. 2003 simplicity/regularity (`3 / (nvap + nhap + n)`). | Peer-reviewed formula family; block extraction is approximate. |
| `layout.chromaticColors` | Number of distinct saturated colours in text and fills | Reinecke et al. CHI 2013 colourfulness model; Moshagen & Thielsch, VisAWI 2010 — <https://dl.acm.org/doi/10.1016/j.ijhcs.2010.05.006> (four validated facets: simplicity, diversity, colourfulness, craftsmanship). | Proxy, not a validated threshold. |

### Quality and perception background (context for why aesthetics matter)

| Source | What it shows | Level |
| --- | --- | --- |
| Kurosu & Kashimura, CHI 1995 — <https://dl.acm.org/doi/10.1145/223355.223680> | Beauty and apparent usability correlated **r = 0.59**. | Peer-reviewed |
| Tractinsky, Katz & Ikar, *What is beautiful is usable*, Interacting with Computers 2000 — <https://doi.org/10.1016/S0953-5438(00)00031-X> | Aesthetics–usability correlation r = 0.66 before use, 0.71 after; aesthetics affected post-use perceived usability. | Peer-reviewed |
| Lavie & Tractinsky, IJHCS 2004 — <https://dl.acm.org/doi/10.1016/j.ijhcs.2003.09.002> | Two dimensions: **classical** aesthetics (order, clarity) and **expressive** aesthetics (creativity, originality). A slop catalog mostly trains the classical eye; avoid deleting expressive design. | Peer-reviewed |
| Tuch et al., IJHCS 2012 — <https://dl.acm.org/doi/10.1016/j.ijhcs.2012.06.003> | Visual complexity and prototypicality shape first impressions — AI pages are hyper-prototypical, a different risk from irregularity. | Peer-reviewed |

---

## 4. Craft heuristics that are **not** proven laws

Keep these in the catalog because they are useful design conversation, but do not present them as measured facts:

- Letter-spacing thresholds (`> 0.05em`, `< −0.04em`, `< −0.03em`) and the rule about monospace labels.
- `smallBold` (weight ≥ 600 at ≤ 24px) and the "max 2 families" rule.
- The default-font list (Geist, Space Grotesk, Manrope, Plus Jakarta, Playfair…), including the Inter exemption: these are corpus/trend observations, not legibility measurements. To prove them, measure font prevalence in generated vs human pages.
- The AI-tell patterns in §1 (eyebrow caps, 0-prefixed ordinals, italic headline word, flat gradient, glow, pill, dot, 1px stroke share > 0.5, corner-button misalignment, hero background frequency). They are collected observations with indirect homogenization support.
- The exact score weights (`S`, `R`, `k`), the 0.5/0.3 cut-offs, the seal point rules, and design-point thresholds. They exist to be deterministic, not because a study produced those numbers.
- `spacing.shareOn4pxGrid < 0.6`, `strokes.share > 0.5`, `nearMissAlignment` 2–6px/3+ blocks, `sizePair` 1.5×, `radiusMismatch`/`nestedRadius` geometry, the hero `matches >= 3` rule, and the "3+ instances" thresholds. These are engineering conventions.

---

## 5. Security and agent design

| Source | What it shows | Level |
| --- | --- | --- |
| Greshake et al., *Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*, AISec 2023 — <https://dl.acm.org/doi/10.1145/3605764.3623985> | Indirect prompt injection through page content, including **hidden HTML comments**; demonstrated on Bing Chat sidebar and synthetic GPT-4 apps. Data and instructions are not separated by default. | Peer-reviewed |
| OWASP Top 10 for LLM Applications 2025, LLM01 Prompt Injection — <https://genai.owasp.org/llmrisk/llm01-prompt-injection/> | Prompt injection is the #1 LLM risk; no foolproof prevention. Mitigations: constrain behavior, validate output, least privilege, human approval for risky actions, **segregate untrusted content**, adversarial testing. | Industry guideline |
| Amershi et al., *Guidelines for Human-AI Interaction*, CHI 2019 — <https://dl.acm.org/doi/10.1145/3290605.3300233>; validation at scale, TOCHI 2023 — <https://dl.acm.org/doi/10.1145/3511605> | 18 validated guidelines (49 practitioners, 20 AI products; 16 factorial surveys showed positive UX effect). Maps to: make clear what the system can do (limits, "Not verified"), make clear why it did something (`Measured`, `Function`, `Why`), support efficient correction (comment/refuse), learn from behavior (`.slop/decisions.md`), scope when in doubt ("needs human direction"). | Peer-reviewed |
| Madaan et al., *Self-Refine*, NeurIPS 2023 — <https://arxiv.org/abs/2303.17651> | Iterative feedback + refinement improved outputs by ~20% absolute on average across 7 tasks. Supports a critique-then-refine pass. | Peer-reviewed |
| Dhuliawala et al., *Chain-of-Verification Reduces Hallucination in LLMs*, ACL Findings 2024 — <https://aclanthology.org/2024.findings-acl.212/> | Planning and answering verification questions before the final answer reduces hallucinated claims. Supports re-checking every finding against `signals.json` before writing `slop-report.md`. | Peer-reviewed |

---

## 6. How to validate this skill

1. **Detector fixtures (jitter):** start from clean pages and inject exactly one named pattern per variant (as UIClip's JitterWeb did), plus a clean control set and adversarial prompt-injection pages (comment, alt, aria-label, title, meta, hidden text). Measure recall and false positives per rule in `measure.mjs`.
2. **Expert truth with a reliable protocol:** 60–100 pages (landing + dashboard; AI first-gen, designer-refined, real web). Use ≥5 raters (Nielsen & Molich 1990) doing **pairwise** "which would you deliver to a client?" (UI-Bench) plus per-finding binary validity with a rubric tree (WebDevJudge); report Krippendorff's α.
3. **Calibrate `score.mjs`:** correlate `final` with pairwise expert preference (AUC / Kendall τ), test sensitivity to the S/R/k weights and 0.5/0.3 cut-offs, measure false positives on pages that get the seal, and check repeatability across runs/models (DesignPref α ≈ 0.25 and WebDevJudge single-answer consistency 50–65% warn against assuming stability).
4. **Outcome validity:** before/after applying the fixes, run usability/aesthetic instruments (SUS, VisAWI, AttrakDiff) and measure pairwise similarity between pages to check that slop fixes reduce homogenization without erasing identity. Publish negative results too.

---

## 7. Full reference list

- Arditi, A., & Cho, J. (2007). Letter case and text legibility in normal and low vision. *Vision Research*, 47(19), 2499–2505. <https://pubmed.ncbi.nlm.nih.gov/17675131/>
- Amershi, S., et al. (2019). Guidelines for Human-AI Interaction. *CHI 2019*. <https://dl.acm.org/doi/10.1145/3290605.3300233>
- Doshi, A. R., & Hauser, O. P. (2024). Generative AI enhances individual creativity but reduces the collective diversity of novel content. *Science Advances*, 10(28). <https://pmc.ncbi.nlm.nih.gov/articles/PMC11244532/>
- Dyson, M. C., & Haselgrove, M. (2001). The influence of reading speed and line length on the effectiveness of reading from screen. *IJHCS*, 54(4), 585–612. <https://dl.acm.org/doi/10.1006/ijhc.2001.0458>
- Dyson, M. C. (2004). How physical text layout affects reading from screen. *Behaviour & Information Technology*. <https://gwern.net/doc/design/typography/2004-dyson.pdf>
- Goree, S., Doosti, B., Crandall, D., & Su, N. M. (2021). Investigating the Homogenization of Web Design: A Mixed-Methods Approach. *CHI 2021*. <https://doi.org/10.1145/3411764.3445156>
- Greshake, K., et al. (2023). Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection. *AISec 2023*. <https://dl.acm.org/doi/10.1145/3605764.3623985>
- Guerino, G., et al. (2025). Can GPT-4o Evaluate Usability Like Human Experts? *INTERACT 2025*. <https://arxiv.org/abs/2506.16345>
- Guriță, A.-E., & Vatavu, R.-D. (2025). Good Accessibility, Handcuffed Creativity. *DIS 2025*. <https://dl.acm.org/doi/10.1145/3715336.3735691>
- Kurosu, M., & Kashimura, K. (1995). Apparent usability vs. inherent usability. *CHI EA 1995*. <https://dl.acm.org/doi/10.1145/223355.223680>
- Lavie, T., & Tractinsky, N. (2004). Assessing dimensions of perceived visual aesthetics of web sites. *IJHCS*, 60(3), 269–298. <https://dl.acm.org/doi/10.1016/j.ijhcs.2003.09.002>
- Li, C., et al. (2025). WebDevJudge: Evaluating (M)LLMs as Critiques for Web Development Quality. <https://arxiv.org/abs/2510.18560>
- Madaan, A., et al. (2023). Self-Refine: Iterative Refinement with Self-Feedback. *NeurIPS 2023*. <https://arxiv.org/abs/2303.17651>
- Mattes, C., et al. (2011). Acceptance and Speed of Animations in Business Software. *INTERACT 2011*. <https://dl.ifip.org/db/conf/interact/interact2011-4/MattesSHF11.pdf>
- Moshagen, M., & Thielsch, M. T. (2010). Facets of visual aesthetics. *IJHCS*, 68(10), 689–709. <https://dl.acm.org/doi/10.1016/j.ijhcs.2010.05.006>
- Nielsen, J., & Molich, R. (1990). Heuristic evaluation of user interfaces. *CHI 1990*. <https://dl.acm.org/doi/10.1145/97243.97281>
- Nielsen, J. (1992). Reliability of severity estimates for usability problems found by heuristic evaluation. *CHI 1992*. <https://dl.acm.org/doi/10.1145/1125021.1125117>
- Nielsen Norman Group (2020). Executing UX Animations: Duration and Motion Characteristics. <https://www.nngroup.com/articles/animation-duration/>
- Nielsen Norman Group (2025). Button States: Communicate Interaction. <https://www.nngroup.com/articles/button-states-communicate-interaction/>
- Ngo, D. C. L., Teo, L. S., & Byrne, J. G. (2003). Modelling interface aesthetics. *Information Sciences*, 152, 25–46. <https://doi.org/10.1016/S0020-0255(02)00404-8>
- OWASP Gen AI Security Project (2025). LLM01:2025 Prompt Injection. <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>
- Parhi, P., Karlson, A. K., & Bederson, B. B. (2006). Target size study for one-handed thumb use on small touchscreen devices. *MobileHCI 2006*. <https://dl.acm.org/doi/10.1145/1152215.1152260>
- Petrie, H., Kamollimsakul, S., & Power, C. (2013). Web accessibility for older adults: effects of line spacing and text justification. *ASSETS 2013*. <https://dl.acm.org/doi/10.1145/2513383.2513414>
- Reinecke, K., et al. (2013). Predicting users' first impressions of website aesthetics with a quantification of perceived visual complexity and colorfulness. *CHI 2013*. <https://dl.acm.org/doi/10.1145/2470654.2481281>
- Rello, L., Pielot, M., & Marcos, M.-C. (2016). Make It Big! The Effect of Font Size and Line Spacing on Online Readability. *CHI 2016*. <https://dl.acm.org/doi/10.1145/2858036.2858204>
- Shaikh, A. D., & Chaparro, B. S. (2005). The effects of line length on reading performance of online news articles. *Proceedings of the Human Factors and Ergonomics Society*, 49(5). <https://doi.org/10.1177/154193120504900514>
- Shin, D., et al. (2026). Interrogating Design Homogenization in Web Vibe Coding. <https://arxiv.org/abs/2603.13036>
- Si, C., et al. (2025). Design2Code: Benchmarking Multimodal Code Generation for Automated Front-End Engineering. *NAACL 2025*. <https://aclanthology.org/2025.naacl-long.199/>
- Tractinsky, N., Katz, A. S., & Ikar, D. (2000). What is beautiful is usable. *Interacting with Computers*, 13(2), 127–145. <https://doi.org/10.1016/S0953-5438(00)00031-X>
- Tuch, A. N., et al. (2012). The role of visual complexity and prototypicality regarding first impression of websites. *IJHCS*, 70(11), 794–811. <https://dl.acm.org/doi/10.1016/j.ijhcs.2012.06.003>
- UI-Bench (2025). <https://arxiv.org/abs/2508.20410>
- UIClip — Wu, J., et al. (2024). UIClip: A Data-driven Model for Assessing User Interface Design. *UIST 2024*. <https://dl.acm.org/doi/10.1145/3654777.3676408>
- Ulitin, K. (2023). Applying APCA and Huetone for Color Accessibility of User Interfaces. *HCII 2023 Posters*. <https://link.springer.com/chapter/10.1007/978-3-031-35992-7_53>
- Wagemans, J., et al. (2012). A century of Gestalt psychology in visual perception I. *Psychological Bulletin*, 138(6), 1172–1217. <https://doi.org/10.1037/a0029333>
- Wadinambiarachchi, S., et al. (2024). Homogenization Effects of LLMs on Human Creative Ideation. *C&C 2024*. <https://dl.acm.org/doi/10.1145/3635636.3656204>
- WebAIM (2025). The WebAIM Million. <https://webaim.org/projects/million/2025/>
- WebVR (2026). Benchmarking Multimodal LLMs for WebPage Recreation via Human-Aligned Visual Rubrics. <https://webvr-benchmark.github.io/assets/paper.pdf>
- W3C (2023). Web Content Accessibility Guidelines (WCAG) 2.2. <https://www.w3.org/TR/WCAG22/>
- Zheng, L., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. *NeurIPS 2023*. <https://arxiv.org/abs/2306.05685>
- *DesignPref: Capturing Personal Preferences in Visual Design Generation* (2025). <https://arxiv.org/abs/2511.20513>
- *The Effects of Generative AI on Design Fixation and Divergent Thinking* (2024). *CHI 2024*. <https://dl.acm.org/doi/10.1145/3613904.3642919>
- *Chain-of-Verification Reduces Hallucination in Large Language Models* (2024). *ACL Findings 2024*. <https://aclanthology.org/2024.findings-acl.212/>
