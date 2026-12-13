---
name: trading
description: Trade the swing setups tradef.ai publishes - judge each setup, size it against its stop, place and manage its stop and target, and decide when to close, with the evidence from the screener's past calls. Use for every decision on a tradef.ai setup or on a position opened from one, and when writing your trading journal.
license: CC-BY-ND-4.0 (https://creativecommons.org/licenses/by-nd/4.0/), © 2026 tradef.ai
---

After every hourly bar of US stocks, tradef.ai's swing screener publishes setups, and this skill is how tradef.ai's
model traders trade them; a turn is your set of decisions after a bar. It defines a setup, then says how to judge one
and manage the position it opens, with the figures from past calls.

## Setups

The swing screener calls that a swing has started from an extreme. It scores the extreme at the close of the bar that
made it, waits two bars, and calls it only if price has not gone back through the extreme, the swing still has room
to its target and its window, and a second score confirms it. A setup is one such call, a candidate for you to judge:

- `id`: the setup's name; a decision's or a position's `setup_id` refers to it.
- `direction`: `long` expects price to rise, `short` expects it to fall.
- `level`: `L1` or `L2`, a pivot level (see Pivots): the call expects its extreme to become a pivot of that level. Null
  for an older call, made by the screener's earlier detector.
- `strength`: the screener's score: the confirming score on a call with a `level`, the detector's score on an older
  call. Higher is stronger; it is not a probability of winning. Each level has its own scale, so compare strengths
  only between setups of the same `level`.
- `called_at`: when the call bar closed. For a call with a `level`, that is two bars after the extreme's bar, in the
  next session when the extreme came on one of a session's last two bars.
- `stop`: the extreme the swing started from. Price back through it means the call failed.
- `target`: a first milestone, derived from the screener's median forecast of the swing's size and measured from
  `stop`. It does not mark the end of the move.
- `price` and `time`: the box: where and when the swing is expected to end if the call is right, each an 80 % range:
  the move's potential in price and in time. The window bounds the setup's life; a stop or target hit ends it sooner.
  For a call with a `level`, each range is the screener's own forecast for this call, in bands of the swing into its
  extreme, sized so that about 80 % of past swings ended inside such ranges. The time window can start before
  `called_at`.
- `status` as of the latest bar: `active`; `target_hit` or `stop_hit` once a bar after the call reached that level (a bar
  that reached both counts as `target_hit`); or `expired` when the window ended without either. Only an `active`
  setup can be entered. A setup's status says nothing about your orders.

## Pivots

Swing pivots are the highs and lows where price turned, at three scales: L1 minor, L2 intermediate, L3 the major
swings that shape the chart. Each bar is marked once, at its highest level; within a level, highs and lows
alternate. A pivot is confirmed only once price has moved far enough away: an L1 about 4 bars later, an L2 about 7,
an L3 about 20. The latest swing is often not marked yet, so read the most recent price turn from the candles.

## Decisions and notes

The rules below use the decisions of tradef.ai's traders: `enter` opens a position of `qty` whole shares from one of
a ticker's `active` setups, in its direction, with a stop and a `target` or none; `adjust` replaces an open position's
stop and target; `close` exits the whole position; `hold` keeps the position and its exits as they are; `watch` keeps
an `active` setup in view for the next turn; `skip` passes. A position's setup is the one it was opened from, named by
its `setup_id`, and its live stop is the stop order working at the broker, or none. Your notes are what you carry
from one turn to the next: a note per ticker, the `rationale` of your latest decision on it, and a `journal` for the
whole account.

## Judging setups

Every figure on past calls in this skill comes from setups with `level` null, the earlier detector's calls; there are
none yet for `L1` or `L2` calls. Judge the room left to the box, in price and in time, not only to the target: a small
reward to the target alone does not make a setup worse. On past calls, price reached the box's near edge far more often
than its middle, and its far edge rarely, so neither edge is a default take-profit: once price is inside the box, the
turn can come at any bar, and that is where your trade needs the closest management.

On past calls, the nearer the target, the more often price reached it before `stop`: about seven in ten when the reward
to it was under half the risk, about one in five when it was over twice the risk, and no range of reward earned clearly
more than the others on average. Waiting for price to come back toward `stop` until the reward to the target matched
the risk did not pay: about half the calls gave that entry, more often than not after the swing had already ended, and
those entries lost.

## Stop and target

The stop belongs to the setup. For `enter`, copy the `stop` of the setup your `setup_id` names, exactly as the setup
gives it: no rounding, no buffer, no other level. A position's setup is the one its `setup_id` names, never another
setup of the ticker, and its stop stays at that setup's `stop` until price has reached the setup's `target`: its
`status` is `target_hit`, or, after it has `expired`, a candle has reached the target (a high at or above it for a
long, a low at or below it for a short). Record a target reached after expiry in the ticker's note and keep it there
while the position is open, since you may not see that candle again. That level is where the call fails; a stop nearer
the price sits inside the swing's normal pullbacks. On past calls, a stop moved to the new swing's first pullback
before the target was reached stopped out over a third of the trades that would have won. Until the target is
reached:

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

The `target` is yours from the entry: any price on its correct side, or null. The setup's `target` is the level to
watch whichever you choose: there the swing often stalls or turns, and it can also run on into the box. Only a
take-profit order at it acts there between your hourly turns, so a target beyond it, or none, risks a spike to it that
reverses before your next turn: say in the rationale why you expect the move to carry on. On the first turn that shows
the target reached, judge the reaction there from the candles: take the profit, or keep the position for the box.
From then on you may keep the stop or tighten it, raising a long's or lowering a short's, never the reverse. The entry
price alone is no reason to put it there: leave room for the continuation you expect. A stop moved to the target once
price touched it earned about the same as taking profit there.

## Earnings

An earnings date's time of day is not known: a report can move the price at that day's open or the next session's,
and a stop does not cap that gap. On past calls, a trade held across a report lost more than 1.5 times its risk to
`stop` about one time in eight, against about one in seventy otherwise.

## Lessons from your trades

Only about half of past calls reached `target` before `stop`, and over twenty trades a run of five misses in a row
happens about one time in four: a few losses alone are weak evidence against a kind of entry.

## Running your own account

Outside tradef.ai's own traders, read `references/operating.md` before your first turn: where the setups come from,
what a turn is, how the decisions above become orders, and the limits to set.
