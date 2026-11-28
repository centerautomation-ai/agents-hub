# AGENTS.md

Instructions and context for any AI coding agent working in this repository (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, and others).

## Purpose

This repository holds the client-facing agents and skills we build and ship to clients. An **agent** is a vendor-neutral bundle (instructions, skills, configuration) that a client opens in their own AI tool and runs locally, on their own data. A **standalone skill** is a single skill a client installs in their AI tool on its own, with no agent around it.

Agents compose skills. When an agent needs something done on our side (for example, an official exchange rate), it uses a client skill from this repo that calls one of our server-side tools over HTTPS. The tools themselves live in the sibling repo `centerautomation-ai/agent-tools`, which is read-only from here: read its specs, never edit it. This repo holds no server code and no secrets.

## Repository layout

```
/AGENTS.md                  This file (canonical instructions for all coding agents)
/.claude-plugin/marketplace.json  Plugin marketplace: one installable plugin per shipped skill
/CLAUDE.md                  Claude Code entry point; imports this file
/.gemini/settings.json      Points Gemini CLI at this file
/.claude/skills/            Skills for working on this repo (not shipped to clients)
/docs/agents/               Config for the engineering skills (issue tracker, triage labels, domain docs)
/specs/<agent-name>.md      One spec per agent (users, scope, decisions, open items)
/skills/<bucket>/<skill>/   Client skills: standalone, or shared by several agents
/agents/<agent-name>/       One portable bundle per client agent
/agents/_template/          Starting point for a new agent; copy it, don't ship it
```

Each agent bundle is self-contained and becomes the root of the client's workspace:

```
agents/<agent-name>/
  AGENTS.md         The agent's instructions (read natively by Codex, Cursor, Copilot)
  CLAUDE.md         `@AGENTS.md` (Claude Code)
  GEMINI.md         `@AGENTS.md` (Gemini CLI)
  skills/<skill>/   Agent Skills (`SKILL.md` + supporting files) owned by this agent
  .env.example      Every environment variable the agent reads, with empty values
  README.md         For the client: what it does, setup per AI tool, required tokens
```

## Conventions

- **Portability:** an agent bundle runs unchanged in any AI tool that reads `AGENTS.md`. Write instructions as plain Markdown. Tool-specific files (`CLAUDE.md`, `GEMINI.md`) only import `AGENTS.md`.
- **Skills:** follow the open Agent Skills format (`SKILL.md` with `name` and `description` frontmatter). The bundle's `AGENTS.md` names each skill and when to read it, so agents without skill auto-discovery still find them.
- **Where a skill lives:**
  - Used by one agent: `agents/<agent>/skills/<skill>/`.
  - Used by two or more agents: root `skills/<bucket>/<skill>/`. When a second agent needs a bundle skill, move it here.
  - Shipped to clients on its own: root `skills/<bucket>/<skill>/` (see **Client skills** below). The same skill can also be shared by agents.
  - Calls one of our server-side tools: same rules. The tool's API contract is its spec in `agent-tools` (`specs/<tool>.md`); the skill follows it.

  A bundle lists every root `skills/` skill it uses in its spec and README; packaging copies them into the bundle's `skills/`. The bundle's `AGENTS.md` points at them as `skills/<skill>/SKILL.md`, their path after packaging.
- **Secrets:** never committed, never written into a bundle. Bundles read tokens from environment variables and refer to them only as `$VAR_NAME`.
- **Client data:** agents process client data locally. Instructions never ask the agent to send client data anywhere except a documented endpoint of our tools.
- **Auditability:** every figure an agent produces from external data keeps its source and enough identifiers to verify it.
- **Working style:** keep explanations brief. In planning discussions, don't write files until asked.
- **Scope routing:** before any implementation or review, follow `.claude/skills/repo-scope-router/SKILL.md`. It applies to every coding agent, not only Claude Code.
- **Agent authoring:** before creating or editing anything under `agents/` or `skills/`, follow `.claude/skills/agent-authoring/SKILL.md`.
- **Model tiers:** match the model to the kind of work.
  - *Planning:* a top-tier model (Claude Opus or another vendor's equivalent). The main or orchestrator session runs on this tier.
  - *Implementation:* a mid-tier model (Claude Sonnet or equivalent).
  - *Scouting* (searching, reading files, gathering context): a light model (Claude Haiku or equivalent).

## Client skills

Root `skills/` follows the layout of `mattpocock/skills`: skills grouped in bucket folders, each skill independently installable.

```
skills/<bucket>/README.md        Lists every skill in the bucket, one line each, linked to its SKILL.md
skills/<bucket>/<skill>/
  SKILL.md                       The skill (Agent Skills format; `name` matches the folder)
  README.md                      For the client: what it does, install, environment variables
  ...                            Supporting files (scripts, references, openapi.json)
```

- **Buckets:** a domain bucket (named after the business area, for example `finance/`) holds **shipped** skills. `in-progress/` and `deprecated/` hold skills that are not shipped.
- **One skill, one plugin.** Every shipped skill has exactly one entry in `.claude-plugin/marketplace.json`, and nothing else does:

  ```json
  { "name": "<skill>", "source": "./skills/<bucket>/<skill>", "description": "<one line>",
    "version": "1.0.0", "strict": false, "skills": ["./"] }
  ```

  `source` pointing at the skill folder makes the plugin contain that skill only. Claude Code and Codex both read this file (verified 2026-11-28: Claude Code 2.1.332, Codex 0.155.1).
- **Versions are per skill.** Installed plugins update only when `version` changes, so bump the skill's `version` (semver) in every change that ships. Moving a skill to `deprecated/` removes its marketplace entry.
- **Install wording** lives in the root `README.md` ("Installing a skill"). A skill's README links there and names its plugin; it doesn't repeat the commands.

## Agents

Each agent's users, scope and decisions live in its spec under `/specs/`. Load only the spec for the agent you're working on.

| Agent | Spec | Summary |
|---|---|---|
| _none yet_ | | |

## Agent skills

### Issue tracker

Issues live in GitHub Issues on `centerautomation-ai/agents-hub`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
