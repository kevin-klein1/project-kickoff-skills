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
| [`/kickoff:linear-setup`](skills/linear-setup/SKILL.md) | Turns your SOW, meeting notes and call transcripts into a Linear project with milestones and issues. Works for any tech stack. |
| [`/kickoff:sanity-next-setup`](skills/sanity-next-setup/SKILL.md) | Turns your Sanity + Next.js template into a private GitHub repo with its own Sanity project, a deployed Studio and verified local dev. |

Run them in that order, or use either one on its own. Claude also offers them when you mention starting a new project.

- **Nothing is created in Linear until you approve the plan.**
- `PROJECT.md` holds only links, the stack and setup decisions. Issues, milestones and scope stay in Linear, so edits you make there are what the next session reads. The SOW never gets copied into the project folder.
- `sanity-next-setup` asks before each step that creates something outside your machine, and never shows secrets in chat.

**Template:** the steps fit a Turborepo template with `frontend/` (Next.js) and `studio/` (Sanity) workspaces and an `.env.example` in each. Point it at your own template, or let it use Sanity's [official Next.js starter](https://github.com/sanity-io/sanity-template-nextjs-clean). Where your template's README differs, the skill follows the README.

## Requirements

- The Linear connector in Claude (for `linear-setup`)
- GitHub CLI (`gh`), signed in
- Node and npm; the Sanity CLI runs through `npx sanity`

## Several Linear workspaces

The claude.ai Linear connector is signed in to one workspace at a time. If you work in more than one (say, your own and an agency's), add a separate Linear connection to Claude Code for each workspace, each with an API key from that workspace (Linear → Settings → Security & access → Personal API keys):

```
claude mcp add --scope user --transport http linear-personal https://mcp.linear.app/mcp --header "Authorization: Bearer <API key>"
claude mcp add --scope user --transport http linear-agency https://mcp.linear.app/mcp --header "Authorization: Bearer <API key>"
```

Name them whatever you like and record each name as the owner's `Linear connection` in your settings. `linear-setup` then uses the right workspace for each owner without reconnecting. With only the one connector, the skill checks the workspace before asking for any documents and tells you if you need to reconnect.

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
