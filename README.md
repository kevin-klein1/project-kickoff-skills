# agent_skills

Kevin's Claude Code plugins. This folder is a local **marketplace**: a list of plugins Claude Code can install.

## What's here

- `plugins/kickoff`: starts new client projects.
  - `/kickoff:project-setup`: SOW and notes → Linear project, milestones and issues, plus PROJECT.md. Any stack.
  - `/kickoff:sanity-next-setup`: Sanity 2027 template → private GitHub repo, Sanity project, env files, deployed Studio, verified local dev.

## Install (once per machine)

In Claude Code:

```
/plugin marketplace add /Users/kevinklein/Desktop/Code/agent_skills
/plugin install kickoff@kev-skills
```

## After editing a skill

Edit the files here, then refresh the installed copy:

```
/plugin marketplace update kev-skills
/plugin update kickoff@kev-skills
```

Restart Claude Code. Bump `version` in `plugins/kickoff/.claude-plugin/plugin.json` when you change a skill.

To try changes without installing: `claude --plugin-dir /Users/kevinklein/Desktop/Code/agent_skills/plugins/kickoff`
