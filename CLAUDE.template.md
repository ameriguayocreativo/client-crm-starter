# [Project name]: CRM[, Portal & Email] for [Client legal name]

<!-- Fill in every [bracket] during Phase 0, delete the sections the client doesn't need,
     then rename this file to CLAUDE.md. Claude Code reads it before every task. -->

Read this whole file before every task. It is the project's standing brief.

## What we are building
One web app for **[Client name]**, [a U.S. 501(c)(3) / a company / …], with these parts:
1. **Staff CRM** ([staff names or roles]): [contacts, organizations, relationships, tasks, pipelines, projects, documents, reports].
2. **Portal** *(delete if not used)*: [who] signs in and sees [what].
3. **Email** *(delete if not used)*: [receipts, updates, newsletters, statements], sent from the client's own domain.

## Decided
- This app replaces [old system]. [What moves here; what stays in the old tool.]
- One-time migration from [source] using the CSV import with a preview before anything is written.
- Portal at `[app.client.org]`. Staff CRM at `[app.client.org]/admin`, behind Cloudflare Access.
- **Deploy approver:** [name]. Never run `wrangler deploy` until they say so.

## Stack
- Cloudflare Workers (TypeScript) + **Hono** router, server-rendered HTML + small vanilla JS (no heavy SPA).
- **D1** (SQLite) database; migrations in `/migrations`, numbered `0001_*.sql`.
- **R2** for generated PDFs and uploaded files.
- Cron Triggers for syncs and the email queue.
- Local development with `npx wrangler dev` (local D1). Deploy with `npx wrangler deploy` only when the approver says so.
- Secrets in `.dev.vars` locally and `wrangler secret put` in production. Never commit secrets.

## Sources of truth: do not break these
- Money data comes from **[QuickBooks Online / other system / this app]**.
- *(If an accounting system)* This app **never writes** to it. Read-only by code.
- [Mapping rules: e.g. Customers = contacts; Classes = funds/programs; which transactions count; which are excluded.]
- [Internal categories never shown outside the staff area.]
- [Payment processors (Donorbox, Stripe…) are a preview only until the accounting system records the payment.]

## Language rules (every screen, email and PDF)
- Always say: [words]. Never say: [words].
- Languages: [English / Spanish / …]. Every string lives in `/src/i18n/[lang].json`.
- Public postal address: [address]. Email sign-off: [sign-off].
- Tone: [e.g. warm, grateful, plain; no hype].

## Legal outputs *(delete if none)*
- [e.g. Year-end giving statement: legal name, EIN [xx-xxxxxxx], donor name and address, each gift's date and amount,
  the year total, and "No goods or services were provided in exchange for these contributions."
  Print-ready. Staff approve the batch before sending. Due by January 31.]

## Email rules *(delete if not used)*
- Transactional (sign-in codes, receipts) from `[info@client.org]` (display name "[Client name]").
- Bulk from `[news.client.org]` so the client's everyday email is protected. Every bulk email has an unsubscribe link and the postal address.
- Consent is per list. Unsubscribes and bounces are permanent suppressions.
- Nothing is sent to real people from local dev: emails are written to `/outbox` as `.html` files.

## Security
- Staff area: Cloudflare Access in production, plus the app verifies the Access JWT and requires a row in `users`.
- Roles: [admin, staff, …]. [What each role may and may not do.]
- Portal: passwordless 6-digit email code, 10-minute expiry, rate-limited; signed HttpOnly session cookie.
- A portal user can only read rows tied to their own contact id(s). There is a test for this.
- Every webhook is verified (signature or basic auth). Every sync run is logged to `sync_runs`.
- `workers_dev` and `preview_urls` are false.

## How to work
- Follow `PLAYBOOK.md`, one phase at a time. Before coding, restate the phase goal and list the files you'll touch.
- Use fake seed data (`/seed`) until real systems are connected. Never commit real client data.
- After each phase: run `npm test`, start the app, and give me exactly what to click to check it.
- Keep `PROGRESS.md` up to date: date, phase, what changed, what's next.
