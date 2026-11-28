---
name: repo-scope-router
description: MANDATORY before every implementation or review in this repo. Route the request to the smallest scope (one agent bundle, one client skill, or repo-wide) and load only that scope's spec, including for obvious and cross-scope requests.
---

# Repository scope router

Pick the scope before deep discovery, even when it seems obvious. Routing is complete only when
every affected agent has a named spec and unrelated specs stay unloaded.

## Route

| Signal | Scope | Load |
|---|---|---|
| `agents/<name>/`, an agent's instructions, skills, or setup | Agent `<name>` | `specs/<name>.md`, plus every root `skills/` skill the spec lists |
| `skills/<bucket>/<name>/`, a client skill in this repo | Client skill `<name>` | the skill folder, `specs/<name>.md` if it exists, plus the spec of every agent that lists the skill |
| A client skill that calls one of our server-side tools | Client skill `<name>` | as above, plus the tool's spec in `agent-tools` (`specs/<tool>.md`), read-only |
| `agents/_template/` | Template | `.claude/skills/agent-authoring/SKILL.md` |
| `.claude-plugin/marketplace.json` entry for one skill | Client skill `<name>` | the skill folder |
| `AGENTS.md`, `CLAUDE.md`, `README.md`, `.claude/`, `.gemini/`, `docs/`, other root files | Repo | `AGENTS.md` conventions only |

Path evidence beats business wording. Don't load every spec by default.

`skills/` and `agents/<name>/skills/` ship to clients. `.claude/skills/` is for working on this repo. Keep them apart.

## Workflow

1. Extract the business area and target agent from the request.
2. Confirm the route with `git status --short` and targeted `ls` or `rg` queries.
3. Read the selected spec(s) completely.
4. State the scope contract below before editing or reviewing.
5. Work only inside that contract. Reroute explicitly if evidence expands the scope.

## Scope contract

- `Scope:` Agent `<name>` | Client skill `<name>` | Template | Repo
- `Primary paths:` exact directories or files
- `Secondary paths:` only the required specs or docs
- `Do not touch:` other agents; secrets and local secret files (`.env*` except `.env.example`);
  the sibling `agent-tools` repo, ever (read it for tool specs only)
- `First commands:` at most three targeted commands that verify the route

## After edits

- Each touched agent or client skill: run the checklist in `agent-authoring` ("Before reporting done").
- Repo scope: review the diff only.
