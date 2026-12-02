# Robinhood agentic trading routines

Prompts for the four scheduled Claude Code runs that manage the agentic
Robinhood account. Each file is pasted whole into its scheduled task.

| File | Run | Trades |
|---|---|---|
| `routine1daily.md` | Morning daily run | Stop maintenance, sells, up to 5 buys |
| `routine2postopen.md` | 11:30 AM post-open check | Sells, up to 2 buys |
| `routine3midday.md` | 1:30 PM mid-day run | Sells, up to 1 buy (cutoff 2:45 PM) |
| `routine4preclose.md` | 3:00 PM pre-close sweep | Sells only |

## North Star

Target total account value: **$32,500**. Every run reports current value
and the gap.

## Rule changes, 2026-12-02

Applied after a review of realized P&L from June to November 2026
(net −$4,040 across roughly 150 closing trades). Losses concentrated in
small whipsaw stop-outs and in clustered discretionary sells on
market-wide down days (July; Nov 20).

- No new buys in NEUTRAL or RISK-OFF regime. RISK-ON requires score ≥ 8.
- Maximum 6 concurrent positions.
- New protective stops: max(12%, 2 × ATR14 / price), capped at 15%.
  Existing in-range stops are not moved down.
- Intraday-drawdown sells fire only when the position is falling at least
  2 percentage points faster than SPY (relative-weakness gate).
- Intraday runs notify on buys as well as sells.

Unchanged: take-profit tiers, cooling-off rule, 5-buy daily cap,
position sizing, sector and theme caps.

## Updating

Edit the file here first, then paste the whole file into the matching
scheduled task. Keep the two in sync; the scheduled task is what runs.
