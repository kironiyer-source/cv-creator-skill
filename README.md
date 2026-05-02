# cv-creator-skill

A Claude Code skill that produces tailored, defensible CVs through an eight-phase workflow. The design principle is interview accountability, not ATS optimization: every bullet must survive direct questioning before it reaches the page.

---

## The problem with generic CV tools

Most CV tools optimize for looking good. They suggest stronger action verbs, fill in keywords from the job description, and produce documents that perform well in automated screening. What they don't do is ask whether the resulting bullet can be defended in the interview that follows.

"Drove cross-functional alignment to deliver strategic outcomes" clears an ATS filter. It does not survive a follow-up question. This skill is built around the opposite posture: skeptical by default, evidence-first, willing to leave gaps rather than fill them with framing that collapses under scrutiny.

---

## How it works — the eight-phase architecture

| Phase | What it does |
|---|---|
| **Phase -1: Initialization** | Runs once. Walks the user through four configuration questions that set up contingency axis defaults. Writes answers to `CV_CONTEXT_TEMPLATE.md`. Sentinel-gated — skipped on all subsequent runs. |
| **Phase 0: Input validation** | Hard block. Requires a current CV, a job description, and a referral status answer before any work begins. No inputs, no progress. |
| **Phase 0b: Interview mode** | Fallback when no CV is available. Structured interview against the JD — collects enough experience data to write the CV from scratch. Produces a confirmed summary that serves as the working draft. |
| **Phase 1: Information gathering** | Reads all provided materials, runs the four contingency axes, researches the target company (web search, one pass only), and surfaces missing CV information through targeted questions. |
| **Phase 2: Strategic framing** | Maps JD requirements to user experience, determines which experiences lead in each role section, identifies gaps. Writes gap findings to a temp file for Phase 7. Silent — no user interaction. |
| **Phase 3: Content generation** | Generates all CV content using Phase 2 decisions. Silent — no user prompts. XYZ framework throughout. |
| **Phase 4: Validation + audit gate** | Presents positioning summary for approval. Runs every bullet through the audit gate before anything proceeds to LaTeX. |
| **Phase 5: LaTeX generation** | Compiles the approved content into a `.tex` file using the template. One page, non-negotiable. |
| **Phase 6: Visual refinement** | Compiles, checks page count, checks spacing and typography, iterates until all checks pass. |
| **Phase 7: Final delivery** | Saves the PDF and `.tex` source. Produces a research summary with company intelligence and honest gap assessment. Cleans up temp files. |

---

## The four contingency axes

A single CV template applied universally is weaker than dynamic framing driven by four questions about the target role and company. These axes are set during initialization and re-checked before writing every section.

**Axis 1 — Domain Relevance:** Does the target company operate in the same domain as the user's professional background? When active: surface domain expertise as a credibility signal across all sections. When inactive: reframe domain experience as transferable behaviors and minimize industry specifics.

**Axis 2 — Technical Depth:** Does the JD emphasize data, analytics, or technical operations? Three-position dial — high, medium, low — that controls how prominently technical work surfaces and whether it leads or supports the narrative.

**Axis 3 — Company Stage:** Early-stage or scaled operator? Early-stage framing leads with builder instinct, initiative, and ambiguity tolerance. Scaled framing leads with process design, operational rigor, and cross-functional coordination. Default to early-stage when stage is ambiguous.

**Axis 4 — Function Alignment:** Does the JD match the user's declared target function? When active: audit every bullet for latent behaviors that map to the target function. Elevate and reorder them — they take priority over other activity descriptions.

Axes 2 and 4 frequently activate together. When both are active, technical framing serves as evidence of the target function's analytical capability — not as a standalone technical claim.

---

## The audit gate

Every bullet enters the audit gate before proceeding to LaTeX — regardless of XYZ score. The gate asks one binary question: can this bullet be defended under interview questioning with specifics?

If yes, it proceeds. If the gate cannot resolve a credibility gap from existing context, the user is asked once for the specific outcome or decision. The answer is evaluated against a three-level rubric:

- **Strong** (specific outcome, attributable to the user, at least one concrete indicator) — include
- **Weak** (activity described, outcome vague or shared, no defendable indicator) — flagged with a direct note: "This describes activity without attributable outcome. Provide a specific indicator or omit — a vague bullet costs more credibility than a gap."
- **Empty** (no outcome beyond "I did the thing") — omitted, no softening

Default posture: omit unless evidence clears the bar. Aspirational or forward-leaning framing is excluded without exception.

---

## The LaTeX output rationale

Word processors drift. Margins shift, fonts substitute, spacing compresses inconsistently. A `.tex` source compiled with `xelatex` produces exactly what was specified — no drift across machines or software versions. One-page discipline is enforced at the source level: if content overflows, the build process catches it and the skill adjusts spacing before the PDF is considered done.

The template uses a clean sans-serif font, navy blue section headers, and tight but readable spacing. The resulting PDF looks like something produced by someone with design judgment, not by a CV generator.

---

## How to adapt it for your own use

1. Clone this repo
2. Copy `reference/CV_CONTEXT_TEMPLATE.md` to your working directory
3. Run the skill in Claude Code — Phase -1 will walk you through initialization automatically
4. Provide your CV and a job description when prompted
5. The skill handles the rest

See `reference/CV_CONTEXT_TEMPLATE.md` for the full structure of the context file you'll need to maintain as your career evolves.

---

## Repository structure

```
cv-creator/
├── README.md                              ← this file
├── SKILL.md                               ← the skill — install to ~/.claude/skills/
└── reference/
    ├── CV_CONTEXT_TEMPLATE.md             ← fill this in before first run
    ├── CONTENT_GUIDELINES_TEMPLATE.md     ← XYZ framework and bullet examples
    └── template.tex                       ← LaTeX skeleton
```

Install the skill by copying `SKILL.md` to `~/.claude/skills/cv-creator/SKILL.md`.
