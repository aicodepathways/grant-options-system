# Grant Options Income System — Daily Snapshot

Generated: 2026-12-12 10:20 UTC (live data)
Generated (Pacific): Saturday, December 12, 2026 at 02:20 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 23.25 elevated (>20.0)

## Candidates
- INTC: score 0.51, spot $54.65, near-ATM IV 73.6%, ATR $4.22

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-31 (19 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 99, M2M Distance 13, Credit Quality 75, Liquidity 0, Resilience 3)
  Leg: SELL Put $48.00 mid 1.31
  Leg: BUY Put $47.00 mid 1.08
  Spot $54.65  Credit $0.23  Width $1.00  POP 80%
  Early-red M2M flip: $51.87 (5.09% below spot)
  Expiration breakeven: $47.77  Resilience: 0.03
  Exits: 50% at $0.11, 25% at $0.17
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-31 (19 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 99, M2M Distance 13, Credit Quality 68, Liquidity 0, Resilience 3)
  Leg: SELL Put $48.00 mid 1.31
  Leg: BUY Put $46.00 mid 0.90
  Spot $54.65  Credit $0.41  Width $2.00  POP 80%
  Early-red M2M flip: $51.89 (5.05% below spot)
  Expiration breakeven: $47.59  Resilience: 0.03
  Exits: 50% at $0.20, 25% at $0.30
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.