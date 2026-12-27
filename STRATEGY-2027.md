# Recovery strategy 2027: back to $34,000

Written 2026-12-26 from the live account data (MCP account ••••5059), the full
realized-trade log since June 2026, and the current routine rules.

## 1. Where the account actually is

| Item | Value |
|---|---|
| Account value (API, 2026-12-26) | $28,872.78 |
| Cash / buying power | $26,625.18 (92% of the account) |
| Only position | CBOE, 6 sh @ $361.33 avg, ~$2,248 (+3%) |
| Realized P&L since June 2026 | −$4,419.29 over 151 closing trades |
| Gap to $34,000 | $5,127 = +17.8% |
| Approx. regime today | SPY above its 50d and 200d; QQQ above 50d, below 200d → NEUTRAL → routines will not buy |

Note on the screenshot: the app showed $34,222.60 with buying power
$26,625.18. The API returns the same buying power but a total of $28,872.78,
and the only position is CBOE. I cannot reconcile the $5,350 difference from
the data available (no transfer or sale explains it). The plan below uses the
API figure. If the $34.2k is real, the gap is already closed and the plan
simply becomes "don't give it back".

## 2. What the trade log says (151 trades, Jun 16 → Dec 18)

| Metric | Value |
|---|---|
| Win rate | 39% (59 wins / 92 losses) |
| Gross wins / gross losses | $4,993 / −$9,413 |
| Profit factor | 0.53 |
| Average win / average loss | $85 / −$102 |
| Losses of $200+ | 19 trades, −$4,775 (more than the entire net loss) |
| Days with 3+ sells | 20 days, −$3,549 (80% of the net loss) |
| Worst single day | Nov 20: 6 sells, −$1,389 |
| Fills at the opening print (stops gapped through) | 19 fills, −$1,543 |
| Benchmarks over the same window | SPY −1.6%, QQQ −7.8% |

Where the money went, by symbol:

| Symbol | Round trips | Net |
|---|---|---|
| APP | 5 | −$910 |
| HOOD | 8 | −$599 |
| MRVL | 6 | −$591 |
| GEV | 4 | −$538 |
| ANET | 2 | −$531 |
| **Those five** | | **−$3,170 (72% of the loss)** |
| AXON | 7 | +$1,167 |
| CRWD / NOW / DDOG / META / PLTR | 13 / 3 / 6 / 5 / 13 | +$236 to +$396 each |

By which run did the selling:

| Run | Sells | Net |
|---|---|---|
| Morning 9:45 run | 65 | −$1,390 |
| 1:30 PM mid-day run | 46 | −$1,722 |
| 11:30 post-open run | 12 | +$263 |
| 3:00 PM pre-close run | 9 | −$27 |
| Resting stops hit at the open | 19 | −$1,543 |

Diagnosis, in order of dollars:

1. **Volatility, not stock picking, drove the losses.** APP, HOOD, MRVL, GEV,
   ANET, ARM, ALAB, RKLB all have 14-day ATRs of 4–7% of price. A 10–15% stop
   on a name that moves 5% a day is a coin flip, and the account kept
   re-entering the same names (HOOD 8 times, PLTR 13, CRWD 13).
2. **Clustered selling on market-wide down days.** 20 days account for 80% of
   the loss. These were not thesis changes; they were SPY −2% days where four
   runs a day each had permission to sell.
3. **Resting stops sold the low.** 19 exits printed in the first five minutes
   of the session at an average loss of $81, because an overnight gap went
   through a 12% stop and filled at the open.
4. **Winners were cut, losers were full size.** Average win $85 vs average
   loss $102. Tier 2 sells a quarter of a winner at +15%; the one position
   allowed to run (AXON) produced a quarter of all gross profit by itself.
5. **The December fix made the account uninvested.** "No buys unless RISK-ON"
   is correct for this system, but with QQQ under its 200-day the account is
   92% cash and cannot move toward any target. The system only buys momentum
   names after a rally has already happened, which is the entry that got
   stopped out all summer.

The system did not lose because the market fell. SPY lost 1.6% over the same
window; the account lost roughly 13% of the ~$33k it deployed. The loss came
from turnover in high-beta names with tight stops. Any plan that keeps that
structure and just tunes thresholds will produce the same result.

## 3. The honest math on $34,000

+17.8% from here.

| Assumed annual return | Time to $34k |
|---|---|
| 6% | 2.8 years |
| 8% | 2.1 years |
| 10% | 1.7 years |
| 12% | 1.4 years |

No responsible rule change makes +17.8% in twelve months likely. The 2026
system was built to try, and that is how it lost 13%. The plan below is built
to stop losing first, capture market returns second, and let a small,
disciplined stock sleeve add to that third.

Proposed targets:

- **North Star: $34,000.** No deadline; reported every run as now.
- **Checkpoint, Dec 31 2027: $31,500** (+9%). If missed by more than $1,000
  we review the whole approach again.
- **Floor: $27,000.** A close below it halts the stock sleeve
  (RECOVERY_MODE) until we talk.

## 4. The strategy: core, satellite, floor (decided 2026-12-26: 80 / 20)

Split the account into two sleeves. Percentages are of total account value.

### Core: 80% (~$23,100)

- 48% SPY, 32% QQQ. Buy in weekly tranches of up to one third of the target
  (one per morning run, at least four sessions apart) so the entry is
  averaged over about three weeks.
- No stops on the core. It is never sold by an intraday run.
- One rule, checked once a month on the first trading day: if SPY's last
  monthly close is below its 200-day moving average, cut the core to half
  (sell half of each ETF). When a monthly close is back above, rebuy to full.
  This is a slow trend filter; it will be wrong occasionally but it trades
  about once or twice a year, not once a day.
- Dividends stay in cash.

This is the part of the plan that actually gets to $34k. The 2026 system
failed to capture beta in a flat tape; this captures it by construction.

### Satellite: 20% (~$5,800), the agentic stock sleeve

The four routines keep running, but only on this sleeve, with the rule
changes in section 5. Maximum 3 positions, each 3–7% of the total account.
Whatever the satellite has not deployed sits in cash; it never borrows from
the core allocation, and the core never borrows from it.

If the satellite repeats 2026 (−13% on its own capital) the account loses
about 2.6%, not 13%. If the rules below work, it adds a point or two a year.

## 5. Satellite rule changes

Each change maps to a line in the diagnosis.

**A. Volatility filter and sizing (fixes #1)**
- No entry when ATR14 / price > 3.5% at the time of purchase.
- Risk per position: 0.5% of total account (~$145). Shares =
  risk ÷ (stop distance in dollars). Cap at 7% of account; skip if under 3%.
- Maximum 3 concurrent positions.

**B. One trading run, not four (fixes #2)**
- Morning 9:45 run: the only run that may sell on rules or buy.
- 11:30 run: stop escalations and at most one buy; no discretionary sells.
- 1:30 and 3:00 runs: monitor and notify only. The only sell they may place
  is for a verified, company-specific thesis invalidation (fraud, restatement,
  guidance cut) and never more than one per day.
- Delete the RED-circuit drawdown sells entirely. On a SPY −2% day the answer
  is "do nothing"; the stop is the exit.
- Daily cap: 2 discretionary sells across the sleeve.
- Monthly breaker: once satellite realized losses reach $500 in a calendar
  month, no new buys until the 1st of the next month.

**C. Stops (fixes #3)**
- Resting GTC "disaster" stop at 18% below entry. It exists for a crash, not
  for ordinary noise.
- The real stop is closing-basis: if the stock closes below
  entry × (1 − 2.5 × ATR14%), with the distance floored at 8% and capped at
  12%, the next morning run sells with a limit order. Decisions are made on
  closes, not on an intraday wick or the opening auction.

**D. Let winners run (fixes #4)**
- Tier 1: at +10%, raise the stop to breakeven (was +8%).
- Remove the +15% partial sale. At +15% move the stop to entry +5%.
- At +25%: sell one third, trail the rest at 2.5 × ATR14 below the highest
  close (minimum 10%).
- Weight trim only when a position exceeds 10% of the total account.

**E. Churn control (fixes #1)**
- Cooling-off: 10 sessions after a losing exit, 3 after a profitable one
  (was 2 for everything).
- Maximum 2 round trips per symbol per calendar quarter.

**F. Entry quality**
- Price above the 50-day MA, 50-day MA rising (higher than 10 sessions ago),
  and price no more than 10% above the 50-day MA. No chasing extended names.
- No entry within 5 sessions before an earnings date (was 2).
- One new position per day, two per week, RISK-ON regime only (unchanged).
- Candidate list unchanged; the ATR filter will exclude APP, HOOD, MRVL, ARM,
  ALAB, RKLB, IONQ, COIN and similar names most of the time. Prune them from
  the starting list if you want the prompt shorter.

**G. Reporting**
- Every morning run reports: account value, gap to $34,000, core value,
  satellite value, month-to-date satellite realized P&L, and the sleeve's
  running profit factor since Jan 1 2027.
- I run a monthly review on the 1st against the checkpoint and the floor.

## 6. What this is expected to do

Rough, not a forecast. If 2027 is an ordinary year for the index (call it
+8–10%), the core adds $1,800–2,300. If the satellite earns +10–15% on its
own capital, it adds $600–900. End of 2027 lands around $31,300–32,100,
which clears the checkpoint. $34,000 is a 2028 number unless the market has a
strong year. A down year puts the account in the high $20s, and the floor
keeps the satellite from making it worse.

## 7. The simpler alternative

If you would rather not run a stock sleeve at all: 100% core (60% SPY, 40%
QQQ) with the monthly 200-day rule, and the four routines collapse into one
monthly run. Lower cost, less to maintain, and historically it beats most
active systems of this size. The satellite exists only because you want the
agent to earn its keep, and 20% is the size at which a repeat of 2026 is
survivable.

## 8. Implementation (done 2026-12-26)

1. Decision: 80% core, 20% satellite.
2. The four routine files and the README were rewritten on top of the Dec 2
   rules with the rules in section 5, the sleeve accounting, the weekly
   core tranche and the monthly core mode check.
3. Paste the new prompts into the scheduled tasks as before. The 1:30 and
   3:00 files are identical monitors; one can be disabled.
4. The first morning run after the paste computes the core mode from
   November's month-end close (likely HALF, so it builds toward 40% first)
   and buys core tranche 1. Satellite buys wait for a RISK-ON regime.

Two side notes. The account is a cash account, so the core tranches will use
settled cash; that is fine, there is $26.6k settled. And with this much
re-entry churn, part of the 2026 realized loss is likely wash-sale
disallowed for tax purposes; check the 1099-B rather than assuming the full
$4.4k is deductible. That is a note, not tax advice.
