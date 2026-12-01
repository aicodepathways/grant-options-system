# Grant Options Income System — Daily Snapshot

Generated: 2026-12-01 03:31 UTC (live data)
Generated (Pacific): Monday, November 30, 2026 at 07:31 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 21.96 elevated (>20.0)

## Candidates
- INTC: score 0.49, spot $59.20, near-ATM IV 76.2%, ATR $4.61

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-18 (17 DTE)
  Mode: INCOME
  Overall score: 36/100 (POP Fit 100, M2M Distance 14, Credit Quality 65, Liquidity 50, Resilience 3)
  Leg: SELL Put $52.00 mid 1.36
  Leg: BUY Put $50.00 mid 0.97
  Spot $59.20  Credit $0.39  Width $2.00  POP 80%
  Early-red M2M flip: $56.19 (5.08% below spot)
  Expiration breakeven: $51.61  Resilience: 0.03
  Exits: 50% at $0.19, 25% at $0.29
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-18 (17 DTE)
  Mode: INCOME
  Overall score: 36/100 (POP Fit 100, M2M Distance 14, Credit Quality 72, Liquidity 40, Resilience 3)
  Leg: SELL Put $52.00 mid 1.36
  Leg: BUY Put $51.00 mid 1.15
  Spot $59.20  Credit $0.21  Width $1.00  POP 80%
  Early-red M2M flip: $56.21 (5.05% below spot)
  Expiration breakeven: $51.78  Resilience: 0.03
  Exits: 50% at $0.11, 25% at $0.16
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.