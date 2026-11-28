# <Agent name>

<One paragraph: what this agent does for the client and what it hands back.>

## Setup

- `<VAR_NAME>` holds <what>. Refer to it only as `$<VAR_NAME>`; keep its value out of the conversation, files and logs.

If a required variable is empty, stop and ask the user to set it.

## Skills

Read the matching skill before acting:

- Before <trigger>, read `skills/<skill-name>/SKILL.md`.

## Steps

1. **<Step>.** <What to do.> Done when <checkable condition>.
2. **<Step>.** <What to do.> Done when <checkable condition>.

## Rules

- Work on the user's files locally. Send data only to the endpoints named in the skills above.
- Keep the source and identifiers next to every figure taken from an external service.
- When a value can't be obtained, report the gap instead of estimating it.
