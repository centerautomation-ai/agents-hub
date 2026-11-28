---
name: agent-authoring
description: Rules for writing client agents (`agents/`) and client skills (`skills/`). Load before creating or editing an agent or a client skill, or reviewing a change to either.
---

# Agent authoring

A client agent is read by an unknown AI tool from an unknown vendor, run by a client who did not
write it. Write for that reader: plain Markdown, explicit steps, nothing that only one vendor
understands.

## Creating an agent

1. Write `specs/<name>.md` from `specs/_template.md`. Done when users, scope, the skills it uses
   (bundle or root `skills/`), and the environment variables are all named.
2. Copy `agents/_template/` to `agents/<name>/` and replace every `<placeholder>`.
3. Add a row to the **Agents** table in the root `AGENTS.md`.

## Creating a standalone skill

1. Create `skills/<bucket>/<name>/` with `SKILL.md` and a client `README.md`: what it does, its
   plugin name with a link to "Installing a skill" in the root `README.md`, and the environment
   variables it reads. Start in `skills/in-progress/` while it is being piloted.
2. Add it to its bucket's `README.md`, one line linked to its `SKILL.md`.
3. Write `specs/<name>.md` when the skill has decisions or open items worth keeping.
4. **Ship it** when ready: move it to its domain bucket, add its `.claude-plugin/marketplace.json`
   entry (shape in "Client skills" in the root `AGENTS.md`) at `version` `1.0.0`, and add it to
   the **Skills** table in the root `README.md`. Done when `claude plugin validate . --strict`
   passes.

## Bundle rules

These rules cover skills in root `skills/` too.

- **`AGENTS.md` is the agent.** `CLAUDE.md` and `GEMINI.md` contain only `@AGENTS.md`. Put any
  vendor-specific hint in the README, never in the instructions.
- **Name every skill.** The bundle's `AGENTS.md` lists each skill by path with its trigger
  ("Before converting a foreign-currency amount, read `skills/currency-rates/SKILL.md`"). Tools
  with skill auto-discovery get it free; the rest follow the pointer.
- **Skills are Agent Skills.** `SKILL.md` with `name` (matching the folder, unique across all buckets) and a
  one-line `description` that leads with the trigger. Supporting files sit beside it.
- **Steps end on a completion criterion** the agent can check ("every receipt has a TRY amount or
  an open question").
- **Tokens by name only.** Read secrets from environment variables, refer to them as `$VAR_NAME`,
  and list each one in `.env.example` with an empty value. When a variable is empty, the agent
  stops and asks the client.
- **Report gaps.** When a source can't provide a value, the agent reports the gap; it never fills
  it from memory.
- **Client data stays local** apart from documented calls to our tools.
- **Skill placement** follows "Where a skill lives" in the root `AGENTS.md`. A shared skill (root
  `skills/`) is listed in the spec and README, never copied into the bundle by
  hand. A root `skills/` skill works without any agent: it names no single agent and states its own
  setup and environment variables.

## Before reporting done

- Every rule above holds for the changed bundle.
- Every path the bundle's `AGENTS.md` points at exists in the bundle, or is a shared skill listed in the spec.
- `.env.example` lists every variable the instructions mention, and nothing else.
- The spec and the root `AGENTS.md` table match the bundle.
- A changed root `skills/` skill still fits every agent whose spec lists it, and its README
  matches its setup.
- A changed shipped skill has a bumped `version` in `.claude-plugin/marketplace.json`.
- `.claude-plugin/marketplace.json` has one entry per skill in the domain buckets, and its
  `source` matches the skill's folder; `claude plugin validate . --strict` passes.
- Bucket READMEs and the root README **Skills** table list exactly the skills on disk.
