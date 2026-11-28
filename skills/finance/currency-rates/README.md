# currency-rates client skill

This skill teaches a client's agent to get official TCMB exchange rates for foreign-currency receipts from our `currency-rates` service, and to convert amounts to TRY with an audit trail.

| File | For |
|---|---|
| `SKILL.md` | The skill. It uses the open [Agent Skills](https://agentskills.io) format, which Claude and OpenAI Codex both load. |
| `openapi.json` | The API as OpenAPI 3.1, for agents that take tool definitions instead of skills, such as OpenAI function calling, GPT Actions or the Claude API. |
| `README.md` | This file: installing and configuring the skill. Agents don't need it. |

The folder holds no secrets. Each client gets its own token from us.

## 1. Give the agent the token

The agent reads the token from the environment variable `CURRENCY_RATES_TOKEN` and only ever references it as `$CURRENCY_RATES_TOKEN`. Keep it in user-level config, never in a repository or a chat.

- **Claude Code:** add it to `~/.claude/settings.json` under `env`. That file is user-level and never committed.

  ```json
  { "env": { "CURRENCY_RATES_TOKEN": "car_…" } }
  ```

- **Codex and other agents:** export it in the shell profile the agent starts from, for example `export CURRENCY_RATES_TOKEN=car_…` in `~/.zshrc`.

`CURRENCY_RATES_URL` optionally overrides the endpoint. The default is `https://currency-rates.centerautomation.workers.dev/rates`.

## 2. Install the skill

Plugin name: `currency-rates`. Install it with the commands in [Installing a skill](../../../README.md#installing-a-skill).

To install by hand instead, copy this folder and keep its name, `currency-rates`: it must match `name` in `SKILL.md`.

| Agent | User level (all projects) | Project level |
|---|---|---|
| Claude Code | `~/.claude/skills/currency-rates/` | `.claude/skills/currency-rates/` |
| OpenAI Codex | `~/.agents/skills/currency-rates/` | `.agents/skills/currency-rates/` |

**Network access:** the agent must be able to reach `currency-rates.centerautomation.workers.dev` over HTTPS.
- Claude Code asks before running `curl` unless allowed.
- Codex sandboxes can block network access. Allow this domain in its sandbox settings.

**Claude.ai and the Claude apps aren't supported yet.** Uploading the folder as a ZIP works, but there's no safe place for the token: it would have to be pasted into the chat. Code execution there also reaches only package registries by default, so an admin would have to allowlist the domain.

## 3. Check it

Ask the agent: "What TCMB USD rate applies to a receipt dated 2026-11-02?" It should call the service and answer `49.7747`, from bulletin `2026/204` announced on 2026-10-30.

## Using openapi.json instead of the skill

For an agent built on an LLM API, register one tool from `openapi.json`:

- **Name:** `getRates`.
- **Parameters:** the `RatesRequest` schema.
- **Description:** the operation's `description`.

When the model calls it, your code sends the `POST /rates` request with `Authorization: Bearer <token>` and returns the JSON array to the model. Put the conversion and error-handling rules from `SKILL.md` in the system prompt.

GPT Actions can import `openapi.json` directly, with bearer authentication.
