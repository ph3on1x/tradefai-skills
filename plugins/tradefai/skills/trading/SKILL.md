---
name: trading
description: Trade the swing setups tradef.ai publishes - judge each setup, size it against its stop, place and manage its stop and target, and decide when to close, with the evidence from the screener's past calls. Use for every decision on a tradef.ai setup or on a position opened from one, and when writing your trading journal.
license: CC-BY-ND-4.0 (https://creativecommons.org/licenses/by-nd/4.0/), © 2026 tradef.ai
---

After every hourly bar of US stocks, tradef.ai's swing screener publishes setups, and this skill is how tradef.ai's
model traders trade them; a turn is your set of decisions after a bar. It defines a setup, then how to judge one and
manage its position, with figures from past calls.

## Setups

The swing screener calls that a swing has started from an extreme. It scores the extreme at the close of the bar that
made it, waits two bars, and calls it only if price has not gone back through the extreme, the swing still has room
to its target and its window, and a second score confirms it. So every call is a reversal two bars past its extreme:
a long's price usually still sits below its hourly averages and a short's above them. A setup is one such call, a
candidate for you to judge:

- `id`: the setup's name; a decision's or a position's `setup_id` refers to it.
- `direction`: `long` expects price to rise, `short` expects it to fall.
- `level`: `minor` or `major`: the call expects its extreme to become an L1 or an L2 pivot (see Pivots). Null on the
  earlier detector's calls.
- `strength`: the screener's score, 0 to 1, higher is stronger; compare it only within a `level`. On a call with a
  `level` it is the confirming score, whose inputs include the call bar's distances to `stop` and `target`; on an
  older call, the earlier detector's.
- `hold`: `strength` calibrated monthly into the chance that the extreme stays unbroken until the swing's next pivot
  on its side is confirmed; not the chance of reaching `target` first, which ran lower. On live calls to mid-December
  2026 it ran about 3 points high. Null if not given.
- `tier`: 3, 10 or 25: the top 3 %, 10 % or 25 % class of the extreme's first score within its `level`.
- `called_at`: when the call bar closed. For a call with a `level`, that is two bars after the extreme's bar, in the
  next session when the extreme came on one of a session's last two bars.
- `reference`: the call bar's close; on the call's first turn, the last close.
- `stop`: the extreme the swing started from. Price back through it means the call failed.
- `target`: the min target, a first milestone, derived from the screener's median forecast of the swing's size and
  measured from `stop`. It does not mark the end of the move.
- `max_target`: the box's far edge in the setup's direction.
- `reward_risk`: the reward from `reference` to `target` and to `max_target` over its risk to `stop`; null unless
  `reference` lies between `stop` and `target`.
- `price` and `time`: the box: where and when the swing is expected to end if the call is right, each an 80 % range.
  The window bounds the setup's life; a stop or target hit ends it sooner.
  For a call with a `level`, each range is the screener's own forecast for this call, in bands of the swing into its
  extreme, sized so that about 80 % of past swings ended inside such ranges. The time window can start before
  `called_at`.
- `status` as of the latest bar: `active`; `target_hit` or `stop_hit` once a bar after the call reached that level (a
  bar that reached both counts as `target_hit`); or `expired` when the window ended without either. Only an `active`
  setup can be entered. A setup's status says nothing about your orders.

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

Figures on past calls come from the screener's earlier detector unless they name its live calls. Judge the room left
to the box, in price and in time, not only to the target. On the earlier calls, price reached the box's near edge far
more often than its middle and its far edge rarely, so neither edge is a default take-profit: once price is inside
the box, the turn can come at any bar, and your trade needs its closest management there. Waiting for price to come
back toward `stop` until the reward to the target matched the risk did not pay: about half the calls gave that entry,
more often than not after the swing had ended, and those entries lost.

Live calls made on 40 sessions from 21 October to 17 December 2026 and ended by then: 897, half long, while the S&P
500 fell about 6.5 %, below its 50-day average on 36 of 41 sessions. Each was taken at `reference`, held to `stop`,
`target` or the window's end without costs, its result in R (the risk to `stop`), beside random entries at every hour
within three weeks with the same percentage distances. Each figure reads calls / random entries: the share reaching
`target` before `stop`, then the mean result.

- All calls: 55 / 51 %, +0.01 / -0.07 R.
- `hold` under 0.6: 36 / 35 %, -0.09 / -0.13 R.
- `hold` 0.6 to 0.7: 51 / 49 %, +0.05 / -0.03 R.
- `hold` 0.7 to 0.8: 60 / 55 %, +0.03 / -0.06 R.
- `hold` 0.8 or more: 75 / 66 %, +0.06 / -0.07 R.
- `reward_risk` to `target` under 0.5: 81 / 74 %; at 1.5 or more: 31 / 25 %. No range's mean result stood apart, and
  the best range changed within the period.

Calls on one day share its market, so the 897 weigh about as much as 115 independent ones, and no group's mean result
is clear of zero. Only `hold` of 0.8 or more led random entries beyond chance: by 9 points (± 7 at 95 %), ahead in
both halves though within chance in the second alone; 191 of its 202 calls had `reward_risk` to `target` under 1. All
of this is one falling market over eight weeks.

## Stop and target

The stop belongs to the setup. For `enter`, copy the `stop` of the setup your `setup_id` names, exactly: no rounding,
no buffer, no other level. A position's stop stays at its setup's `stop`, never another setup's of the ticker, until
price has reached the setup's `target`: its `status` is `target_hit`, or, after it has `expired`, a candle has reached
the target (a high at or above it for a long, a low at or below it for a short). Keep a target reached after expiry in
the ticker's note while the position is open: you may not see that candle again. That level is where the call fails;
a stop nearer the price sits inside the swing's normal pullbacks. On past calls, a stop moved to the new swing's first
pullback before the target was reached stopped out over a third of the trades that would have won. Until the target
is reached:

- Do not move the stop: not to breakeven, not behind a new pivot, not because a bar, the RSI or the volume looks
  weak.
- The distance to it is the risk you size `qty` for. If that risk is too large at any size worth trading, skip.
- If the setup shows `stop_hit`, or the last close is at or through its `stop`, `close` while shares remain; do not
  restore a crossed stop. Otherwise, if the position's live stop differs from its setup's `stop`, or it has none,
  `adjust` it to that exact level; do not close for the mismatch alone.
- Do not close on a weaker view either: a close before the target is a stop moved to the price, with the same cost.
  Close otherwise only when an earnings date falls before you expect the trade to finish (name the date and the
  session you exit before), or when the setup expires and your entry rationale named that expiry as your exit
  deadline (keep the deadline in the ticker's note).
- A position whose `setup_id` is null keeps its live stop unchanged, and is closed when it has no live stop or the
  last close is at or through that stop.

The `target` is yours from the entry: any price on its correct side, or null. The setup's `target` is the level to watch
whichever you choose: there the swing often stalls or turns, or runs on into the box. Only a take-profit order at it
acts there between your hourly turns, so a target beyond it, or none, risks a spike to it that reverses before your next
turn: say in the rationale why you expect the move to carry on. On the first turn that shows the target reached, judge
the reaction there from the candles: take the profit, or keep the position for the box. From then on you may keep the
stop or tighten it, raising a long's or lowering a short's, never the reverse. The entry price alone is no reason to put
it there: leave room for the continuation you expect. A stop moved to the target once price touched it earned about the
same as taking profit there.

## Earnings

An earnings date's time of day is not known: a report can move the price at that day's open or the next session's,
and a stop does not cap that gap. On past calls, a trade held across a report lost more than 1.5 times its risk to
`stop` about one time in eight, against about one in seventy otherwise.

## Lessons from your trades

At the live calls' 55 %, five misses in a row come about once in six stretches of twenty trades, and seven times in
ten at the farthest targets' three in ten: a few losses alone are weak evidence against a kind of entry.

## Running your own account

Outside tradef.ai's own traders, read `references/operating.md` before your first turn: where the setups come from,
what a turn is, how the decisions above become orders, and the limits to set.
