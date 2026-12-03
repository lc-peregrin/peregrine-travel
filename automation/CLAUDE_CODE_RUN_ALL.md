# Claude Code — run all (2026-07-24, rev 2)

Do these in order. Work in `/site`, read `site/CLAUDE.md` first. Run `npm test` after each task,
commit each task separately, push `main`, and update `STATE.md` at the end. If a task is blocked,
do the others and report which was skipped and why.

## 1. Privacy page  (READY — do now)
Follow `automation/CLAUDE_CODE_HANDOFF_2026-07-24_DESIGN_AND_PRIVACY.md` → TASK A.
Add a `/privacy` route serving the text in `automation/PRIVACY_POLICY_FINAL.md`, styled in the site
design system, with a "Privacy Policy" footer link on every page. Localise chrome en/es/ru/hi; body
English is fine. Commit + push.

## 2. Ticket conversion + commission  (BUILD BEHIND FLAG)
Follow `automation/CLAUDE_CODE_HANDOFF_2026-07-24_TICKET_CONVERSION_COMMISSION.md` in full.
Build behind `ENABLE_TICKET_CONVERSION=false` — do NOT enable in production. Commit + push flag off.

## 3. Design polish  (BUILD FROM THE BRIEF — no export file needed)
Follow `automation/CLAUDE_CODE_HANDOFF_2026-07-24_DESIGN_AND_PRIVACY.md` → TASK B.
Build the five conversion sections' styling DIRECTLY from that handoff + the live CSS tokens/webfonts
already in `site/public/index.html`. The `.dc.html` export is NOT required — if
`design-exports/Peregrin Conversion Sections.dc.html` happens to be present, use it as an exact-CSS
reference; if not, implement from the brief. Do NOT skip this task for lack of the export.
Key points (from the design pass): sections 1–3 reuse live class names/copy/`data-i18n` keys →
CSS-only + one icon element per persona and per pillar card; fill the missing `.section-h` /
`.section-sub` CSS; section 3 as icon-left rows (distinct from the persona grid) keeping the gold
disclosure ribbon; section 4 a sample modal opening from the existing "See a sample reservation"
links with a diagonal low-opacity SAMPLE watermark over a placeholder document; section 5
testimonials PLACEHOLDER only (no invented quotes/ratings). No new brand colours; nothing resembling
a government seal; do not touch the search tool, checkout, PDF, or pricing. Commit + push.

## Notes
- Do NOT wire the full Terms & Conditions / Privacy *drafts* (entity placeholders + need legal review).
  Only the finalised interim Privacy in task 1.

## 4. Blog (beautiful, SEO-first)  (HIGH-VALUE — the traffic engine)
Follow `automation/CLAUDE_CODE_HANDOFF_2026-07-24_BLOG.md` in full. Build `/blog` (index) and
`/blog/:slug` (article) rendering the markdown files already in `site/content/blog/` (Thailand +
Bali launch articles present). Beautiful typography-forward design on the existing tokens/fonts,
full SEO (canonical, OG/Twitter, JSON-LD Article+BreadcrumbList, sitemap, robots), footer/nav link.
Tests for 200 + title + canonical. Commit + push; update STATE.md.

## 5. Embassy section expansion + country flags
Follow `automation/CLAUDE_CODE_HANDOFF_2026-07-24_EMBASSY_FLAGS.md`. Use ONLY the verified quotes in
`automation/EMBASSY_QUOTES_VERIFIED.md`. Add flags next to each country. Extends the Task 3 embassy
section; no Claude Design needed. Commit + push; update STATE.md.

## Reminder for Task 4 (blog)
Blog copy + articles follow `WRITING_STYLE.md` (no em dashes, human voice) and posts need photos (hero
+ inline, with alt text). The current `content/blog/*.md` bodies are drafts being rewritten by Cowork.

## 6. Voice + em-dash cleanup (do after 5)
Cowork has rewritten the blog articles in the required voice (WRITING_STYLE.md, zero em dashes):
`content/blog/proof-of-onward-travel-thailand.md` and `content/blog/flight-reservation-schengen-visa.md`
(new, publish it). COMMIT and push these. Then do a careful site-wide em-dash scrub of ALL
customer-facing copy that violates WRITING_STYLE.md: `public/index.html` currently has ~194 em dashes
and `server.js` ~60 (hero, pillars, embassy section, footer, blog chrome, i18n dictionaries en/es/ru/hi,
PDF fine print). Replace each em dash in VISIBLE / i18n copy with commas, full stops, parentheses or
colons so it reads naturally. DO NOT change code logic, CSS, class names, or non-copy strings, and do
not blindly find-replace, read each in context. Keep meaning intact. Run npm test, commit, push,
update STATE.md.
NOTE: `content/blog/proof-of-onward-travel-bali-indonesia.md` still has the old dashy voice; Cowork is
rewriting it, do not publish-block on it, expect an updated file.
