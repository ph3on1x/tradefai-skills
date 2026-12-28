# Changelog

Every change to the trading skill that reaches its users. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html):

- MAJOR: an agent has to change how it uses the skill, such as the setup data it reads;
- MINOR: new or changed trading guidance;
- PATCH: wording that changes no decision.

Each version is released as the tag `trading-vX.Y.Z`, with its section as the release notes.

## [8.2.0] - 2026-12-28

### Changed

- Decision record v3 places the assessment before the action. The application supplies the entry stop,
  plan exits and invalidation direction. Use `adjust_stop` only when replacing exits.
- The journal separates current market and exposure observations from an optional, tentative hypothesis.
- Judge each ticker independently. Weigh the potential payoff without requiring a minimum ratio or another bar.
  Keep tentative lessons in the journal from becoming entry requirements.
- Decision record v2 combines the arguments for and against an entry in one verdict. The assessment and plan now
  carry the full rationale. The separate driver, evidence and missing-context fields are gone.
- Decision record: the assessment of a flat ticker without an active setup is now `no_active_setup`, before `setup_status`.
  Models took the old name for any setup and then had no place left for the score.

## [8.0.2] - 2026-12-28

The skill itself is unchanged.

### Changed

- `references/operating.md`: the public snapshot (`schema` 6) now holds every field tradef.ai's own traders read, the last
  close, the last sessions and the last hourly candles included, so nothing has to be computed from a broker's bars.

## [8.0.1] - 2026-12-28

The skill itself is unchanged.

### Changed

- `references/operating.md`: the public snapshot now has the setup fields of 8.0.0 (`schema` 5), and the guide says how to
  compute the rest from a broker's bars. `sectors`, `indicators`, `pivots` per ticker and the screener's forecast are no
  longer in it.

## [8.0.0] - 2026-12-28

The setup data changes: fewer fields, each in the unit a decision needs, and the chart in numbers. In simulated trading
this version has not been tested yet.

### Added

- `daily`: the last ten sessions and the longer run. `chart`: the last eight hourly candles, the volume at the extreme,
  the latest pivots, and what stands between the last close and the target.

### Changed

- Setups: described by the size of the move before, measured in daily ranges and against the market, by the distance to
  the stop in daily ranges, and by the box as `box`.

### Removed

- The setup fields `prior_swing`, `confirmation_bars`, `reward_to_risk_range_at_call`, `reward_to_risk_range_now` and
  `screener_forecast`, and their descriptions.
- The sections "Pivots" and "Running your own account". Outside tradef.ai's traders, `references/operating.md` still says
  how to run an account.

## [7.0.0] - 2026-12-28

Rewritten around four actions and a written plan. In simulated trading it has not been tested yet.

### Added

- The four actions: `enter`, `skip`, `adjust` and `close`, with the actions open to a ticker in each state.
- No position: five questions to answer for each setup, and a score from 0 to 100; 60 or more is an entry.
- The plan: every entry names its stop, its target, what should happen by when, and the hourly close that proves it wrong.
- A position: seven steps to read each turn against the plan. A trader may now move the stop toward the price, move or
  remove the target, and close early for a named reason.
- Decision record: the parts every rationale has, for each action.

### Changed

- Stop, size and target of an entry: risk is a share of equity kept from trade to trade; the target may lie off
  `target_price`.
- `references/operating.md`: a close keeps the protection live where the broker can link the orders, and one that was not
  carried out is asked for again next turn.

### Removed

- The actions `hold` and `watch`: `skip` leaves a position as it is, and a skipped setup does not come back.
- The figures of past calls, one of which came from crypto.

## [6.0.0] - 2026-12-25

### Removed

- Earnings dates: the snapshot no longer carries them (`earnings`, `market.earnings_through`; its `schema` is `4`), and
  an earnings date is no longer a reason to close. Listed dates often went missing in the last days before the report,
  and past trades held across a report did no worse on average, though their results varied more.

### Changed

- Stop and target: a price that opens past the stop fills beyond it, so a trade held overnight can lose more than the
  risk it was sized for.

## [5.0.0] - 2026-12-23

### Added

- Setups: `reward_to_risk_range_now`, the reward to risk from the last close: what an entry pays now, also on a setup
  called on an earlier bar.
- `references/operating.md`: how to compute it.

### Changed

- Setups: `reward_to_risk_range` is `reward_to_risk_range_at_call`. An end is null once the call bar's close is at or
  past its level, instead of the whole range.
- Judging setups: decide on the range now; the one at the call shows how the setup has changed since.

## [4.0.0] - 2026-12-23

### Added

- Judging setups: reward to risk is read as a range, from the reward at `target_price` to the reward at the box's far
  edge. A small low end alone is no reason to skip and a large high end alone no reason to enter; a rationale that
  uses reward to risk gives both ends and where in the range the trade is expected to exit.

### Changed

- Setups: reward to risk is one field of the setup, `reward_to_risk_range`, measured from the close of `call_bar` and
  fixed at the call, instead of two values in `as_of_now` measured from the last close.
- `references/operating.md`: how to compute `reward_to_risk_range` from your broker's bars.

## [3.0.0] - 2026-12-21

### Added

- Setups: `prior_swing`, the move the call expects to reverse; `confirmation_bars`, what price and the market did
  between the extreme and the call; in `screener_forecast`, the chances of how far and how long the new swing runs,
  and the first of the two reads of whether the extreme holds; and `as_of_now`, the setup at the last close: the bars
  gone and left, how much of the prior swing is taken back, and the reward to risk that is left.
- Judging setups: a setup is judged as a whole and no field decides alone; how the forecast chances compared with what
  happened; and that a high second read and a small reward come together.
- `references/operating.md`: how to compute `as_of_now` from your broker's bars.

### Changed

- Setups: full names. `level` is `swing_size`, `stop` is `stop_price`, `target` is `target_price`, `price` and `time`
  are `swing_end_box_80pct`, and `hold` is the second read in `screener_forecast.chance_extreme_holds_pct`, in %.
  Every bar is named by its opening: `call_bar` replaces `called_at`, and the box gives its first and last bar.
- `references/operating.md`: the snapshot is `schema` `3`: the setup fields above, named values in `market.indexes`,
  and `tickers_long` and `tickers_short` in `sectors`.

### Removed

- Setups: `strength`, `tier`, `reference`, `max_target` and `reward_risk`. The second read, the first read, the box's
  far edge and `as_of_now` say the same.
- Judging setups: the results by band of `hold` and of `reward_risk`: no band's mean result was clear of zero.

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
