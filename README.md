# agents-hub

Client-facing AI agents and skills we build and ship to clients.

Each skill installs on its own, in the AI tool the client already uses.

Each agent is a portable bundle (instructions, skills, configuration) that a client opens in the AI tool they already use, such as Claude Code, Codex, Cursor, Gemini CLI or GitHub Copilot. The agent runs on the client's machine and works on the client's data there. When it needs one of our server-side helpers, it calls it through a skill from this repo. The server-side helpers themselves live in [`agent-tools`](https://github.com/centerautomation-ai/agent-tools).

## Repository layout

```
agents/<agent-name>/  One portable bundle per client agent
agents/_template/     Starting point for a new agent
specs/<agent-name>.md One spec per agent
skills/<bucket>/<skill>/  Client skills, grouped by business area
.claude-plugin/        Plugin marketplace: one plugin per skill
docs/agents/          Config for engineering skills (issues, triage, domain docs)
.claude/skills/       Skills for working on this repo (not shipped)
AGENTS.md             Conventions and agent instructions (read this before contributing)
CLAUDE.md             Claude Code entry point; imports AGENTS.md
.gemini/settings.json Gemini CLI entry point; loads AGENTS.md
```

## Skills

Shipped skills, by bucket:

| Bucket | Skills |
|---|---|
| [finance](skills/finance/README.md) | `currency-rates` |

Not shipped: [in progress](skills/in-progress/README.md), [deprecated](skills/deprecated/README.md).

## Installing a skill

Replace `<skill>` with the skill's name. Each skill's README lists the environment variables to set afterwards.

**Claude Code** (updates itself when we release a new version):

```bash
claude plugin marketplace add centerautomation-ai/agents-hub
claude plugin install <skill>@centerautomation
```

**Codex** (updates itself at startup):

```bash
codex plugin marketplace add centerautomation-ai/agents-hub
codex plugin add <skill>@centerautomation
```

**Any other agent** (Cursor, GitHub Copilot, Gemini CLI, Windsurf, and more), as editable files you update by hand:

```bash
npx skills@latest add centerautomation-ai/agents-hub --skill=<skill>
```

Update with `npx skills@latest update <skill>`.

Use one route per tool. Installing the same skill through two routes loads it twice.

## Agents

| Agent | Status | Description |
|---|---|---|
| _none yet_ | | |

## Adding an agent or a skill

Follow [.claude/skills/agent-authoring/SKILL.md](.claude/skills/agent-authoring/SKILL.md).
