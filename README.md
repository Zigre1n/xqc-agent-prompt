# xqc agent prompt

**xqc agent prompt** (also called **xqc promt** or **xqc prompt**) is a skill for coding agents that splits independent work across agents and checks the combined result.

## Usage

Install [the skill](SKILL.md) in your agent's skills directory under `xqc-agent-prompt`. In Codex, try this request in a new session.

> Use $xqc-agent-prompt to fix the failing tests. Assign independent failures to separate agents, then run the full suite.

## How it works

- **Swarm everything to the maximum capacity** — Give each available agent independent work with clear ownership.
- **mega cook** — Keep the main task moving and merge the agents' work.
- **overcooked** — Test the result end to end and flag anything still unverified.
