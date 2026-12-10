# Client CRM Starter Kit

This kit walks you through building a custom CRM, step by step, with **Claude Code**. The CRM runs on **Cloudflare**
and its code is kept on **GitHub**.

The CRM can have up to three parts:
1. **Staff CRM:** contacts, organizations, relationships, tasks, pipelines and reports, for the team.
2. **Portal (optional):** people sign in with an email code and see their own history and documents.
3. **Email (optional):** receipts, updates and newsletters sent from your organization's own domain.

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
- A **Cloudflare** account **in your organization's name**. Your domain must use Cloudflare DNS (Phase 1 covers this)
- A **password manager** for your organization's secrets

## How to use it

1. Get your own copy of this kit. Use one of these:
   - **Easiest:** download the ZIP from
     https://github.com/ameriguayocreativo/client-crm-starter/archive/refs/heads/main.zip
     and unzip it into a new folder. You don't need a GitHub account for this.
   - **Best, with a GitHub account:** on the repo's GitHub page, click **Use this template → Create a new repository**. Make it
     **private** and put it in your own account or organization. Then clone your new repo:
     ```bash
     git clone https://github.com/YOUR-ACCOUNT/YOUR-REPO.git
     ```
2. Open the folder in Claude Code:
   - **Desktop app:** start a new session and choose this folder as its working folder.
   - **CLI:** open a terminal in this folder and type `claude`.
3. **Start here.** Paste this as your very first message to Claude Code:
   ```
   Read README.md, PLAYBOOK.md and CLAUDE.template.md. I'm building a CRM for my organization and
   I'm new to this. Walk me through the playbook one step at a time, starting with Phase 0.
   Explain anything technical in plain words before I do it, tell me exactly what to click or type,
   and wait for me to confirm each step is done before moving on.
   ```
   From then on, Claude guides you through the phases **in order, one at a time**. You can also read `PLAYBOOK.md` yourself to see what's coming.
4. For each phase:
   - Do the **You do** steps. These are things only a person can do, like creating accounts.
   - Paste the phase's prompt into Claude Code.
   - Read Claude's plan before it starts building. Ask questions if anything is unclear.
   - When it's done, do the checks it gives you, then compare against the phase's **Done when**.
   - Ask Claude to commit and push to GitHub, which saves your progress.
5. Skip any phase marked *optional* that you don't need. The playbook tells you what to leave out.

## Ground rules

These are already written into `CLAUDE.template.md`, so Claude Code follows them automatically:
- One phase at a time. Claude restates the goal and lists the files it will touch before it writes code.
- Fake seed data only, until the real systems are connected.
- Tests run after every phase.
- No real emails are sent from your computer; they're saved to an `/outbox` folder instead.
- **Nothing goes live until the named approver says "deploy".**
- Secrets never go in chat, in git or in a file that gets committed.
