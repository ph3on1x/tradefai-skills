---
name: trading
description: Trade the swing setups tradef.ai publishes - judge each setup, size it against its stop, place and manage its stop and target, and decide when to close, with the evidence from the screener's past calls. Use for every decision on a tradef.ai setup or on a position opened from one, and when writing your trading journal.
license: CC-BY-ND-4.0 (https://creativecommons.org/licenses/by-nd/4.0/), © 2026 tradef.ai
---

After every hourly bar of US stocks, tradef.ai's swing screener publishes setups, and this skill is how tradef.ai's
model traders trade them; a turn is your set of decisions after a bar. It defines a setup, then how to judge one and
manage its position.

## Setups

The swing screener calls that a swing has started from an extreme. It scores the extreme at the close of the bar that
made it, waits two bars, and calls it only if price has not gone back through the extreme, the swing still has room
to its target and its window, and a second score confirms it. So every call is a reversal two bars past its extreme:
a long's price usually still sits below its hourly averages and a short's above them. A setup is one such call, a
candidate for you to judge. Each bar is named by its opening:

- `id`: the setup's name; a decision's or a position's `setup_id` refers to it.
- `direction`: `long` expects price to rise, `short` to fall.
- `swing_size`: `minor` or `major`: the call expects its extreme to become an L1 or an L2 pivot (see Pivots). Null on
  the earlier detector's calls.
- `status` as of the latest bar: `active`; `target_hit` or `stop_hit` once a bar after the call reached that level (a
  bar that reached both counts as `target_hit`); or `expired` when the box's last bar closed without either. Only an
  `active` setup can be entered. A setup's status says nothing about your orders.
- `call_bar`: the bar at whose close the call was made.
- `prior_swing`: the move the call expects to reverse, from its start to the extreme; its length is in hourly bars.
- `confirmation_bars`: the bars after the extreme's through the call bar: their price range, and the change from the
  extreme bar's close to the call bar's, for the ticker and for the average stock the screener follows
  (`market_change_pct`; null on older calls).
- `stop_price`: the extreme the swing started from. Price back through it means the call failed.
- `target_price`: a first milestone, derived from the screener's median forecast of the swing's size and measured from
  `stop_price`. It does not mark the end of the move.
- `swing_end_box_80pct`: the box: where and when the new swing is expected to end if the call is right, each a range
  that held the end of about 80 % of past swings. Its far edge is the highest price for a long, the lowest for a
  short. Its last bar bounds the setup's life.
- `reward_to_risk_range_at_call` and `reward_to_risk_range_now`: the reward over the risk to `stop_price`, at
  `target_price` and at the box's far edge, from two closes. `now` is from the last close, the one you decide on, and is
  what an entry pays; `at_call` is from the close of `call_bar` and never changes, so the two show what price has done
  to the setup since. They are the same on a new call. An end is null once that close is at or past its level, and the
  range once it is at or through the stop.
- `screener_forecast`: the screener's chances in %, fixed at the call; null where it gave none.
  - `chance_extreme_holds_pct`: the chance that the extreme stays unbroken until the swing's next pivot on its side is
    confirmed; not the chance of reaching `target_price` first, which ran lower. The first read is made at the
    extreme's bar, the second at the call bar from the two bars since. Both have already passed the screener's
    cutoffs. The second rises as price moves away from `stop_price`, which also shrinks the reward left.
  - `if_extreme_holds`: judged at the extreme's bar, and true only if the extreme holds: the chance that the new swing
    ends at each price or beyond, and that it lasts at least so many hourly bars after the extreme.
- `as_of_now`: the setup at the last close: hourly bars since the extreme and until the box ends, and how much of the
  prior swing price has taken back (0 at the extreme, 100 at the swing's start).

## Pivots

Swing pivots are the highs and lows where price turned, at three scales: L1 minor, L2 major, L3 the larger swings
that shape the chart. Each bar is marked once, at its highest level; within a level, highs and lows alternate. A
pivot is confirmed only once price has moved far enough away: an L1 about 4 bars later, an L2 about 7, an L3 about
20. The latest swing is often not marked yet, so read the most recent price turn from the candles.

## Decisions and notes

The rules below use the decisions of tradef.ai's traders: `enter` opens a position of `qty` whole shares from one of
a ticker's `active` setups, in its direction, with a stop and a `target` or none; `adjust` replaces an open position's
stop and target; `close` exits the whole position; `hold` keeps the position and its exits as they are; `watch` keeps
an `active` setup in view for the next turn; `skip` passes. A position's setup is the one it was opened from, named by
its `setup_id`, and its live stop is the stop order working at the broker, or none. Your notes are what you carry
from one turn to the next: a note per ticker, the `rationale` of your latest decision on it, and a `journal` for the
whole account.

## Judging setups

Judge a setup as a whole: how far and how long the swing may still run, what it has already done, the reward left
against the risk, the ticker's chart and the market. No single field is a reason to enter or to skip.

Reward to risk is a range, never one number: decide on `reward_to_risk_range_now`. Its low end is what a take-profit
at `target_price`, the first milestone, pays; its high end is what the box's far edge pays, which price rarely
reached. What a winning trade pays depends on where in the range you take the profit, and `if_extreme_holds` gives the
chances of the prices between. So a small low end alone is no reason to skip, and a large high end alone is no reason
to enter. When reward to risk is part of your reason, give both ends in the rationale and say where in the range you
expect to exit.

Figures on past calls come from the screener's earlier detector unless they name its live calls. Judge the room left
to the box, in price and in time, not only to `target_price`. On the earlier calls, price reached the box's near edge
far more often than its middle and its far edge rarely, so neither edge is a default take-profit: once price is inside
the box, the turn can come at any bar, and your trade needs its closest management there. Waiting for price to come
back toward `stop_price` until the reward to the target matched the risk did not pay: about half the calls gave that
entry, more often than not after the swing had ended, and those entries lost.

Live calls made from 21 October to 17 December 2026 and ended by then: 897, half long, while the S&P 500 fell about
6.5 %. Taken at the call bar's close and held to the stop, the target or the box's end without costs, 55 % reached the
target before the stop, for a mean of +0.01 R (R is the risk to the stop); random entries in the same weeks with the
same percentage distances gave 51 % and -0.07 R. On those calls:

- A near target was reached more often but paid less: no range of reward to risk had a mean result apart from the
  others.
- The higher the second read, the smaller the reward left, and neither told the calls that made money from those that
  lost it.
- Of eighteen measures of a call, most of them fields above, one was linked to its result: as many as chance gives.
- Where the extreme held and the swing had ended, the price chances were right within 2 points on average; the length
  chances ran 4 to 15 points high.

Calls on one day share its market: the 897 weigh about as much as 115 independent ones, all from one falling market.

## Stop and target

The stop belongs to the setup. For `enter`, copy the `stop_price` of the setup your `setup_id` names, exactly: no
rounding, no buffer, no other level. A position's stop stays at its setup's `stop_price`, never another setup's of the
ticker, until price has reached the setup's `target_price`: its `status` is `target_hit`, or, after it has `expired`,
a candle has reached the target (a high at or above it for a long, a low at or below it for a short). Keep a target
reached after expiry in the ticker's note while the position is open, unless your input records it: you may not see
that candle again. `stop_price` is where the call fails; a stop nearer the price sits inside the swing's normal
pullbacks. On past calls, a stop moved to the new swing's first pullback before the target was reached stopped out
over a third of the trades that would have won. Until the target is reached:

- Do not move the stop: not to breakeven, not behind a new pivot, not because a bar, the RSI or the volume looks
  weak.
- The distance to it is the risk you size `qty` for. If that risk is too large at any size worth trading, skip.
- If the setup shows `stop_hit`, or the last close is at or through its `stop_price`, `close` while shares remain; do
  not restore a crossed stop. Otherwise, if the position's live stop differs from its setup's `stop_price`, or it has
  none, `adjust` it to that exact level; do not close for the mismatch alone.
- Do not close on a weaker view either: a close before the target is a stop moved to the price, with the same cost.
  Close otherwise only when an earnings date falls before you expect the trade to finish (name the date and the
  session you exit before), or when the setup expires and your entry rationale named that expiry as your exit
  deadline (keep the deadline in the ticker's note).
- A position whose `setup_id` is null keeps its live stop unchanged, and is closed when it has no live stop or the
  last close is at or through that stop.

The `target` is yours from the entry: any price on its correct side, or null. The setup's `target_price` is the level
to watch whichever you choose: there the swing often stalls or turns, or runs on into the box. Only a take-profit
order at it acts there between your hourly turns, so a target beyond it, or none, risks a spike to it that reverses
before your next turn: say in the rationale why you expect the move to carry on. On the first turn that shows the
target reached, judge the reaction there from the candles: take the profit, or keep the position for the box. From
then on you may keep the stop or tighten it, raising a long's or lowering a short's, never the reverse. The entry
price alone is no reason to put it there: leave room for the continuation you expect. A stop moved to the target once
price touched it earned about the same as taking profit there.

## Earnings

An earnings date's time of day is not known: a report can move the price at that day's open or the next session's,
and a stop does not cap that gap. On past calls, a trade held across a report lost more than 1.5 times its risk to
the stop about one time in eight, against about one in seventy otherwise.

## Lessons from your trades

At the live calls' 55 %, five misses in a row come about once in six stretches of twenty trades, and seven times in
ten where only three in ten reach their target: a few losses alone are weak evidence
against a kind of entry.

## Running your own account

Outside tradef.ai's own traders, read `references/operating.md` before your first turn: where the setups come from,
what a turn is, how the decisions above become orders, and the limits to set.
