# <Agent name>

<What it does, in two sentences, for the client.>

## What you need

- An AI coding tool that reads `AGENTS.md`: Claude Code, Codex, Cursor, Gemini CLI, or GitHub Copilot.
- The tokens listed in `.env.example`, which we send you separately.

## Setup

1. Put this folder where you keep the files the agent will work on, or open it as your workspace.
2. Copy `.env.example` to `.env`, fill in the values, and load them into your shell (or set them in your tool's environment settings).
3. Open the folder in your AI tool and ask: "<example prompt>".

| Tool | Reads instructions from |
|---|---|
| Claude Code | `CLAUDE.md` → `AGENTS.md`; skills via `skills/` |
| Codex, Cursor, GitHub Copilot | `AGENTS.md` |
| Gemini CLI | `GEMINI.md` → `AGENTS.md` |

## Privacy

Your files are processed on your computer. The agent sends only the fields listed in each skill to our services, authenticated with your token.
