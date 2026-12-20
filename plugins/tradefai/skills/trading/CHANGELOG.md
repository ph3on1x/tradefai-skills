# Changelog

Every change to the trading skill that reaches its users. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html):

- MAJOR: an agent has to change how it uses the skill, such as the setup data it reads;
- MINOR: new or changed trading guidance;
- PATCH: wording that changes no decision.

Each version is released as the tag `trading-vX.Y.Z`, with its section as the release notes.

## [2.0.2] - 2026-12-18

### Changed

- `references/operating.md`: a ticker's `pivots` cover the last 70 hourly bars, or from the first bar of the earliest
  box among its setups when that is earlier, never more than 210 bars back, instead of the last 210 bars. The `schema`
  stays `2`.

## [2.0.1] - 2026-12-18

### Added

- `references/operating.md`: the snapshot's `sectors`, its tickers by GICS sector, each sector with how many have an
  active long and short setup; `tickers` follow the same order. The `schema` stays `2`.

## [2.0.0] - 2026-12-18

### Added

- Setups: `hold`, the screener's calibrated chance that the call's extreme holds, with how far it ran above the
  outcome; `tier`; `reference`, the call bar's close; `max_target`; and `reward_risk` to `target` and to `max_target`.
- Judging setups: the record of the live calls made from 21 October to 17 December 2026 and ended by then, by
  `hold` and by reward to the target, each to 2 decimals as the setups give them and beside random entries with the
  same levels, and what it can and cannot show.

### Changed

- Setups: `level` reads `minor` or `major` (was `L1` or `L2`), as the site names the swing; the pivot levels read L1
  minor, L2 major, L3 larger still. `strength` states its scale and that its confirming score reads the call bar's
  distances to `stop` and `target`.
- Figures from the screener's earlier detector are named as such; the rate of reaching `target` and of five misses in
  a row come from the live calls.
- `references/operating.md`: the snapshot is `schema` `2`, for the setup fields above, and its setups carry no `chart`.
- Setups: every call is a reversal two bars past its extreme, so at the call price usually still sits on the far side
  of its hourly averages.
- Wording tightened in Setups and in Stop and target; no rule changed.

### Removed

- `references/operating.md`: each setup's `chart`, the trendlines, channels and triangles fixed rules found.

## [1.1.0] - 2026-12-16

### Changed

- Add-on for Kimi 1.0.0: Sized from the risk to its stop alone, a position grows as its stop nears the price, so the setup with the nearest stop becomes the largest position in your book. A stop does not cap a gap: what a gap costs scales with the position's whole value, and a gap across the market reaches every position on its side at once. Before each entry, add its value to that of all your positions, long and short, and choose `qty` seeing both the risk to its stop and that total against your equity.

## [1.0.0] - 2026-12-13

### Added

- The trading skill: what a setup and its fields are, the pivot levels, judging a setup by the room left to its box,
  the stop and target policy, earnings, and what a run of losses means, with the figures from the screener's past
  calls.
- `references/operating.md`: running your own account with the skill: tradef.ai's public snapshot of the active
  setups, a turn, the broker orders for each decision, and the limits to agree first.
