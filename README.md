# Lingua: localization workspace with a translation agent (prototype)

Lingua is a multi-screen B2B localization product prototype. An English file goes in. The agent splits it into segments, reuses exact translation-memory matches, drafts the rest with glossary terms and similar memory entries in the prompt, runs five rule-based checks, revises once when a check fails, and auto-confirms only what passes. Everything else goes to a review queue. Every edit a reviewer approves is written back to translation memory, so the next file reuses it with no model call.

Prototype by Harshad M.

## Run it

Open `index.html` in a desktop browser. It is one self-contained file: no build step to run it, no network calls, no CDN, no external fonts (system font stack). State is kept in the browser's local storage. **Settings → Reset demo workspace** restores the sample data.

Use Chrome, Edge, Safari or Firefox at 1280 px wide or more. Tablet widths work, with a collapsed sidebar and the editor panel stacked below the segments.

## Screens

| Screen | What you can do |
|---|---|
| Projects | Status tabs with counts (All, Not started, In review, Completed), search, language filter, progress, words, segments to review, due date, owner. Row menu: open, open in editor, translate, delete (with undo). **New project** opens a modal: name, due date, target languages, a sample file or pasted text, and a translation profile. **Create and translate** runs the agent with a staged progress view. |
| Project overview | Agent run summary. Files × languages, each with workflow stages (AI translation → Review → Done), progress, review and QA counts, and **Open in editor**. Activity tab with reviewer actions. |
| Editor | Numbered segments, source on the left (glossary terms underlined, placeholders tagged), editable target on the right, an origin badge (TM 100%, AI draft, Revised, Edited) and a confirm tick with a status flag. Filters: All, Needs review, QA issues, Confirmed. Search. Language switcher. Download as TSV. **Ctrl/Cmd+Enter** confirms and moves to the next open segment; **Alt+↑/↓** moves. Right panel tabs: **Agent** (decision plus a timeline: segmented, retrieved, routed and why, drafted with token/cost/latency estimate and the exact prompt, checked, revised, re-checked, decision, human steps), **Suggestions** (live TM matches with %, agent draft and revision, concordance search), **Glossary** (terms, approved and forbidden forms, used/missing), **QA** (five checks with one-click fixes for placeholders, numbers and forbidden terms; confirm-with-issues), **History** (every version with restore). |
| Review queue | Segments the agent did not confirm, grouped by project file and language, with the reason (QA issue, legal sign-off, no translation, edited). Approve, Edit (live checks while typing) and Reject. Approval writes to translation memory and offers Undo and a link to the new entry. |
| Translation memory | Per language pair: search, origin filter, add, edit, delete (with undo). Reviewer approvals show their source project. |
| Glossaries | Per language pair: term, approved variants, forbidden forms, note, number of segments that use it. Add, edit, delete. Edits re-run the checks on open segments. |
| Quality | First-draft and current pass rates, auto-confirm rate, check test suite, pass rate by check (chart), drift across four synthetic batches (chart, labelled *Synthetic*), routing outcomes, and all check test cases. |
| Usage & cost | Three translation profiles compared on the same files: calls (large/small), revisions, memory reuse, tokens, cost, cost per 10,000 segments, latency in parallel and one call at a time, segments sent to people. Scope: whole workspace or one file. Memory at import vs memory today (including approvals). Editable assumptions in a side drawer. Make any profile the workspace default. |
| Settings | Workspace name, default profile, languages, model provider note (demo workspace, no live model), reset, about. |

## What is real and what is precomputed

**Precomputed (stored text):** the Spanish and German drafts, plus one revision where one exists, for the 31 sample sentences. Some drafts are wrong on purpose (a forbidden term, a translated placeholder, a dropped or transposed number, untranslated text, a label that is too long) so the checks have something to catch. **No model is called.** A sentence with no stored draft, for example in pasted text, gets no draft and is routed to a translator instead of being faked.

**Real code, running in the page:**
- Segmenting (paragraph and sentence rules).
- Glossary matching (longest term first, plural-tolerant) and translation-memory matching (word-level edit similarity, 70% minimum; exact matches are reused).
- Five checks: glossary compliance including forbidden forms, numbers (locale-aware separators), placeholders and tags, length limit (stricter for UI labels), not left untranslated. They run on every keystroke in the editor and the review queue.
- Routing per profile, the single revision loop, the legal-wording sign-off rule.
- Prompt assembly. The exact prompt is shown in the Agent tab, and its length drives the token estimate.
- Confirm, approve, reject, edit, restore and undo, and translation-memory write-back. A later run reuses approved text: approve the German "Save and close" in the review queue, then translate *Fieldnote iOS 4.3 strings* and that segment arrives as TM 100%.
- Quality metrics, the 22 check and segmenter test cases, and the drift computation. The drift batches themselves are synthetic.
- Cost and latency estimates. Prices and speeds are placeholder assumptions, not a provider's price list.

Agent auto-confirmed segments are **not** written to translation memory. Only text a person confirmed or approved, with all checks passing, goes in, so memory stays human-verified.

## Files

- `index.html`: the app (built output, self-contained).
- `src/`: source parts. `data.js` holds the sample content and stored drafts. `engine.js` holds segmenting, retrieval, checks, pipeline, estimates and evals (carried over from v1). `core.js` holds state, the job model and write-back. The `views_*.js` and `view_editor.js` files are the screens, `events.js` wires events, and `styles.css` is the design system. Rebuild with `node build.mjs`.
- `tests/flow.mjs`: end-to-end test in headless Chrome (58 checks across every screen, modal, filter, edit, confirm, review approval, memory write-back and undo; it also fails on any console error). `tests/shots.mjs [width] [dir]`: screenshots. `tests/cdp.mjs`: a small DevTools-protocol driver with no dependencies.
- `screens/`: screenshots of every screen at 1440 px.
- `application_text.md`, `DESIGN_NOTES.md`.
