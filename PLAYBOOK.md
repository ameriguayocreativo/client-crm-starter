# CRM Build Playbook

Work through the phases **in order**. Each phase has:
- **Goal:** what exists when it's done
- **You do:** things only a person can do (accounts, approvals, real data)
- **Prompt:** paste it into Claude Code
- **Done when:** how to check it before you commit

Phases marked *(optional)* can be skipped. The table at the end lists what to leave out when you skip one.

**Required in every build:** Claude Code, GitHub and Cloudflare (Workers, D1 database, R2 file storage,
Access login, DNS), plus the security and backup steps.
**Optional modules:** Email (Postmark), QuickBooks Online, Notion, and the extras in Phase 10.

---

## Phase 0: Discovery (no code)

**Goal:** a filled-in `CLAUDE.md` that describes this client's CRM.

**You do:** meet with the client and answer these questions.
1. **Who uses it?** Staff only, or staff plus a portal for donors, clients or members?
2. **Staff roles:** for example admin, bookkeeper and staff. Write down what each role can see and change.
3. **Records:** which do they need? Choose from people, organizations, relationships, tasks, pipelines or journeys,
   projects and documents. Which fields do they track today?
4. **Where does money data live?** In QuickBooks, another accounting system, or nowhere yet?
   - **If it's in an accounting system,** the CRM only reads from it. It never writes.
   - **If nowhere,** the CRM records payments itself, so it needs an entry screen, edit locks and an audit log.
5. **Legal outputs:** for example U.S. nonprofit year-end giving statements, or privacy rules such as GDPR.
6. **Words and tone:** which words to always use, which never to use, and which languages to support.
   Adding a language on day one is cheap; adding it later is expensive.
7. **Web address:** for example `app.client.org` for the portal and `app.client.org/admin` for staff.
8. **Where is the data now?** Spreadsheets, Notion, an old CRM or a phone's contacts? Get a sample export.
9. **Who approves going live?** One named person.

Then copy `CLAUDE.template.md` to `CLAUDE.md` and fill in every `[bracket]`.

**Prompt:**
```
Read CLAUDE.md. Point out anything unclear, contradictory or missing that would block the build
(roles, source of truth for money, portal or not, languages, domain). Ask me questions; don't write code yet.
```

**Done when:** Claude has no open questions and `CLAUDE.md` has no brackets left.

---

## Phase 1: Accounts and tools

**Goal:** every account exists **in the client's name**, with you invited as an admin.

**You do:**
| Tool | Set up |
|---|---|
| GitHub | A **private** repo in the client's organization. Turn on branch protection for `main` |
| Cloudflare | The client's account. Add the domain and move its DNS to Cloudflare. Subscribe to Workers Paid (about $5/month) |
| Cloudflare Zero Trust | Turn it on and pick a team name. The Free plan covers up to 50 staff |
| Password manager | A shared vault for this client |
| Node.js 20+ and Claude Code | Installed on your computer |

Then, in the project folder:
```bash
git init
```
```bash
npx wrangler login
```
```bash
npx wrangler whoami
```
**`whoami` must show the client's Cloudflare account.** Check it again before every remote command.

**Done when:** the repo exists on GitHub, and `wrangler whoami` shows the client's account.

---

## Phase 2: Project skeleton

**Goal:** the app runs on your computer, tests pass and the first commit is on GitHub.

**Prompt:**
```
Read CLAUDE.md. Phase 2: scaffold the project. Restate the goal and list the files first.
Build:
- Cloudflare Worker in TypeScript with the Hono router, server-rendered HTML, small vanilla JS.
- wrangler.jsonc: D1 binding DB, R2 binding FILES, vars, workers_dev false, preview_urls false,
  custom-domain route from CLAUDE.md, no account_id yet.
- src/index.ts (fetch + scheduled handlers), src/app.ts (routes), a simple home page.
- migrations/0001_init.sql (users table: email, name, role).
- seed/generate.ts that writes seed/seed.sql with fake data.
- Vitest with one passing test; npm scripts: dev, test, typecheck, db:migrate:local, db:seed:local, db:reset:local.
- i18n files in src/i18n/ for each language in CLAUDE.md.
- PROGRESS.md (log) and GOING-LIVE.md (empty checklist to fill later).
- .claude/launch.json that runs `npm run dev` on port 8787.
Then run the tests, start the app, and tell me what to click.
```

**You do:**
- Copy `.dev.vars.example` to `.dev.vars`.
- Commit and push.
- Optional: install the Cloudflare `security-audit` skill for Claude Code (`cloudflare/security-audit-skill` on GitHub).

**Done when:** http://localhost:8787 shows the home page and `npm test` passes.

---

## Phase 3: Staff sign-in and roles

**Goal:** only listed staff can open `/admin`, and each role sees only what it should.

**Prompt:**
```
Phase 3: staff area. Restate the goal and files first.
- /admin is protected by Cloudflare Access in production. The app must ALSO verify the Access JWT itself
  (team domain + AUD from secrets ACCESS_TEAM_DOMAIN / ACCESS_AUD) and require a matching row in users.
- Locally (APP_ENV=development) use DEV_USER_EMAIL from .dev.vars instead.
- Role checks on the server for every route, using the roles in CLAUDE.md.
- Staff layout: header, navigation, a dashboard placeholder.
- Tests: a forged email header is refused; a valid token with no users row is refused; each role's limits hold.
Run tests, start the app, tell me what to click.
```

**Done when:** the tests above pass, and changing `DEV_USER_EMAIL` to an unknown email locks you out.

---

## Phase 4: Core records

**Goal:** staff can manage the client's records. Do **one record type per prompt**, in this order, and only the
ones listed in `CLAUDE.md`:
1. Contacts (people and organizations): addresses, phones, emails, notes, photo
2. Relationships (person ↔ organization, household, referred by)
3. Tasks (assigned to a staff member, due date, linked to a contact)
4. Pipelines or journeys (the stages a contact moves through)
5. Projects and templates (repeatable checklists)
6. Documents (files stored in R2, linked to a contact)
7. Merging duplicates and safe delete (with a confirm step, and logged)
8. Dashboard (what's due, recent activity, counts)

**Prompt (repeat for each item, changing the name):**
```
Phase 4: [Contacts]. Restate the goal and files first.
Add a new numbered migration, list/search/detail/edit pages in /admin, role checks, i18n strings,
seed data, and a test file. Follow the wording rules in CLAUDE.md.
Run tests, start the app, tell me what to click.
```

**Done when:** each record type works with seed data and has its own passing tests. Commit after each one.

---

## Phase 5: Importing existing data

**Goal:** the client's existing contacts come in safely.

**Prompt:**
```
Phase 5: CSV import with preview. Restate the goal and files first.
- Staff upload a CSV, map columns to fields, then see a preview: what will be created, merged, or skipped and why.
- Nothing is written until they press Confirm.
- Match existing contacts by email first, then by exact name; flag uncertain matches for review instead of guessing.
- Log every import in an imports table.
- Tests with a small sample CSV, including duplicates and bad rows.
```

**You do:** export the client's real data and try it **locally first**. Never commit the real CSV; add it to `.gitignore`.

**Done when:** the real export previews cleanly and the uncertain matches make sense to the client.

---

## Phase 6: Portal *(optional)*

**Goal:** people sign in with an email code and see **only their own** records.

**Prompt:**
```
Phase 6: portal. Restate the goal and files first.
- Write the isolation test FIRST: a signed-in portal user can never read rows tied to another contact id,
  by any URL or parameter.
- Passwordless sign-in: 6-digit code by email, 10-minute expiry, rate-limited per email and per IP,
  session in a signed HttpOnly cookie (SESSION_SECRET).
- Pages: their history, their documents, downloadable PDFs.
- Staff "view as" a portal user, with every use logged.
- Locally, sign-in codes are written to /outbox, not emailed.
```

> **Sign-in codes need email.** If the client skips the Email module (Phase 7), use one of these instead:
> - **(a)** Set up only the transactional part of Phase 7.
> - **(b)** Put the portal behind Cloudflare Access with One-time PIN, where Cloudflare sends the code, and match the Access email to the contact.

**Done when:** the isolation test passes, and sign-in works with a code from `/outbox`.

---

## Phase 7: Email *(optional)*

**Goal:** the CRM sends receipts, updates and newsletters from the client's domain, without harming the client's
regular email.

**You do:**
1. Create a Postmark account and a server with two streams: `outbound` (transactional) and `broadcast` (bulk).
   Set the broadcast stream to use **your own** unsubscribe link.
2. Sender domains:
   - the main domain, for transactional mail
   - a **subdomain** such as `news.client.org`, for bulk mail. This protects the client's everyday email.
3. Add Postmark's DKIM and Return-Path DNS records in Cloudflare. Add a DMARC record. Check that the existing SPF still passes.
4. **Apply for Postmark account approval early.** Until Postmark approves it, mail only goes to the client's own domain.

**Prompt:**
```
Phase 7: email. Restate the goal and files first.
- Email provider interface; Postmark in production (POSTMARK_SERVER_TOKEN); in development write .html files to /outbox.
- Queue table drained by a cron every minute.
- Transactional (codes, receipts) on stream "outbound" from the main address in CLAUDE.md;
  bulk on stream "broadcast" from the news subdomain.
- Consent per list; every bulk email has an unsubscribe link, one-click unsubscribe header, and the postal address.
- Webhook /webhooks/postmark behind basic auth (POSTMARK_WEBHOOK_USER/PASSWORD): bounces, spam complaints and
  unsubscribes become permanent suppressions.
- Staff pages to write, preview, test-send to themselves, and send a campaign.
- Tests: suppressed addresses are never sent to; dev never calls Postmark.
```

**Done when:** a test email to the client's own domain arrives and the webhook marks it delivered.

---

## Phase 8: QuickBooks Online *(optional)*

**Goal:** payment and gift data comes from QuickBooks. The CRM reads it and never writes to it.

**You do:**
1. Create an app at developer.intuit.com. Use the sandbox keys first. Production keys need Intuit's app review.
2. Agree the **mapping rules in writing** with the client's bookkeeper, then add them to `CLAUDE.md`:
   - What QuickBooks **Customers** are in the CRM (usually donors or clients).
   - What **Classes** mean (funds, programs, designations) and how to read their names.
   - **Which transaction types count:** for example, Sales Receipts add and Refund Receipts subtract.
   - **What to exclude:** internal transfers, fee journals, year-close journals and specific payers.
   - Which classes are internal and never shown outside the staff area.
   - Currency: always use the home-currency amount.

**Prompt:**
```
Phase 8: QuickBooks, read-only. Restate the goal and files first.
- OAuth connect + callback at /admin/qbo/callback; tokens encrypted at rest with TOKEN_ENCRYPTION_KEY.
- The client is READ-ONLY by code: add a test that fails if any non-GET request to QuickBooks is possible.
- Sync on a cron (hourly), logging every run (start, end, counts, errors) in a sync_runs table.
- Apply the mapping and exclusion rules in CLAUDE.md exactly; unit-test each rule.
- A review screen to link QuickBooks customers to CRM contacts when the match isn't certain.
- Use fake QuickBooks fixtures in tests; sandbox for manual checks.
```

**Done when:** after a sandbox sync, the totals match a QuickBooks report.

**Year-end giving statements** (nonprofits only; add them after Phase 8, or in Phase 4 if the CRM records gifts itself):
```
Year-end statements. Restate the goal and files first.
PDF with pdf-lib, stored in R2. Must include: legal name and EIN, donor name and address, each gift's date,
amount and designation, the year total, and "No goods or services were provided in exchange for these contributions."
Print-ready (white background). Staff review and approve the batch before anything is sent.
```

---

## Phase 9: Notion *(optional)*

Choose one role for Notion:
- **Import source (most common):** export the Notion databases as CSV and bring them in with Phase 5. Notion keeps docs and meeting notes.
- **Reference for Claude Code:** connect the Notion connector in Claude so it can read specs while it builds. No code is needed.
- **Live sync:** avoid it, because two systems of record drift apart. If the client insists, sync one way only (Notion → CRM) on a cron.

**Prompt (import source):**
```
Phase 9: Notion import. Add a Notion-CSV preset to the Phase 5 importer that maps the columns of this export
[describe or attach a sample with fake data] and handles Notion's relation and multi-select formats.
```

---

## Phase 10: Extras *(only if the client already uses them)*

| Tool | Pattern |
|---|---|
| Donorbox / Stripe | A webhook with **signature verification**. Show these gifts as "received, being recorded" until the accounting system confirms them, and never put them on a tax statement before then |
| Bank feed (e.g. Mercury) | Read-only links between bank transactions and records |
| E-signature (e.g. OpenSign) | Generate the document, send the signing link, receive the completion webhook, save the signed PDF in R2 |
| Google Drive | A folder where uploaded form files land |
| Zapier | Leave the client's existing automations alone, and don't duplicate them |
| WhatsApp | `wa.me` links for messages staff send by hand. No API needed |

Prompt pattern: *"Phase 10: [tool]. Restate the goal and files first. Use the pattern in PLAYBOOK.md. Verify every
webhook signature. Log every inbound event. Add tests with fake payloads."*

---

## Phase 11: Security review (always)

**Prompt:**
```
Phase 11: security review before go-live. Check and fix:
- /admin: Access + in-app JWT check + users row; role checks on every route.
- Portal isolation test exists and passes.
- Rate limits on sign-in codes and every public form.
- Every webhook verifies a signature or basic auth.
- workers_dev and preview_urls are false.
- No secrets in git history; .dev.vars is ignored.
- Audit logs for imports, sync runs, deletes and "view as".
- A weekly cron exporting the database to R2 as a backup.
Report what you checked and what you changed.
```
If you installed the security-audit skill, also run it. Run `/code-review` as well.

---

## Phase 12: Going live

**Prompt:**
```
Write GOING-LIVE.md as a numbered checklist for this project: create the D1 database and R2 bucket, apply migrations
remotely, add real staff users, generate and set each secret, set up Cloudflare Access on /admin, first deploy,
email DNS and webhooks, QuickBooks production connect, real data import. Each step safe on its own; commands in
their own code blocks; no secret values in the file.
```

**You do:** go through `GOING-LIVE.md` together with Claude Code, one step at a time.
- Put `account_id` and `database_id` into `wrangler.jsonc` once they exist.
- Generate secrets with `openssl rand -base64 32` (or 48), store them in the password manager, and set each one with `npx wrangler secret put NAME`.
- **Deploy (`npx wrangler deploy`) only after the approver says go.**

Check after the deploy:
- The portal address loads.
- `/admin` asks for Cloudflare Access.
- Someone who isn't on the staff list is refused.
- A test email arrives.
- The first QuickBooks sync totals match QuickBooks.

---

## Phase 13: Handoff and upkeep

- Keep `PROGRESS.md` current: date, phase, what changed, what's next.
- The client owns every account. Remove or reduce your own access when the engagement ends.
- **Monthly:** check for failed sync runs, bounces and suppressions, Cloudflare usage and dependency updates.
- **Yearly:** rotate secrets. Nonprofits also run the statement batch in January.

---

## What to leave out when you skip a module

| Skipped | Leave out |
|---|---|
| Portal | Phase 6, `SESSION_SECRET` |
| Email | Phase 7, the every-minute cron and the Postmark secrets. Choose option (a) or (b) from Phase 6 if there's a portal |
| QuickBooks | Phase 8, the hourly cron and the QBO secrets. Statements are only possible if the CRM records gifts itself |
| Notion | Phase 9. The generic CSV import from Phase 5 still covers spreadsheets |

## Rough monthly running cost (check current prices)

| Item | Approx. |
|---|---|
| Cloudflare Workers Paid | $5 |
| Cloudflare Zero Trust (up to 50 users) | $0 |
| Postmark (about 10,000 emails) | ~$15 |
| GitHub private repo | $0 |
| QuickBooks / Notion | The client already pays for these |
| Domain | ~$1 (yearly cost spread across months) |
