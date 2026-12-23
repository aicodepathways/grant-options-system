# Grant Options Income System — Daily Snapshot

Generated: 2026-12-23 19:27 UTC (live data)
Generated (Pacific): Wednesday, December 23, 2026 at 11:27 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.67, spot $56.85, near-ATM IV 55.5%, ATR $3.50
- T: score 0.38, spot $24.14, near-ATM IV 20.9%, ATR $0.62

## Trade Proposals
### #1: INTC BULL_PUT exp 2027-01-08 (16 DTE)
  Mode: INCOME
  Overall score: 24/100 (POP Fit 83, M2M Distance 16, Credit Quality 63, Liquidity 0, Resilience 7)
  Leg: SELL Put $51.00 mid 0.72
  Leg: BUY Put $50.00 mid 0.53
  Spot $56.85  Credit $0.19  Width $1.00  POP 83%
  Early-red M2M flip: $54.49 (4.14% below spot)
  Expiration breakeven: $50.81  Resilience: 0.07
  Exits: 50% at $0.09, 25% at $0.14
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BEAR_CALL exp 2027-01-08 (16 DTE)
  Mode: INCOME
  Overall score: 23/100 (POP Fit 96, M2M Distance 13, Credit Quality 53, Liquidity 0, Resilience 3)
  Leg: SELL Call $63.00 mid 0.77
  Leg: BUY Call $64.00 mid 0.61
  Spot $56.85  Credit $0.16  Width $1.00  POP 79%
  Early-red M2M flip: $58.82 (3.46% above spot)
  Expiration breakeven: $63.16  Resilience: 0.03
  Exits: 50% at $0.08, 25% at $0.12
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.