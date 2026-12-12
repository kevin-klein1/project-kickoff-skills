# agent_skills

Claude Code plugins by Kevin Klein for starting client web projects.

## Plugins

### kickoff

Takes a new client project from signed contract to a running repo.

- **`/kickoff:project-setup`**: reads the Statement of Work, meeting notes and call transcripts, asks only what they don't answer, and sets up the project in Linear: the project, a project brief, milestones and issues. You approve the plan before anything is created. It finishes by writing a short `PROJECT.md` that points future Claude sessions at the live Linear project, so whatever you change in Linear stays the source of truth. Works for any tech stack.
- **`/kickoff:sanity-next-setup`**: turns your Sanity + Next.js template into a new private GitHub repo. It creates or connects the Sanity project with the Sanity CLI, fills the env files, deploys the Studio, sets up the Studio's auto-deploy, and checks that everything runs locally before closing the Linear "Repo setup" issue.

Claude also offers these skills on its own when you mention starting a new project.

**Needs:** the Linear connector in Claude, the GitHub CLI (`gh`), Node and npm. The repo skill also uses the Sanity CLI (`npx sanity`).

## Install

In Claude Code:

```
/plugin marketplace add kevin-klein1/agent_skills
/plugin install kickoff@kev-skills
```

## Settings

Your own details (GitHub accounts, Linear workspaces, Sanity orgs, where your template lives) aren't in the plugin. The first run asks for them and saves them to `~/.claude/kickoff/config.md`. See [settings-example.md](plugins/kickoff/skills/project-setup/settings-example.md) for the format.

## Working on the skills

Edit the files in `plugins/kickoff/skills/`, then bump `version` in `plugins/kickoff/.claude-plugin/plugin.json`. To try changes without installing, run `claude --plugin-dir ./plugins/kickoff` from this folder.

To update an installed copy:

```
/plugin marketplace update kev-skills
/plugin update kickoff@kev-skills
```
