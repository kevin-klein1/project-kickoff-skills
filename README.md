# project-kickoff-skills

A Claude Code plugin that takes a new client web project from signed contract to a running repo.

## Install

In Claude Code:

```
/plugin marketplace add kevin-klein1/project-kickoff-skills
/plugin install kickoff@project-kickoff-skills
```

## Skills

| Skill | Description |
| --- | --- |
| [`/kickoff:linear-setup`](skills/linear-setup/SKILL.md) | Set up project management for a new client project in Linear. Reads the Statement of Work, contract, meeting notes and call transcripts, asks what's missing, then creates the Linear project, milestones and issues and writes a PROJECT.md context file. Use when starting a new project, kicking off with a client, or when the user mentions a new client or a signed SOW. Works for any tech stack (Sanity/Next.js, Kirby/PHP, other). |
| [`/kickoff:sanity-next-setup`](skills/sanity-next-setup/SKILL.md) | Set up the repo for a new Sanity + Next.js project from your Sanity + Next.js template. Copies the template, creates a private GitHub repo, creates or connects the Sanity project with the Sanity CLI, fills the env files, deploys the Studio, and checks that everything runs locally. Use after /kickoff:linear-setup when the stack is Sanity + Next.js, or when the user asks to set up, scaffold or start a new Sanity/Next.js site repo. It doesn't build frontend features or set up hosting (that's a separate deploy step). |

Run them in that order, or use either one on its own. Claude also offers them when you mention starting a new project.

- **Nothing is created in Linear until you approve the plan.**
- `PROJECT.md` holds only links, the stack and setup decisions. Issues, milestones and scope stay in Linear, so edits you make there are what the next session reads. The SOW never gets copied into the project folder.
- `sanity-next-setup` asks before each step that creates something outside your machine, and never shows secrets in chat.

**Template:** the steps fit a Turborepo template with `frontend/` (Next.js) and `studio/` (Sanity) workspaces and an `.env.example` in each. Point it at your own template, or let it use Sanity's [official Next.js starter](https://github.com/sanity-io/sanity-template-nextjs-clean). Where your template's README differs, the skill follows the README.

## Requirements

- The Linear connector in Claude (for `linear-setup`)
- GitHub CLI (`gh`), signed in
- Node and npm; the Sanity CLI runs through `npx sanity`

## Settings

Your accounts (GitHub, Linear workspace, Sanity org for each client or agency you work under) and your template's location aren't stored in the plugin. The first run asks for them and saves them to `~/.claude/kickoff/config.md` on your machine. Format: [settings-example.md](skills/linear-setup/settings-example.md).

## Working on the skills

Edit the files in `skills/`, then bump `version` in `.claude-plugin/plugin.json`. To try changes without installing, run `claude --plugin-dir .` from this folder. To update an installed copy:

```
/plugin marketplace update project-kickoff-skills
/plugin update kickoff@project-kickoff-skills
```

## License

MIT
