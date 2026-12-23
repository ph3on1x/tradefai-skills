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

- `schema`: `3`. If it is anything else, stop and get the newer version of this skill.
- `as_of`: when the bar ended, an ISO time with the New York offset. A turn acts on an `as_of` it has not seen. The
  snapshot does not change between scans.
- `market`:
  - `indexes`: `SPY` (the S&P 500) and `RSP` (its equal-weight version), each with `day_change_pct`,
    `five_session_change_pct`, `vs_daily_ema50_pct` and `vs_daily_ema200_pct`. These compare the close of the `as_of`
    bar with the previous session's close, with the close five sessions earlier, and with the daily EMAs as of the
    previous session's close.
  - `earnings_through`: the last date (`MM-DD`) the earnings calendar covers.
  - `unavailable`: the reason for each part that could not be used; that part is null. Treat a missing part as
    evidence you lack, neither bullish nor bearish.
- `sectors`: the snapshot's tickers by GICS sector, one entry per sector in the order `tickers` follows: sectors by
  name, then the tickers without one (`name` null), and by symbol within each. Each entry gives the sector's
  `tickers`, and how many of them have an `active` long (`tickers_long`) and short (`tickers_short`) setup. `sectors`
  is null when the sector data is unavailable (see `unavailable`); the tickers are then in symbol order.
- `tickers`: every ticker with an `active` setup, grouped by sector in the order of `sectors`, each with:
  - `symbol` and `sector` (GICS).
  - `earnings`: the next report date listed (`MM-DD`), or null when the calendar lists none through
    `earnings_through`. When `earnings_through` is null the calendar is unavailable, so a null `earnings` means
    unknown.
  - `setups`: the fields the skill's Setups section defines, but for `as_of_now`, `reward_to_risk_range_at_call`,
    `reward_to_risk_range_now` and the price range of `confirmation_bars`, which you compute from your broker's hourly
    bars (see below).
  - `pivots`: the confirmed swing pivots of the last 70 hourly bars through `as_of`, or from the first bar of the
    earliest box among the ticker's setups when that is earlier, never more than 210 bars back; oldest first, each
    `[bar opening time, price, level, side]`.
  - `indicators` on hourly bars at `as_of`: `atr14` (Wilder), `rsi14` (from the simple averages of the last 14 gains
    and losses), `ema20`, `ema50`.
  - `daily`: `atr14`, `ema50` and `ema200` on daily bars, as of the close of the last session before `as_of`'s.

  An indicator is null when its history is too short. When the ticker's data lacks the `as_of` bar, every
  indicator and daily value is null and so is `pivots`; `pivots` is also null when its pivots give no sides.

Times other than `as_of` are New York wall time, `MM-DD HH:MM`, and name a bar by its opening. Hourly bars open at
09:30, 10:30 … 15:30; the last one is half an hour long. Prices are on each symbol's current split scale. The snapshot
has no candles and no account: take the hourly bars, the last price and your positions from your broker.

Compute a setup's `as_of_now` from the close of the `as_of` bar, `last`:

- bars since the extreme: the hourly bars after `prior_swing.extreme_bar`, through the `as_of` bar;
- bars until the box ends: the hourly bars after the `as_of` bar, through `swing_end_box_80pct.last_bar`, or 0;
- the share of the prior swing taken back, in %: `100 * (last - stop_price) / (prior_swing.start_price - stop_price)`.

Compute its reward to risk as `(level - close) / (close - stop_price)` at `target_price` and at the box's far edge, for
a long and a short alike: `reward_to_risk_range_at_call` with the close of its `call_bar`, `reward_to_risk_range_now` with
`last`. An end has no value once that close is at or past its level, and the range none once it is at or through
`stop_price`.

## A turn

One turn per new `as_of`, during the session:
1. Read the snapshot, your broker's account, and the last hourly bars of every ticker you hold or consider.
2. Decide per ticker, by the skill: `enter`, `adjust`, `close`, `hold`, `skip`, or watch a setup until a later turn.
3. Send the orders, then write your notes: a rationale per ticker and the journal.

A setup leaves the snapshot once it is no longer `active`. So record every setup you enter: its `id`, `direction`,
`call_bar`, `stop_price`, `target_price` and `swing_end_box_80pct`. Afterwards, apply the status rule from the skill's
Setups section to your broker's hourly bars. Those bars can differ slightly from tradef.ai's, so near a level the
status you compute can differ from the one tradef.ai would show. A position keeps its setup's rules after the setup
leaves the snapshot.

## Orders

| Decision | Orders |
|----------|--------|
| `enter` | A market order for `qty` whole shares in the setup's direction (buy for `long`, sell short for `short`). Attach a stop order at the setup's `stop_price` and, with a `target`, a limit order at it, both closing the position: a bracket or OCO order where the broker has one. |
| `adjust` | Replace the position's stop and target orders with the new prices; a null target cancels the target order. Every adjustment keeps a stop. |
| `close` | Cancel the position's exit orders, then exit the whole position at market. |
| `hold` | Nothing; check that the stop order is still live. |
| `skip` | Cancel an entry that has not filled; if shares have filled, protect them with a stop, or close them. For a position, nothing: it keeps its exits. |

Before sending:
- Check the sides. A long's stop must be below the last price and its target above it; a short's are the other way
  round. A broker refuses an order that is already crossed.
- New orders go out only while the market is open and more than 5 minutes before the close (13:00 New York on
  early-close days). Do not carry an `enter` or `close` decided after that into the next session: the next session's
  snapshots bring setups that are still `active` back.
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
