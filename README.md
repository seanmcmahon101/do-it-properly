# engineering-judgment

One agent skill for any coding work. It folds [@poteto's three skills](https://x.com/poteto/status/2137630422595231887) (design principles, project goals, empirical research) into a single skill, along with habits from engineers sharing how they work with coding agents.

What it makes the agent do:

- Load the project's own principles, goals and past decisions before choosing anything.
- Work in small, verifiable steps, and put rules into types, lint and tests before prose.
- Test new ideas with the cheapest check that could prove them wrong, and record the verdict.
- Prove a change works, the way a user would run it, before calling it done.
- Leave merging, deploying, production and anything irreversible to you.

## Install

Copy `skills/engineering-judgment/SKILL.md` into your agent's skills folder:

- Claude Code: `~/.claude/skills/engineering-judgment/SKILL.md`
- Codex: `~/.codex/skills/engineering-judgment/SKILL.md`
- Other agents that read `~/.agents/skills`: `~/.agents/skills/engineering-judgment/SKILL.md`

## Licence

MIT
