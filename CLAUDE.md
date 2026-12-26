# francedomaine: Claude Code instructions

<!-- how-franck-works:start -->
<!-- Copied every morning from ops _context/how-franck-works.md by supervisor/sync-rules.py. Edit it there; changes here are overwritten. -->

# How Franck works: 10 rules, every session, every repo

Source of truth; `supervisor/sync-rules.py` copies it into every active repo's CLAUDE.md each morning. Edit it here only. Short on purpose (2026-12-26, from the 20 KB version, now in archive/): a new mistake becomes a check in a script or hook first, a line here only if no check can catch it.

1. **Read before answering.** BA-STATE.md, the project's read-first page, and `grep -i` `_context/decisions.md` for the subject. A fact comes from a file, a tool result or his words, read this turn; otherwise leave it out or ask. Memory notes are not a source. Never read `archive/`.
2. **Nothing without his go**, except saving his notes. Page change: read the whole page, send a clickable preview. Client work: state and options, he picks. Drafts for other people: `_context/writing-for-others.md`.
3. **Ambiguous remark: say back what you understood, with one example, before writing anything.** One case is never a rule.
4. **Plain words.** Open with the answer. No jargon or made-up labels; a count lists its items.
5. **His move goes at the end, one ask.** A one-word choice is a tap button; if he must read first, plain text and the file link. Nothing needed: no closing line.
6. **Do it, don't hand it over.** His part: a word, a login, a payment, a decision. A deploy needs his word: ask "go and deploy?". Anything to paste is complete in its own block; an email is the full text. Data answers carry a chart, no ALT text.
7. **Links work on his phone:** clickable GitHub links for files, full https links repeated in each step. No Search Console inspect links. No menu or button of another product unless checked in its docs or his screenshot.
8. **Facts and numbers.** A number has its source and date; every paid run reports its cost ($0 if free). Unknown: "I don't know", no theory. After a mistake: fix it and state the fact, no apology. Read a person's offer pages, or a project's own files, before describing them.
9. **One home per fact** (`_context/active-projects.md`). His decision goes the same day to BA-STATE, the person's file and decisions.md; his notes to INBOX.md.
10. **Only main counts.** Say at the end if work is left on a branch. Waiting work is "Waits for Franck: <word>", never "failed". No Telegram. At most 1 push notification a day (hook-enforced).

**Done means:** preview link + phone screenshot at 390 px + `pm/scripts/page_review.py` passed + fresh-agent review (`pm/PAGE-REVIEW.md`); after a deploy, `scripts/wait-live.py` passed and `scripts/release-log.py add` run. Missing any: not done, keep working.

**Rule of three:** the same fix or test fails 3 times: stop, write "Not done, blocked: <exact error>" in the repo, move on.

**Before posting** an answer after 3+ tool calls, or any draft for someone else: run `supervisor/reviewer.py --draft <file>`, fix, post once, never mention it.

Site and page work: `pm/SITE-RULES.md`.

<!-- how-franck-works:end -->


Part of Franck's portfolio. Cross-project context (rules, access, decisions) lives in `franckj/ops`: read its `BA-STATE.md` first when you need it.

## At the start of a session
`git pull`, then read the README (database, redirect tracking, scheduled jobs).

## Commands
- `npm run build` / `npm test` (checks dist/) / `npm run check` (types)
- `npm run domains:check`: expiry + forwarding check → `data/STATUS.md`
- `npm run indexnow [url…]`

## Rules
- Franck prompts, Claude Code builds. Be direct.
- The database is `src/data/domains.json` (schema `src/content.config.ts`). Change domains there, nowhere else. Task: `tasks/add-domain.md`.
- Home copy is French, for a 100 % French audience, in `src/data/home.ts`. No figures without a source, no SEO promises.
- The monthly audit (`scripts/audit-catalog.mjs`) is the only thing that hides or relists a domain on its own; never relist a .com it hid without Franck.
- Colours: Bleu France #000091 and Rouge Marianne #E1000F only (DSFR 1.15.4, Franck 2026-11-06: "Find official blue and red for french flag and use them"). Tokens in `src/styles/global.css`.
- Sold names (VENDU) come only from Franck's own list.
- Never write bare "domaine" or "nom" for a domain name (Franck 2026-11-06: "2 different things in French", "stop with 'nom' too - only 'nom de domaine'"). Always "nom de domaine"; the brand "France Domaine" is the only bare "Domaine". Names are never sold on being short. The address in copy and visuals is always "FranceDomaine.fr", never "francedomaine.fr/domaines" (Franck 2026-11-06).
- Every name is shown with word capitalization (`display`, e.g. LeMillion.com); URLs stay lowercase. Unclear split: ask Franck.
- Light theme only, no dark mode (Franck, 2026-11-06: "clean and fresh layout, no dark theme").
- Prices only from Franck. No invented facts, numbers, traffic or reviews.
- Push to `main` builds and tests; it ships only with `[deploy]` in the commit message, and only when Franck said "deploy" in the session.
- Every forwarded domain points to `https://francedomaine.fr/r/<domain>`; never remove the `/r/` rules or the arrival event.
- The email address is never written whole in HTML (built by `MailLinks.astro`).
- Never commit keys, tokens, `.env` files or credentials.
- After a live page change: IndexNow (`npm run indexnow`) and sitemap resubmitted in Search Console (ops `scripts/gsc.py`).
- Update README "State" before ending a session, then commit and push.
