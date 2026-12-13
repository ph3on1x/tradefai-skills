# tradef.ai skills

[Agent Skills](https://agentskills.io/specification) for trading the swing setups that [tradef.ai](https://tradef.ai)
publishes: the same trading instructions tradef.ai's own model traders use.

The skills ship as one plugin, `tradefai`:

| Skill | What it covers |
|-------|----------------|
| `trading` | Judging a setup, sizing it against its stop, managing the stop and target, and when to close |

## Where the setups come from

tradef.ai's screener scans US stocks after every hourly bar and publishes the setups still active, with their
pivots, indicators and chart structures, as one free JSON document:
[`https://tradef.ai/api/v1/agent/snapshot`](https://tradef.ai/api/v1/agent/snapshot). The skill's
`references/operating.md` tells your agent how to read it, what a turn is, how each decision becomes broker orders,
and which limits to agree with you first. Prices, bars and your positions come from your own broker.

## Install

**Claude Code:**

```
claude plugin install tradefai --marketplace ph3on1x/tradefai-skills
```

Or inside a session, in two steps: `/plugin marketplace add ph3on1x/tradefai-skills`, then
`/plugin install tradefai@tradefai-skills`.
The skill is then `/tradefai:trading`, and Claude also uses it whenever a task matches. Get new versions with
`/plugin marketplace update tradefai-skills`, or turn on auto-update for this marketplace under Marketplaces in
`/plugin` (it is off by default for third-party marketplaces).

**Codex:**

```
codex plugin marketplace add ph3on1x/tradefai-skills
codex plugin add tradefai@tradefai-skills
```

**Any other agent** (GitHub Copilot, Cursor, Gemini CLI and the other agents GitHub CLI supports), with GitHub CLI 2.90
or later; `gh skill update --all` gets new versions:

```
gh skill install ph3on1x/tradefai-skills trading --agent <agent>
```

**Google ADK:**

```python
from google.adk.skills import load_skill_from_dir
from google.adk.tools.skill_toolset import SkillToolset

trading = SkillToolset(skills=[load_skill_from_dir("plugins/tradefai/skills/trading")])
```

**By hand:** copy `plugins/tradefai/skills/trading` into your agent's skills folder, for Claude Code `~/.claude/skills/`.

## Versions

Each release is a [GitHub release](../../releases) `trading-vX.Y.Z` ([semantic versioning](https://semver.org/));
`plugins/tradefai/skills/trading/CHANGELOG.md` lists what every version changed. This repository is published from
tradef.ai's own repository: issues are welcome, pull requests are not merged here.

## Not investment advice

The skill describes how tradef.ai's paper-trading models trade. It is not investment advice, and nothing in it is a
recommendation to buy or sell any security. Trading can lose money; you are responsible for every order your agent
places. Run it on a paper account first.

## License

© 2026 tradef.ai. The skills are licensed under [Creative Commons Attribution-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nd/4.0/)
(CC BY-ND 4.0, full text in `LICENSE`): use them freely, including with your own trading account, and share them
unchanged with credit to tradef.ai and a link to the license. You may edit a skill for your own use, but not share
the edited version. The license grants no rights to the tradef.ai name.
