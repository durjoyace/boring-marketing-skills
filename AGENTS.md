# AGENTS.md

Instructions for coding agents in this repository. Read this first.

## What this repo is

Boring Marketing Skills: 32 marketing skills for Claude Code, Codex, Cursor and other agents, written as Markdown with a few Python and shell helpers. A public fork of boringmarketer/boring-marketing-skills, MIT licensed.

## Stack

Markdown skills (each `SKILL.md` has frontmatter), Python and shell helpers, a Claude Code plugin (`.claude-plugin/`), and GitHub Actions (`.github/workflows/ci.yml`). No package.json.

## Commands

- Install: none. The README installs skills for users with `npx skills add boringmarketer/boring-marketing-skills`.
- Dev: none
- Test: none in the README or package.json. CI (`ci.yml`) runs doctor, unit, install-path, banned-terms, freshness and plugin validation checks.
- Lint: none
- Typecheck: none
- Build: none

## Deploy

Nothing to deploy. The plugin manifests in `.claude-plugin/` are what Claude Code reads.

## Rules

- Never push to the default branch (`main`). Open PRs; don't merge them.
- Secrets come from environment variables only. Never commit a secret value or any `.env*` file.
- No production database changes without the owner (this repo has no database).
- Keep the MIT LICENSE and its copyright notice in any reuse.
- Prefer upstream fixes to diverging here. `crawl_audit.py` and `route.py` are duplicated or large; raise changes upstream.
- Keep the skill count at 32 in the README, marketplace.json and the tree.

## Known open issues

- The fork was one commit behind upstream. `main` is synced to upstream; keep it synced.
- CI has never run on this fork. Expect the freshness check to fail when Actions is enabled.
- The repo description says 31 skills; the README, marketplace.json and tree say 32.
