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

- `schema`: `6`. If it is anything else, stop and get the newer version of this skill.
- `as_of`: when the bar ended, an ISO time with the New York offset. A turn acts on an `as_of` it has not seen. The
  snapshot does not change between scans.
- `market`: the S&P 500 (`sp500`) and its average stock (`average_stock`). One that could not be read is missing: evidence
  you lack, neither bullish nor bearish.
- `tickers`: every ticker with an `active` setup: its `symbol`, `sector` (GICS) and `last_close`, the close of the `as_of`
  bar, its `daily`, and its `setups`, with the fields the skill's Setups section defines and a `chart` each.

This is what tradef.ai's own traders read, field for field, without an account. The fields the skill does not define:

- `market`: how the S&P 500 and its average stock moved today and over 5 sessions, in %. Above 0 the market rose: that is with a long and against a short.
- `daily_atr_pct`: the average daily range of the last 14 days, in % of the price; it turns daily ranges into %. Usually 1.9 to 3.2.
- `price_vs_50_day_average_daily_atr`: how many daily ranges the price is above (+) or below (-) its 50-day average. Usually -1.3 to 2.0.
- `bars_until_box_ends`: the hourly bars left until the box's last bar. Usually 19 to 44.
- `swing_before_daily_atr`, `swing_before_bars`: the size, in daily ranges, and the length, in hourly bars, of the move that the setup expects to
  reverse. Usually 1.2 to 2.7 and 7 to 24.
- `own_swing_before_pct`: that move in %, less the S&P 500's over the same bars: the part the market did not make; its sector
  may still have made it. Counted in the direction of that move, up or down: below 0 when the market moved more. Usually 2.4 to 6.6.
- While a setup is `active`, a long's stop lies below the last close and its target above it; a short's stop above,
  its target below. A short gains when price falls.
- `stop_distance_daily_atr`: from the last close to the stop, in daily ranges: the risk. Usually 0.57 to 0.93.
- `daily`, for question 4: the last ten sessions and today so far, one row each, `volume_vs_20_sessions` 1 = normal, null today; `change_pct`: how far the
  price has come since the close 5, 20 and 60 sessions ago; the highs, lows and averages of the longer run, and `place_in_6_month_range_pct`: 0 at the
  low of six months, 100 at the high.
- `chart`, the hourly chart in numbers. For question 2: `last_bars`, the last eight hourly candles, `volume_vs_normal` 1 = normal for that hour, and
  `volume_vs_normal_at_extreme`. For question 3: `between_close_and_target`, each level the price has to pass, nearest first, `share_of_way_pct` 0 at the
  last close and 100 at the target; and `last_pivots`, the latest highs and lows where price turned.

"Usually" is the middle half of the screener's calls. A number is null when its history is too short, or when the last close is at or through
the stop.

Times other than `as_of` are New York wall time, `MM-DD HH:MM`, and name a bar by its opening. Hourly bars open at
09:30, 10:30 … 15:30; the last one is half an hour long. Prices are on each symbol's current split scale. The snapshot
has no account and no chart images: take your positions and the current price from your broker.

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
