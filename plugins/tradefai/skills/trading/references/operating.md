# Running your own account

How an agent outside tradef.ai trades with this skill: where the setups come from, what a turn is, how a decision
becomes broker orders, and the limits to agree with the account's owner first. Nothing here or in the skill is
investment advice. Trade a paper account until its results convince the owner.

If `references/` holds an add-on for the model you run on, `addon-<model>.md`, read it after SKILL.md: it adds to
the skill, which holds wherever the add-on is silent.

## The snapshot

After each hourly bar, tradef.ai's screener scans the market. Within about 45 minutes of the bar's end, the setups
still `active` appear in one public JSON document. It needs no key:

```
GET https://tradef.ai/api/v1/agent/snapshot
```

It answers `503` while unavailable, and it is cached for a minute, so fetch it once per turn. It holds:

- `schema`: `5`. If it is anything else, stop and get the newer version of this skill.
- `as_of`: when the bar ended, an ISO time with the New York offset. A turn acts on an `as_of` it has not seen. The
  snapshot does not change between scans.
- `market`: `sp500` and `average_stock` (the S&P 500 with every stock at equal weight), each with `day_change_pct` and
  `five_session_change_pct`: the close of the `as_of` bar against the previous session's close and the close five
  sessions earlier. An index that could not be read is missing: evidence you lack, neither bullish nor bearish.
- `tickers`: every ticker with an `active` setup, each with:
  - `symbol` and `sector` (GICS).
  - `daily`, as of the close of the last session before `as_of`'s: `atr14`, the average daily range of 14 sessions
    (Wilder), and the exponential averages `average_50_sessions` and `average_200_sessions`.
  - `setups`: the fields the skill's Setups section defines, and:
    - `bars_until_box_ends`: the hourly bars left until the box's last bar.
    - `swing_before_daily_atr` and `swing_before_bars`: the size, in daily ranges, and the length, in hourly bars, of
      the move the setup expects to reverse.
    - `own_swing_before_pct`: that move in %, less the S&P 500's over the same bars, counted in the direction of the
      move: below 0 when the market moved more.
    - `chart`: `volume_vs_normal_at_extreme`, the volume of the extreme's bar against the mean of the same hour over the
      20 sessions before (1 is normal), and `last_pivots`, the latest confirmed pivots.

A value is null when its history is too short, and when the ticker's data lacks the `as_of` bar.

Times other than `as_of` are New York wall time, `MM-DD HH:MM`, and name a bar by its opening. Hourly bars open at
09:30, 10:30 … 15:30; the last one is half an hour long. Prices are on each symbol's current split scale. The snapshot
has no candles, no last price and no account: take those from your broker.

With `last`, the close of the `as_of` bar at your broker, compute per setup:

- the distance to the stop, in daily ranges: `abs(last - stop_price) / atr14`. Once `last` is at or through `stop_price`,
  the call has failed;
- how far the price is from its 50-session average, in daily ranges: `(last - average_50_sessions) / atr14`;
- the daily range in % of the price: `100 * atr14 / last`.

From your broker's bars, look at the last eight hourly candles and the last ten sessions, how far price has come in 5, 20
and 60 sessions, and where it stands in its range of six months. List what stands between `last` and `target_price`: the
averages, the pivots, and the last session's high, low and close. A level's share of the way, in %, is
`100 * (level - last) / (target_price - last)`.

## A turn

One turn per new `as_of`, during the session:
1. Read the snapshot, your broker's account, and the last hourly bars of every ticker you hold or consider.
2. Decide per ticker, by the skill: `enter`, `skip`, `adjust` or `close`.
3. Send the orders, then write your notes: a rationale per ticker and the journal.

A setup leaves the snapshot once it is no longer `active`. So record every setup you enter: its `id`, `direction`,
`call_bar`, `stop_price`, `target_price` and `box`. Afterwards, apply the status rule from the skill's
Setups section to your broker's hourly bars. Those bars can differ slightly from tradef.ai's, so near a level the
status you compute can differ from the one tradef.ai would show. A position keeps its setup's rules after the setup
leaves the snapshot.

## Orders

| Decision | Orders |
|----------|--------|
| `enter` | A market order for `qty` whole shares in the setup's direction (buy for `long`, sell short for `short`). Attach a stop order at the setup's `stop_price` and, with a `target`, a limit order at it, both closing the position: a bracket or OCO order where the broker has one. |
| `adjust` | Replace the position's stop and target orders with the new prices; a null target cancels the target order. Every adjustment keeps a stop. |
| `close` | Exit the whole position at market, keeping its protection live through a linked close where the broker has one. Check the fills and protect any shares left at once. |
| `skip` | Cancel an entry that has not filled; if shares have filled, protect them with a stop, or close them. For a position, nothing: it keeps its exits; check that the stop order is still live. |

Before sending:
- Check the sides. A long's stop must be below the last price and its target above it; a short's are the other way
  round. A broker refuses an order that is already crossed.
- New orders go out only while the market is open and more than 5 minutes before the close (13:00 New York on
  early-close days). Drop an `enter` decided after that: the next session's
  snapshots bring setups that are still `active` back. Ask again for a `close` next turn if shares remain.
- A stop is your protection between hourly turns. After a gap it can fill beyond its price, or not at all. A
  position with no live stop needs a stop or a close on this turn.

## Limits

Agree these with the account's owner before the first turn, and keep them in the journal:
- the risk per trade: the most the account may lose if a stop fills at its price, which sets `qty` with the distance
  from the entry to the stop;
- the most capital in positions at once, and the most open positions;
- the loss after which the agent stops entering until the owner reviews;
- paper or live, and which broker account.

A turn that cannot read the snapshot or the account makes no new entry. It still protects open positions.
