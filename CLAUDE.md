# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this repository is

This is **not a software project** — there is no source code, build system, package
manifest, test suite, or CI pipeline. The repository is the deliverable for a digital
product: a downloadable PDF "ad kit" sold to ecommerce sellers and content creators.

Repo contents (as of this writing):

- `README.md` — one-paragraph product description shown on the repo's landing page.
- `AI_UGC_Ad_Kit_ALL_IN_ONE_PHONE_FRIENDLY.pdf` — the product itself: a 72-page,
  phone-readable PDF of copy-paste UGC ad content.

There is nothing to install, build, lint, or run. Do not go looking for a `package.json`,
source tree, or test runner — none exists, and none should be added unless the user
explicitly asks to turn this into a different kind of project.

## Contents of the PDF

The PDF is a swipe-file / template pack for short-form video ads (TikTok, TikTok Shop,
Instagram Reels, YouTube Shorts, Shopify product video). It is organized as:

1. **Quick Start** — the "5-Part UGC Ad Formula" (Hook → Problem → Demonstration →
   Trust → CTA) and instructions for using the kit (pick a product, choose 10 hooks,
   film 10 videos, track results, iterate weekly).
2. **100 Hook Bank** — numbered opening lines, built from a small set of hook
   templates repeated/varied across the list.
3. **120 UGC Script Templates** — scripts grouped by format (Comparison, Listicle,
   Testimonial Style, Myth Busting, Problem/Solution), each with Hook / Scene
   directions / Voiceover / Trust beat / CTA.
4. **50 Caption Templates** — short captions with hashtag sets (e.g.
   `#TikTokShop #ProductReview`).
5. **30 AI Prompts** — reusable prompts (e.g. "Create 20 TikTok hooks for [PRODUCT]
   that target [AUDIENCE]...") meant to be pasted into an AI chat tool by the buyer.
6. **30-Day Content Calendar** — a day-by-day table of angle / hook / direction / CTA
   / metric to track.
7. **Creator Outreach Templates** — DM scripts for recruiting UGC creators
   (free product offer, paid pitch, affiliate pitch, usage-rights follow-up).

Note: the PDF's page sequence repeats itself (the hook bank, script templates, and
prompt pack each appear twice, roughly pages 2–37 and again pages 38–72). This is an
existing property of the source file — flag it to the user rather than "fixing" it
silently if asked to edit the PDF, since it may be intentional (e.g. duplicate spreads
for a specific reader/printer layout).

## Working in this repo

Because there is no code, most "development" requests here will be one of:

- **Editing `README.md`** — treat it as marketing copy for the repo/product listing.
  Keep it short (it's currently a single paragraph) unless asked to expand it.
- **Regenerating or editing the PDF's content** — the PDF is a binary artifact, not
  source-controlled as editable text. There is no source (e.g. Markdown, InDesign, or
  HTML) checked into the repo that generates it. If asked to change the PDF's content:
  - First check whether the user has a source file elsewhere; do not assume one exists.
  - If generating a new PDF from scratch, prefer producing clean HTML/Markdown first
    and confirm with the user how they want it converted (e.g. via the Adobe
    `create_visual_design_express_skill` tools available in this environment, or a
    simple HTML→PDF pipeline) rather than guessing a design tool.
  - Preserve the kit's existing structure and voice (plain, non-hype, direct-response
    marketing copy; short sentences; bracketed placeholders like `[PRODUCT]`,
    `[AUDIENCE]`, `[YOUR PRODUCT]` for buyer customization) unless told otherwise.
- **Extracting/reading PDF text for analysis** — `pdftotext`/`poppler-utils` may not be
  preinstalled in this environment; if unavailable, use a Python PDF library (e.g.
  `pymupdf`/`fitz`, installed via `pip3 install pymupdf`) rather than `pypdf`, which has
  had a broken `cffi`/`cryptography` dependency chain in this environment.

## Conventions

- No linting or testing conventions apply — there's no code to lint or test.
- Commit messages should describe content/asset changes plainly (e.g. "Update README
  product description", "Fix duplicated pages in ad kit PDF") rather than
  software-style changelog entries.
- Don't introduce a build system, dependency manifest, or scaffolding (e.g. npm,
  Python packaging, CI config) unless the user explicitly asks to evolve this from a
  content repo into a software project.
