# project-kickoff-skills

A Claude Code plugin that takes a new client web project from signed contract to a running repo.

- **`/kickoff:linear-setup`** turns your Statement of Work and meeting notes into a Linear project with milestones and issues. Works for any tech stack.
- **`/kickoff:sanity-next-setup`** turns your Sanity + Next.js template into a private GitHub repo with its own Sanity project, deployed Studio and verified local dev.

Run them in that order, or use either one on its own. Claude also offers them when you mention starting a new project.

## Install

In Claude Code:

```
/plugin marketplace add kevin-klein1/project-kickoff-skills
/plugin install kickoff@project-kickoff-skills
```

## `/kickoff:linear-setup`

1. Asks for the SOW, plus any meeting notes, call transcripts or briefs, and reads them all.
2. Checks which Linear workspace and teams it can see, and who the project is for.
3. Asks only what the documents don't answer: stack, timeline, team.
4. Drafts the project, milestones and issues for you to approve. **Nothing is created in Linear until you approve it.**
5. Creates the project, a "Project brief" document, the milestones and the issues. "Repo setup" is always the first issue.
6. Writes `PROJECT.md`, plus a `CLAUDE.md` that loads it in every new session.

`PROJECT.md` holds only links, the stack and setup decisions. Issues, milestones and scope stay in Linear, so edits you make there are what the next session reads. The SOW never gets copied into the project folder.

## `/kickoff:sanity-next-setup`

1. Pulls the latest version of your template and copies it without its git history.
2. Renames it to the project and creates a private GitHub repo.
3. Creates or connects the Sanity project with the Sanity CLI: dataset, CORS origins, tokens, env files.
4. Deploys the Studio and sets up its auto-deploy GitHub Action.
5. Checks that type-check, lint and both dev servers pass.
6. Records the links in `PROJECT.md` and closes the Linear "Repo setup" issue.

It asks before each step that creates something outside your machine, and never shows secrets in chat. It doesn't build frontend features or set up hosting.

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
