# Robinhood agentic trading routines

Prompts for the four scheduled Claude Code runs that manage the agentic
Robinhood account. Each file is pasted whole into its scheduled task.

| File | Run | What it may do |
|---|---|---|
| `routine1daily.md` | Morning 9:45 run | Core tranche buys and monthly trim; all rule-based satellite sells; up to 1 satellite buy |
| `routine2postopen.md` | 11:30 AM post-open run | Stop maintenance, tier stop raises, up to 1 satellite buy; sells only for thesis invalidation |
| `routine3midday.md` | 1:30 PM mid-day monitor | Monitor and notify; stop maintenance and tier raises; sells only for thesis invalidation |
| `routine4preclose.md` | 3:00 PM pre-close monitor | Same as mid-day; confirms every satellite position is stopped overnight |

The 1:30 and 3:00 runs are identical apart from their header. One of them
can be disabled if two monitor runs is more than you want.

## North Star, checkpoint, floor

- North Star: **$34,000** total account value. Every run reports current
  value and the gap.
- Checkpoint: **$31,500 by 2027-12-31**. Miss it by more than $1,000 and the
  whole approach gets reviewed.
- Floor: **$27,000**. Below it the satellite stops buying until we talk. The
  core follows its own rule.

## Structure (from 2026-12-26)

**Core, 80% of account value: SPY 48% / QQQ 32%.** Bought in weekly tranches
of up to one third of the target, whole shares, no stops. One rule, checked
on the first trading day of each month: if SPY's previous month-end close is
below its 200-day moving average, the core target halves to 40%; when a
month-end close is back above, it returns to 80%. Core shares are sold only
by that monthly trim. No intraday run may touch SPY or QQQ.

**Satellite, 20% of account value: the agentic stock sleeve.** Maximum 3
positions, each sized at 0.5% of account value of risk divided by its exit
distance, capped at 7% of the account. The rules are in `routine1daily.md`.

See `STRATEGY-2027.md` for the analysis behind the change.

## Rule changes, 2026-12-26

Applied after a review of the full June–December 2026 realized trade log:
151 closing trades, net −$4,419, win rate 39%, profit factor 0.53. Eighty
percent of the loss came on 20 days with three or more sells; 72% came
from five high-volatility names; 19 exits were stops filled at the opening
print. SPY lost 1.6% over the same window.

- Core/satellite split as above. The 2026 system was 100% stock-picking;
  the account now captures market return by construction.
- Volatility filter: no satellite entry when ATR(14) exceeds 3.5% of price.
- Risk-based sizing: 0.5% of account value at risk per position.
- Stops: an 18% resting GTC disaster stop plus a closing-basis exit at
  2.5 × ATR (8–12%) executed by the morning run. Replaces 10–15% resting
  stops that were gapped through.
- Only the morning run sells on rules. Intraday runs sell only for a
  verified company-specific thesis invalidation, at most one per day.
  Drawdown and circuit-breaker sells are gone.
- Daily cap of 2 score/technical exits; none at all on a day when SPY is
  down 2% or more.
- Monthly loss breaker: $500 of satellite realized losses in a calendar
  month stops satellite buys until the next month.
- Winners run: breakeven stop at +10%, stop to +5% at +15%, one-third sale
  and a trailing stop at +25%. The +15% partial sale is gone.
- Churn control: 10-session cooling-off after a losing exit, 3 after a
  profitable one; at most 2 buys per symbol per quarter.
- Entry quality: price above a rising 50-day MA and within 10% of it; no
  entry within 5 sessions of earnings; 1 new position per day, 2 per week.

## Rule changes, 2026-12-02

Superseded by the above, kept for history: regime-gated buys (RISK-ON,
score ≥8), 6-position cap, 12–15% ATR stops, relative-weakness gate on
intraday drawdown sells, buy notifications on intraday runs.

## Updating

Edit the file here first, then paste the whole file into the matching
scheduled task. Keep the two in sync; the scheduled task is what runs.
