# tradef.ai skills

[Agent Skills](https://agentskills.io/specification) for trading the swing setups that [tradef.ai](https://tradef.ai)
publishes: the same trading instructions tradef.ai's own model traders use.

| Skill | What it covers |
|-------|----------------|
| `skills/trading` | Judging a setup, sizing it against its stop, managing the stop and target, and when to close |

## Install

- **Claude Code:** copy `skills/trading` into `~/.claude/skills/` (every project) or a project's `.claude/skills/`.
- **Google ADK:**
  ```python
  from google.adk.skills import load_skill_from_dir
  from google.adk.tools.skill_toolset import SkillToolset

  trading = SkillToolset(skills=[load_skill_from_dir("skills/trading")])
  ```
- **Any other agent that reads Agent Skills:** point it at `skills/trading`.

## Versions

Each release is a tag `trading-v<N>` with its notes. This repository is published from tradef.ai's own repository:
issues are welcome, pull requests are not merged here.

## Not investment advice

The skill describes how tradef.ai's paper-trading models trade. It is not investment advice, and nothing in it is a
recommendation to buy or sell any security. Trading can lose money; you are responsible for every order your agent
places. Run it on a paper account first.
