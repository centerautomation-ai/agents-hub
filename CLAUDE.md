@AGENTS.md

## Claude Code

- AGENTS.md is the single source of truth. Put shared instructions there, not here. Add only Claude-specific notes to this file.
- Use plan mode for design discussions, and don't write files until asked.
- Model tiers (see AGENTS.md): the main session runs on Opus. `Plan` subagents are fine. When spawning subagents, set `model` explicitly: `sonnet` for implementation, `haiku` for `Explore` and other scouting.
