# kickoff

Takes a new client web project from signed contract to a running repo, in two steps.

## Skills

### `/kickoff:linear-setup`

Sets up project management in Linear. It reads the Statement of Work, meeting notes and call transcripts, asks only what they don't answer (stack, timeline, team), and drafts the project, milestones and issues for you to approve. Then it creates them in Linear, along with a "Project brief" document.

It finishes by writing `PROJECT.md` and a `CLAUDE.md` that loads it. `PROJECT.md` holds only links, the stack and setup decisions. Issues, milestones and scope stay in Linear, so edits you make there are what the next session reads. Works for any tech stack.

### `/kickoff:sanity-next-setup`

Turns your Sanity + Next.js template into a project repo:

1. Pulls the latest template and copies it without its git history.
2. Creates a private GitHub repo.
3. Creates or connects the Sanity project with the Sanity CLI: dataset, CORS origins, tokens, env files.
4. Deploys the Studio and sets up its auto-deploy GitHub Action.
5. Checks that type-check, lint and both dev servers pass.
6. Records the links in `PROJECT.md` and closes the Linear "Repo setup" issue.

It asks before each step that creates something outside your machine, and never shows secrets in chat. It doesn't build frontend features or set up hosting.

The steps fit a Turborepo template with `frontend/` (Next.js) and `studio/` (Sanity) workspaces. If your template's README says otherwise, the skill follows the README.

## Install

```
/plugin install kickoff --marketplace kevin-klein1/agent-skills
```

## Requirements

- The Linear connector in Claude
- GitHub CLI (`gh`), signed in
- Node and npm; the Sanity CLI runs through `npx sanity`

## Settings

Your accounts and template location live in `~/.claude/kickoff/config.md`, outside the plugin. The first run asks for them. Format: [settings-example.md](skills/linear-setup/settings-example.md).
