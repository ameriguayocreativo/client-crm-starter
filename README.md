# Client CRM Starter Kit

This kit walks you through building a custom CRM, step by step, with **Claude Code**. The CRM runs on **Cloudflare**
and its code is kept on **GitHub**.

The CRM can have up to three parts:
1. **Staff CRM:** contacts, organizations, relationships, tasks, pipelines and reports, for the team.
2. **Portal (optional):** people sign in with an email code and see their own history and documents.
3. **Email (optional):** receipts, updates and newsletters sent from the client's own domain.

Optional connections: **QuickBooks Online** (money data, read-only), **Notion** (import or reference) and a few others.

---

## What's in this kit

| File | What it's for |
|---|---|
| `README.md` | This page: how to start |
| `PLAYBOOK.md` | The build phases. Each one ends with a prompt you paste into Claude Code |
| `CLAUDE.template.md` | The project brief. Fill it in during Phase 0, then rename it to `CLAUDE.md` |
| `.dev.vars.example` | A template for the local secrets file. Copy it to `.dev.vars`, which is never committed |
| `.gitignore` | Keeps secrets and build files out of git |

## Before you start

You need:
- A Mac, Windows or Linux computer with **Node.js 20+** (https://nodejs.org)
- **Claude Code**: the desktop app or the CLI (https://claude.com/claude-code)
- A **GitHub** account
- A **Cloudflare** account **in the client's name**. The client's domain must use Cloudflare DNS
- A **password manager** for the client's secrets

## How to use it

1. Get your own copy of this kit. The repo is private, so first accept the GitHub invite you were sent. Then use one of these:
   - **Best:** on the repo's GitHub page, click **Use this template → Create a new repository**. Make it
     **private** and put it in your own account or organization. Then clone your new repo:
     ```bash
     git clone https://github.com/YOUR-ACCOUNT/YOUR-REPO.git
     ```
   - **Without git:** on the repo page, click **Code → Download ZIP** and unzip it into a new folder.
2. Open the folder in Claude Code.
3. Open `PLAYBOOK.md` and start at **Phase 0**. Do the phases **in order, one at a time**.
4. At the end of each phase:
   - Paste that phase's prompt into Claude Code.
   - Read Claude's plan before it starts building.
   - When it's done, run the checks it gives you.
   - Commit to GitHub.
5. Skip any phase marked *optional* that the client doesn't need. The playbook tells you what to leave out.

## Ground rules

These are already written into `CLAUDE.template.md`, so Claude Code follows them automatically:
- One phase at a time. Claude restates the goal and lists the files it will touch before it writes code.
- Fake seed data only, until the real systems are connected.
- Tests run after every phase.
- No real emails are sent from your computer; they're saved to an `/outbox` folder instead.
- **Nothing goes live until the named approver says "deploy".**
- Secrets never go in chat, in git or in a file that gets committed.
