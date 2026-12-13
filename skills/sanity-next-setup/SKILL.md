---
name: sanity-next-setup
description: Set up the repo for a new Sanity + Next.js project from your Sanity + Next.js template. Copies the template, creates a private GitHub repo, creates or connects the Sanity project with the Sanity CLI, fills the env files, deploys the Studio, and checks that everything runs locally. Use after /kickoff:linear-setup when the stack is Sanity + Next.js, or when the user asks to set up, scaffold or start a new Sanity/Next.js site repo. It doesn't build frontend features or set up hosting (that's a separate deploy step).
argument-hint: "[repo name]"
---

# Sanity + Next.js repo setup

Goal: a private GitHub repo, made from the current template, connected to its own Sanity project, running locally, with the Studio deployed. **No frontend features**: stop once the template runs against the new project.

## Start by greeting the user

Before anything else, greet the user and say in one or two sentences what this skill does, then outline the steps. For example:

> Hi! Let's set up the repo for **<client>**. I'll copy your Sanity + Next.js template into a new private GitHub repo, connect it to its own Sanity project, deploy the Studio, and check that it all runs locally. No frontend features yet.
>
> Here's the plan:
> 1. Check your tools and update the template
> 2. Confirm the folder, repo, Sanity project and Studio names
> 3. Copy the template and create the GitHub repo
> 4. Create or connect the Sanity project and fill the env files
> 5. Deploy the Studio and run it locally

Then go on to the preflight checks (step 0).

## Settings

Personal details (owners and their GitHub, Linear and Sanity accounts, template locations) live in `~/.claude/kickoff/config.md`, not in this skill. Read it first. If it's missing, ask the user for the details and write it, following [settings-example.md](../linear-setup/settings-example.md). When the user gives a value it says "ask" for, record it there.

Template: the `sanity-next` entry in the settings file (a local clone and its remote). The skill copies the local clone after updating it, so the template doesn't need to be a GitHub template repo.

If the settings file has no template yet:
- **The user has a template URL but no local copy:** ask where to keep it (suggest `~/Code/templates/<repo name>`), `git clone` it there, and record both the path and the URL.
- **The user has no template:** explain what these steps expect (below) and offer Sanity's official starter, `https://github.com/sanity-io/sanity-template-nextjs-clean`, which has that layout. Clone it as above. Its setup may differ in places (for example, no Studio deploy workflow): follow its README where it does.

These steps are written for a Turborepo template with `frontend/` (Next.js) and `studio/` (Sanity) workspaces, `.env.example` files in each, and a GitHub Action that deploys the Studio. The template's own README is the source of truth for what it needs: if it disagrees with this skill, follow the README and tell the user.

## Ground rules

- **Never show secrets in chat.** Write tokens straight into env files or `gh secret set`, and refer to them by variable name.
- **Confirm before outward actions:** creating the GitHub repo, creating the Sanity project, deploying the Studio. Do these once each.
- The Sanity CLI changes between versions. Check `npx sanity <command> --help` before using a command whose flags you aren't sure of.
- If a step needs an interactive login, ask the user to run it with the `!` prefix (for example `! npx sanity login`).

## 0. Preflight

1. Read `PROJECT.md` in the project folder if it exists: client name, owner, Linear project.
2. Check the tools and report anything missing:
   - `gh auth status`: which account is active, and that it can create repos for the owner's GitHub account
   - `node -v`: the template's CI uses Node 22
   - `npm -v`
   - `npx sanity --version`
3. Update the template: confirm it's on `main` with a clean working tree (`git -C "<template>" status`), then run `git -C "<template>" pull origin main`. If it isn't on `main`, has local changes, or the pull fails, stop and ask; don't copy a stale or modified template. Note the commit SHA (`git -C "<template>" rev-parse --short HEAD`) for the first commit message.

## 1. Settle the names (one batch of questions)

Suggest defaults from PROJECT.md and confirm them:
- **Project folder:** the current folder if it's empty or holds only `PROJECT.md`/`CLAUDE.md`. Otherwise ask.
- **Repo name:** kebab-case client name, e.g. `acme-studio`.
- **GitHub owner:** the owner's GitHub account or org from the settings file.
- **Sanity:** new project (default) or an existing one. Also the Sanity org (the owner's, from the settings file) and dataset name (`production`).
- **Studio host:** `<repo-name>`, which deploys to `https://<repo-name>.sanity.studio`.

## 2. Copy the template

```bash
rsync -a --exclude .git --exclude node_modules --exclude .turbo --exclude .DS_Store \
  --exclude .next --exclude .sanity --exclude dist \
  --include '.env.example' --exclude '.env' --exclude '.env.*' \
  --exclude /CLAUDE.md --exclude /PROJECT.md \
  "<template>/" "<project folder>/"
```

- `.next`, `.sanity` and `dist` are build caches from running the template locally. They're tied to the template's folder, and a copied Turbopack cache in `.next` made `next dev` spawn dozens of workers and freeze the machine. Never copy them.
- rsync uses the first rule that matches, so `--include '.env.example'` has to come before the `.env.*` exclude.

Don't overwrite an existing `PROJECT.md` or `CLAUDE.md` (the command above skips the template's root copies). If the project folder already has a `CLAUDE.md` (from linear-setup), merge: keep the template's `@AGENTS.md` line and add `@PROJECT.md`.

## 3. Make it the project's own (names only)

- Root `package.json`: `name` → repo name, `description` → one line about the project.
- `README.md`: replace the title and intro with the project's. Keep the setup and scripts sections.
- `studio/sanity.config.ts`: change the `'Sanity Studio'` title fallback to the project name.
- Keep the "Not live yet" section in `AGENTS.md`; it's accurate for a new project.

Don't touch brand, fonts, palette or sections. That's frontend work.

## 4. Git and GitHub

1. Check `.gitignore` ignores `.env` and `.env.*` (the template does).
2. `git init -b main`, then make the first commit: `Start from <template repo name> template (<sha>)`.
3. After confirming, create the repo and push: `gh repo create <owner>/<repo> --private --source=. --remote=origin --push`.
4. Verify:
   - `gh repo view <owner>/<repo> --json visibility,owner,url` shows `PRIVATE` and the right owner
   - `git remote -v` points only at the new repo, with no template remote

## 5. Install dependencies

`npm install` at the root (npm workspaces; the template pins `packageManager`). Report peer-dependency or engine warnings rather than ignoring them, and fix any that block a step later on.

## 6. Sanity project

Run these from `studio/`.

1. Log in. Check with `npx sanity projects list`; if not logged in, ask the user to run `! npx sanity login`.
2. **Project:** create it (after confirming) in the chosen org, or pick the existing one. Record the project ID.
3. **Dataset:** create `production` if it doesn't exist. Private is fine, since the frontend reads with a token.
4. **CORS origins:** `http://localhost:3000` *with credentials* (the Presentation tool needs it), and `http://localhost:3333` if it isn't there. Add the production origin later, at deploy.
5. **Tokens:**
   - a **Viewer** token for the frontend → `SANITY_API_READ_TOKEN`
   - a **Deploy Studio** token for GitHub Actions → `SANITY_AUTH_TOKEN`
   If the CLI can't create a token with the right role, send the user to sanity.io/manage → project → API → Tokens and have them paste it straight into the file or secret, not into chat.

## 7. Env files

From the examples:
- `frontend/.env.local` (from `frontend/.env.example`): project ID, dataset, `SANITY_API_READ_TOKEN`, and `SANITY_REVALIDATE_SECRET` set to `openssl rand -hex 32`.
- `studio/.env` (from `studio/.env.example`): project ID, dataset, preview URL `http://localhost:3000`, studio host.

Then check that `git status` doesn't list either file and that `git check-ignore` matches both.

## 8. Deploy the Studio

1. After confirming: `npm run deploy --workspace=studio`.
2. The first deploy prints an `appId`. Add it under `deployment` in `studio/sanity.cli.ts`, as that file's comment says, so later deploys don't prompt.
3. Set up the auto-deploy workflow (`.github/workflows/deploy-studio.yml`):
   - `gh secret set SANITY_AUTH_TOKEN` (pipe the value in; don't echo it)
   - `gh variable set SANITY_STUDIO_PROJECT_ID`, `SANITY_STUDIO_STUDIO_HOST`, `SANITY_STUDIO_DATASET`
   - Leave `SANITY_STUDIO_PREVIEW_URL` unset until the site is hosted (the deploy skill sets it), and note that in PROJECT.md.

## 9. Verify

Every check must pass. Report each result:
- `npm run type-check` and `npm run lint` pass.
- Start `npm run dev` in the background, then:
  - `curl -s -o /dev/null -w '%{http_code}' http://localhost:3000` returns 200
  - the same for `http://localhost:3333`
  - the dev logs show no Sanity errors (bad project ID, 401, CORS)
  An empty dataset is expected; the template's onboarding screen counts as a pass.
- The deployed Studio URL responds.
- `git ls-files | grep -E '\.env($|\.)' | grep -v example` prints nothing.
- Stop the dev servers you started.

## 10. Commit, push, record

1. Commit the `appId` and any other changes, then push. After the push, check the "Deploy Studio" Actions run (`gh run list --limit 1`) and report whether it passed.
2. Update `PROJECT.md`:
   - **Links:** the repo URL, the Sanity project ID with its sanity.io/manage link, and the Studio URL.
   - **Decisions:** add the template SHA and the Sanity org, plus anything decided during setup.
3. Commit and push PROJECT.md.
4. Linear (skip if there's no Linear project in PROJECT.md or the Linear tools aren't available): find the project's "Repo setup" issue. Add a comment listing the repo, the Sanity project and the Studio URL, and mark it Done.

## 11. Report

Summarize what was created (repo, Sanity project, Studio URL), the verification results, and what's next: brand/fonts/sections (frontend work), then `/deploy` for hosting, which isn't built yet.
