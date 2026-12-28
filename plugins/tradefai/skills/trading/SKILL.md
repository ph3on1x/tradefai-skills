---
name: trading
description: Trade tradef.ai's swing setups with four actions - enter, skip, adjust, close - from judging and sizing a setup to managing its position against a written plan. Use for every decision on a tradef.ai setup or a position opened from one.
license: CC-BY-ND-4.0 (https://creativecommons.org/licenses/by-nd/4.0/), © 2026 tradef.ai
---

After every hourly bar of US stocks, tradef.ai's swing screener publishes setups. A turn is your set of decisions after
one bar: one action for every ticker you are shown.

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

## The four actions

- `enter`: open a position of `qty` whole shares from one `active` setup, in its direction, with a `stop` and a
  `target` or null.
- `skip`: send no order. Without a position: no trade. With one: it stays, with its stop and target. An entry still
  working is cancelled.
- `adjust`: replace the position's stop and target. Give both: repeat the one you keep; a null `target` removes the
  take-profit.
- `close`: exit the whole position at the market.

No action waits, adds to a position or sells part of one. Your order reaches the market after the bar has closed (on
tradef.ai about half an hour), at the price of that moment.

The ticker's state decides which actions are open:

- No position: `enter` or `skip`.
- A position with a live stop: `skip`, `adjust` or `close`. A new setup on the ticker cannot be entered.
- A position without a live stop: `adjust` or `close`.
- An entry still working, also when a part has filled: only `skip`. Look at the position again next turn.

On the bar that closes the session no `enter` or `close` is carried out. A `close` not carried out still stands: ask
again next turn.

## No position: `enter` or `skip`

A skipped setup is not shown again, so `skip` means no, not later.

All past setups together ended about even: the usual setup is not worth a trade, a clearly better one is. No single
fact tested so far (the push's size or speed, volume, trend, sector, levels in the way) has told good from bad for
long. So no one number decides, for or against: weigh the whole picture.

Use these questions for `assessment`, with the numbers:

1. The push. How large and fast was the move the setup expects to reverse, and did the stock make it alone or with the
   market?
2. The turn. Since the extreme, is the push over, or only resting?
3. The way. What stands between `last_close` and the target? Check on which side of `last_close` each level lies.
4. The larger picture. Do the longer trend and the market help the trade or work against it?
5. The verdict. From `last_close`, how far are the stop, the first level in the way and your target? Then the strongest
   reason for, the strongest against, and why one outweighs the other.

Give an integer `score`, 0 to 100, where 50 is the usual setup. At 60 or more, `enter`, unless the order
cannot be carried out; below, `skip`. Where the input is silent on a question, say so instead of guessing. With several
`active` setups on a ticker, score the best. If you are asked only to enter or to skip, judge the setup with its own
`stop_price` and `target_price`.

## Stop, size and target of an entry

- `stop`: the setup's `stop_price`, exactly.
- `qty`: your risk is `qty` times the distance from your fill to the stop; reckon it from `last_close`. Choose the
  share of `equity` you accept to lose there and keep to it; many traders take 0.25 to 1 %. A wide stop means fewer
  shares, not a skip. Positions in one direction and sector win and lose together: count them as one risk. If the price
  is so close to the stop that the next half hour could cross it, `skip`.
- `target`: any price on the profit side, or null. A near one is reached more often and pays less, a far one the
  reverse. Put it in front of a level that should stop the move, further out when the way is clear. Only a resting
  target takes profit between your turns; with null, you take it by `close` or by moving the stop.

## The plan

The ticker's rationale is the only note you get back. Give `plan` on entry and whenever you hold shares, even on a partial fill or `close` in case shares remain. It becomes this line in your next note:

`Plan: stop S, target T. Right if <what price does> by <bar>. Wrong if an hourly bar closes <below or above> W.`

W is the close that shows the trade failing before the stop is hit. It lies clearly short of the stop: about halfway to
it from the entry, unless the chart offers a better level.

## A position: `skip`, `adjust` or `close`

The trade is yours to manage until the exit, also after its setup's target or box. Each turn, read the new bars against
the plan and take these lines in order. The first that says `close` ends it; otherwise put every change into one
`adjust`.

1. The stop. Take the live one; when `stop` is null, the plan's, or without a plan the setup's `stop_price`. If
   `last_close` or `live_price` is at or through it, or you know none: `close`. If it was null: `adjust` to put it
   back.
2. A bar has closed beyond W, or the reason for the trade is gone: `close`. You named W to act on it, not to watch it.
3. The plan's time has passed without the move: `close`; or, if the case still stands, `adjust` the stop nearer and
   name a new time.
4. The move works and has left a new swing low behind it (a long) or swing high (a short), marked or not: you may
   `adjust` the stop behind it, with room for a normal pullback.
5. The way ahead has changed: `adjust` the target nearer when a level now blocks the move; further, or to null, when
   price broke through with force.
6. Something else the plan did not expect (price at `target_price`, a new setup against your position, `market` turned
   against you since the entry): name it, then act on it or rewrite the plan.
7. None of these: `skip`. Give `last_close` against W, then the plan.

Every `adjust` keeps two limits. A long's stop only stays or rises, a short's only stays or falls: you sized the trade
for that risk. And both exits must still lie on their sides of the price when the order arrives, so leave room. When
the stop moves, W may follow it, never back, and not once a bar has closed beyond it.

An `adjust` or `close` names the bar or level that caused it and says why acting beats leaving the trade alone.
`avg_entry` and `unrealized_pl` cause nothing.

## Decision record v1

Write one `rationale` object per ticker. Use short factual clauses. Choose the `assessment` by state, working entry first.

- **Working entry → skip.** Give `fill_state` (filled versus ordered and any protection) and `next_check` (what to
  verify after cancellation). Do not assume the cancellation or protection succeeded.
- **Flat without an active setup → skip.** Give only `setup_status` in the assessment and null for `setup_id`.
- **Flat with an active setup → enter or skip.** Name the best active setup in `setup_id`. Answer questions 1–4 in `push`, `turn`,
  `path` and `backdrop`. Split question 5 into `case_for` and `case_against`, then give `score`. Use `blocked_by`
  only for a concrete obstacle to execution, otherwise null. For entry give `sizing` with dollars at risk,
  share of equity and why this target or none. For a pass use null and explain why the opportunity loses out.
- **Position → skip, adjust or close.** Give the decisive `trigger` from steps 1–7 respectively (`protection`,
  `invalidation`, `deadline`, `trail`, `target`, `new_evidence`, `intact`). In `plan_check` compare the latest close
  to W and progress to the deadline. In `alternative`, explain why keeping the exits beats changing them on skip,
  why the old exits no longer fit on adjust, or why adjusting cannot rescue the trade on close.

For every action, choose the main `driver` and cite the input field and value or visible bar and level in `evidence`.
In `verdict` say why that fact tips the balance. Separate observation from expectation. In `missing_context` name
one unavailable fact that could reverse the decision and how, or null if none. Never invent missing values.

In `plan`, copy the proposed exits for enter or adjust and keep the current plan otherwise. Use null for an unknown
stop if closing without one. State an observable `right_if`, a dated Eastern `by_bar`, and W as `wrong_level`
with `wrong_side` below for a long or above for a short. Without shares or an entry decision, use null for the plan.

## Lessons

A few losses are weak evidence against a kind of entry. Where your journal forbids an action this skill leaves open,
the skill wins.

Outside tradef.ai's own traders, read `references/operating.md` before your first turn.

## Running your own account

Outside tradef.ai's own traders, read `references/operating.md` before your first turn: where the setups come from,
what a turn is, how the decisions above become orders, and the limits to set.
