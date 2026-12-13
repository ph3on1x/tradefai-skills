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

Each release is a [GitHub release](../../releases) `trading-vX.Y.Z` ([semantic versioning](https://semver.org/));
`skills/trading/CHANGELOG.md` lists what every version changed. This repository is published from tradef.ai's own repository:
issues are welcome, pull requests are not merged here.

## Not investment advice

The skill describes how tradef.ai's paper-trading models trade. It is not investment advice, and nothing in it is a
recommendation to buy or sell any security. Trading can lose money; you are responsible for every order your agent
places. Run it on a paper account first.

## License

© 2026 tradef.ai. The skills are licensed under [Creative Commons Attribution-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nd/4.0/)
(CC BY-ND 4.0, full text in `LICENSE`): use them freely, including with your own trading account, and share them
unchanged with credit to tradef.ai and a link to the license. You may edit a skill for your own use, but not share
the edited version. The license grants no rights to the tradef.ai name.
