---
name: linear-setup
description: Set up project management for a new client project in Linear. Reads the Statement of Work, contract, meeting notes and call transcripts, asks what's missing, then creates the Linear project, milestones and issues and writes a PROJECT.md context file. Use when starting a new project, kicking off with a client, or when the user mentions a new client or a signed SOW. Works for any tech stack (Sanity/Next.js, Kirby/PHP, other).
argument-hint: "[client or project name]"
---

# Linear setup

Goal: turn the contract and notes into a Linear project the team can work from, and leave a `PROJECT.md` so later sessions know what was decided.

This skill does **not** create the repo or write code. When it finishes, hand off to the repo setup skill for the stack.

## Start by greeting the user

Before anything else, greet the user and say in one or two sentences what this skill does, then outline the steps. For example:

> Hi! Let's set up **<client>** in Linear. I'll read your Statement of Work and notes, ask about anything they leave open, then create the Linear project, milestones and issues, and write a `PROJECT.md` for later sessions.
>
> Here's the plan:
> 1. Confirm who it's for and the Linear workspace
> 2. Gather the SOW and any notes
> 3. Ask what the documents don't answer
> 4. Show you the full plan for approval
> 5. Create it in Linear and write `PROJECT.md`

Then ask who the project is for (step 1) in the same message.

## Settings

Personal details (owners and their GitHub, Linear and Sanity accounts, template locations) live in `~/.claude/kickoff/config.md`, not in this skill. Read it first. If it's missing, ask the user for the details and write it, following [settings-example.md](settings-example.md). When the user gives a value it says "ask" for, record it there.

## 0. Check for an earlier run

Look for `PROJECT.md` in the current folder. If it exists, this project was already set up: read it, tell the user what's there, and ask whether to update it or stop. Don't create a second Linear project.

## 1. Confirm the owner and the Linear workspace

Do this before asking for any documents, so a wrong workspace costs the user nothing.

1. Ask who the project is for, offering the owners from the settings file with the default owner first.
2. Find the Linear connections in this session: every MCP server that has Linear's tools (`get_workspace`, `list_teams`, `save_project`). There may be the single claude.ai Linear connector, or one connection per workspace that the user added to Claude Code. If there are none, stop: the user needs to connect Linear (see "Several Linear workspaces" in the plugin README) and start a new session.
3. Pick the connection for the owner:
   - If the owner has a `Linear connection` in the settings file, use that server's tools.
   - Otherwise call `get_workspace` on each connection and use the one whose workspace matches the owner's `Linear workspace`. If the owner has no workspace recorded, show the user what each connection is signed in to and ask. Record the choice (connection and workspace) under the owner in the settings file.
4. Call `get_workspace` on the chosen connection and check it matches the owner. If no connection is signed in to the right workspace, stop and tell the user their two options:
   - **Reconnect:** sign the existing connector in to the right workspace (Settings → Connectors in Claude), start a new session and run the skill again.
   - **Add a connection per workspace**, so this doesn't happen again: see "Several Linear workspaces" in the plugin README. Then record its name as the owner's `Linear connection` in the settings file.
5. Use only that connection's tools for the rest of this skill. Call `whoami` and `list_teams` on it and confirm the team the project goes in.

## 2. Gather the source material

Ask the user for:
- **The Statement of Work** (the main source: features, deliverables, phases, dates). Ask for it explicitly. If there is none, say the plan will be weaker and continue from what they give you.
- Anything else: client meeting notes, call transcripts, emails, briefs, design links.

Read everything they give you before asking any questions. Use the pdf/docx skills for those formats.

Keep the documents where the user put them. **Never copy the SOW or contract into the project folder**: it has pricing and terms, and the folder will become a git repo.

## 3. Ask only what the documents don't answer

Batch the questions (AskUserQuestion, up to 4 at a time). Skip anything the documents already answer. Typical gaps:
- **Tech stack.** Options: Sanity + Next.js + TypeScript + Tailwind; Kirby + PHP; other.
- **Timeline.** Start date, launch date, fixed deadlines.
- **People.** Who's on the team, who gets assigned what, and the client contact.
- **Hosting/domain**, if it affects the plan.
- Anything in the notes that contradicts the SOW. Ask which one wins.

## 4. Draft the plan and get approval

Show the full plan in chat **before creating anything in Linear**:

- **Project:** name (usually the client name), one-line summary, start and target dates.
- **Description:** client, what we're building, goals, scope, **out of scope**, stack, timeline, client contact, open questions. Keep it short; it's the summary people read in Linear.
- **Milestones:** take them from the SOW's phases or payment points when it has them. Otherwise use: Setup → Design → Build → Content & QA → Launch. Give each a target date if the timeline allows.
- **Issues, grouped by milestone:** title plus 1–3 sentences each, tied to a SOW deliverable. The first issue is always **"Repo setup"** (the repo skill closes it). Split a feature into several issues only where the SOW splits it.

Ask the user to approve or change it. Revise until they approve. Creating dozens of issues is annoying to undo, so don't skip this step.

## 5. Create it in Linear

1. Search `list_projects` for the client name first. If a match exists, ask before going on.
2. `save_project`: team, name, summary, description, dates.
3. `save_document`: a **"Project brief"** document on the project, with the longer version of the plan (scope per deliverable, out of scope, decisions, open questions, sources used). Leave out pricing.
4. `save_milestone` for each milestone.
5. `save_issue` for each issue, with its project and milestone set. Use the team's existing labels (`list_issue_labels`); create a new label only if the user agrees.

## 6. Write PROJECT.md

Write `PROJECT.md` in the project folder (the current folder unless the user names another), using [project-md-template.md](project-md-template.md). Fill in the links, client, stack and decisions; write "TBD" for repo/CMS/hosting, which later skills fill in.

PROJECT.md points to Linear; it doesn't copy it. Leave out issues, milestones, dates and scope: the user will change those in Linear, and a copy here would go stale and mislead the next session. Keep the template's "Linear is the source of truth" section as written. No pricing.

If the folder has no `CLAUDE.md` yet, create one containing only `@PROJECT.md`, so every new session loads the project context. If it has one, add that line if it's missing.

## 7. Hand off

Report:
- the Linear project link, and counts of milestones and issues
- where PROJECT.md is
- open questions to raise with the client
- the next step for the stack. Sanity + Next.js → `/kickoff:sanity-next-setup`. For other stacks there's no repo skill yet; say so.
