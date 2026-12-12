# Atelier · CV Builder

A single-file, privacy-first CV builder. Open `index.html` in any browser — no build step, no server, no account. Everything (CV, versions, job tracker, optional API key) stays in your browser's `localStorage` unless you export it.

> Renamed from `cvhelper (1).html` → `index.html` so it can be served as a site root and linked without URL-encoding.

## What it already did well (kept)

- **Import**: PDF (pdf.js via CDN), `.txt/.md/.json` backup, paste (EN/ES, any heading names), optional AI import (Gemini / Groq / OpenRouter free keys).
- **Smart parser**: section classification by meaning, date-range detection, header/contact extraction, merge vs. replace.
- **Edit**: sections (summary / experience / education / skills / languages / certs / projects / volunteer / awards / interests / references / custom), entries with role/org/location/dates/bullets, visibility toggles, reorder, quiz for first-timers.
- **Style**: 10 templates (Harvard, Ivy, Modern, ATS plain, Executive, Swiss, Minimal, Editorial, Compact, Nordic) with live thumbnails, 15 palettes + custom colour, font/size/line-spacing/margin, EN/ES section names, exact-PDF via browser print (keeps fonts/colours/spacing).
- **ATS scan**: format + content + keyword-match scores, missing-section/date/word-count/page checks, tap-to-add missing keywords.
- **AI assistant**: rewrite summary, strengthen bullets, suggest skills, tailor to job, cover letter, interview prep, free chat — all with Apply-before-it-changes-anything and anti-hallucination prompts.
- **Offline tools** (no key): summary polisher, bullet rewording, skill finder, keyword overlap, cover-letter draft, quality audit.
- **Backup**: editable `.json` (format `Atelier CV backup`, v2) + autosave.

## Improvements implemented in this branch

| Area | What was added | Why it helps |
|---|---|---|
| **Undo / Redo** | History stack (60 snapshots), toolbar buttons, `Ctrl+Z` / `Ctrl+Shift+Z` / `Ctrl+Y`, `Ctrl+S` = Save PDF | Mistakes are no longer fatal; encourages experimenting with AI suggestions. |
| **Versions & applications** | Save named snapshots per job, restore / delete, stored locally | Tailoring per offer without losing the generic CV. |
| **Job tracker (new “Jobs” tab)** | Company, role, applied date, deadline, status (Applied → Offer), saved job description, notes; “Use as job description” jumps to ATS scan | The missing link between “build a CV” and “get hired”: follow-ups and deadlines in one place. |
| **Cover-letter mode** | ✉ toggle switches the paper to a printable cover letter (company, role, date, your contact); editable in Edit; offline draft can feed it | One tool for the whole application, one PDF flow. |
| **Exports** | Download `.txt` (ATS-safe plain text), copy plain text, download styled `.html`, copy JSON — in Style tab | ATS copy-paste, email/web use, and interoperability beyond print-to-PDF. |
| **Demo data** | “Load example CV” in Start | Try every feature in 10 seconds without your own data; also a parser test fixture. |
| **Photo** | Optional circular photo in the header (upload, show/hide, remove) | Some markets/roles expect it; off by default for ATS templates. |
| **Clickable contacts** | Email → `mailto:`, web → `https://` in the preview | Recruiters can click straight from the PDF/preview. |
| **Preview zoom** | − / % / + / Fit controls | Inspect dense templates on small screens. |
| **Paper size** | A4 or Letter for print | US/Canada users no longer get scaled pages. |
| **Dark editor** | 🌙 toggle (preview paper stays white), persisted | Late-night editing without glare. |
| **Richer ATS checks** | Cliché/buzzword detector (“team player”, “synergy”…), first-person bullets, action-verb coverage %, career-gap hint | Turns the scan from structure-only into writing coaching. |
| **DOCX import** | `.docx` via mammoth.js (CDN, like pdf.js) | Word is still the most common CV format. |
| **Duplicate** | Duplicate any section or entry | Clone a role to adapt it per job instead of retyping. |
| **Skills library** | Tap-to-add chips in Start | Faster than typing; still gated by “only if true for you”. |
| **More languages** | Section names now EN/ES/PT/FR/DE | Wider audience; parser still detects EN/ES input. |
| **Autosave indicator** | “Saved HH:MM:SS” in the toolbar | Trust that work is not lost. |
| **Clear all data** | One button wipes CV, versions, jobs, key | Privacy / shared-computer safety. |
| **Bug fix** | `#aiout` element was missing (AI advice in ATS tab would throw) | — |
| **Motion & hover** | Buttons lift + shine sweep + ripple, nav underline grows, inputs glow on focus, cards/templates/chips lift on hover, pane/card/chat entrance cascades, ATS bar + score animate in, toast slides up, custom range thumbs, styled scrollbars — all disabled under `prefers-reduced-motion` and in print | Feedback on every interaction without slowing typing or breaking PDF export. |
| **A11y / UX** | `spellcheck` on generated textareas, aria-labels on icon buttons, sticky toolbar + stacked layout on mobile | Keyboard, screen-reader and phone users. |

## Suggested next improvements (roadmap, by impact)

### 1. Help the user get hired, not just formatted — *highest value*
- **Application pipeline view**: Kanban (Applied → Screening → Interview → Offer) with drag-and-drop, follow-up reminders (e.g. “no reply in 14 days”), and per-application CV version linked to the job row.
- **Tailor diff view**: when AI suggests edits, show old → new side-by-side with per-line Apply/Reject instead of all-or-nothing.
- **Score history**: chart ATS score over time (you already compute it) so users see progress.
- **Interview prep saved**: persist AI interview Q&A per job in the Jobs tab; add a “practice” mode that hides the answer outline.
- **Salary / offer notes** and a simple “thank-you email” generator after interviews.

### 2. ATS & content quality
- **Simulated ATS parse**: extract the plain text exactly as a scanner would (single column, reading order) and show what it sees; flag tables/images/headers-footers.
- **Per-entry metrics coach**: highlight bullets without numbers *in that entry* and suggest where a real metric could go (never invent one).
- **Date intelligence**: duration per entry (“2 yrs 3 mos”), overlap/gap timeline graphic, “Present” quick button, and consistent date-format normaliser (all `MMM YYYY`).
- **Readability**: Flesch-style score, passive-voice and filler-word counts, summary keyword overlap with the *target role title*.
- **Spell/grammar**: at minimum surface the browser spellcheck squiggles (done for generated fields); longer term, an offline dictionary for EN/ES.

### 3. Import / export fidelity
- **DOCX export** (real `.docx`, not HTML renamed) via a small writer or `docx` library — recruiters still ask for Word.
- **PDF text-layer check** after export: re-extract text from the saved PDF and confirm name/email survive.
- **LinkedIn export**: one-click copy of headline + About + experience in LinkedIn's field order.
- **QR code** for LinkedIn/portfolio in the header (generated locally, no API).
- **Multiple paper sizes / orientations** and a “2-page” warning with per-section overflow hints.

### 4. Editing power
- **Drag-and-drop** section/entry reorder (currently ↑/↓ only) and drag bullets.
- **Skills with proficiency** (Beginner → Expert dots) and **languages with CEFR levels** as structured fields instead of free text — better ATS parsing and prettier rendering.
- **Find & replace** across the CV, bulk bullet cleanup (trim, capitalise, strip trailing periods consistently).
- **Comments / notes per section** (private, not printed) for “fix before submitting to X”.

### 5. AI, done responsibly
- **Provider presets with model picker** populated from the live model list (you already fetch it on connect — surface it as a dropdown).
- **Streaming responses** and cancel button for long generations.
- **Prompt library**: saved custom prompts (“Rewrite for a career change”, “Make it ATS-safe for Workday”) — your `assist()` kinds are a natural base.
- **Cost/privacy notice per provider** and a “send only the summary + job” minimisation option.

### 6. Structure & maintainability (repo health)
- **Split the single file** into `index.html` + `app.js` + `style.css` (or keep single-file as a build artefact) — 95 KB in one file is hard to review, test, or PR.
- **Tests**: parser fixtures (EN/ES samples, messy real-world CVs), `jobTerms`/`hasT` unit tests, and a smoke test that the page renders with empty + demo data. No test runner exists today.
- **Lint/format** (e.g. Prettier + ESLint) and a GitHub Action that checks JS syntax on push.
- **Versioned backup schema** with migration: v2 → v3 when fields like `photo`/`cover` were added; today old backups load by accident of `Object.assign`, not by design.
- **README + LICENSE + screenshots/GIF** in the repo root; a `CONTRIBUTING` note if you want PRs.
- **PWA**: `manifest.json` + offline cache so the builder works fully offline after first load (CDN pdf.js/mammoth would need vendoring or graceful fallback).

### 7. Accessibility & i18n
- Full UI translation (EN/ES at least) — today only *section names* switch language.
- Focus management for tab switches, `aria-live` for toast/score changes, contrast check for the lightest palettes on white.
- Keyboard shortcuts dialog (`?`) listing Ctrl+Z/S, tab navigation, etc.

## Run it

```bash
python3 -m http.server 8000 --bind 0.0.0.0
# open http://localhost:8000/index.html
```

Or just open `index.html` as a file. Note: sandboxed previews block calls to AI providers — open from your own host/file for AI features; everything else works offline except the CDN readers (pdf.js, mammoth) which load on first PDF/DOCX import.

## Privacy

No analytics, no server, no accounts. Data lives in `localStorage` (`atelier`, `atelier-versions`, `atelier-jobs`, optional `atelier-key`). Use **Backup** to move between devices and **Clear all data** to wipe a shared machine.
