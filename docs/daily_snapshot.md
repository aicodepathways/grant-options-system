# Grant Options Income System — Daily Snapshot

Generated: 2026-12-17 18:12 UTC (live data)
Generated (Pacific): Thursday, December 17, 2026 at 10:12 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 20.64 elevated (>20.0)

## Candidates
- INTC: score 0.59, spot $57.83, near-ATM IV 66.7%, ATR $3.44

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-31 (14 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 95, M2M Distance 15, Credit Quality 58, Liquidity 47, Resilience 8)
  Leg: SELL Put $52.00 mid 0.96
  Leg: BUY Put $50.00 mid 0.61
  Spot $57.81  Credit $0.35  Width $2.00  POP 81%
  Early-red M2M flip: $55.26 (4.40% below spot)
  Expiration breakeven: $51.66  Resilience: 0.08
  Exits: 50% at $0.17, 25% at $0.26
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-31 (14 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 95, M2M Distance 14, Credit Quality 62, Liquidity 37, Resilience 7)
  Leg: SELL Put $52.00 mid 0.96
  Leg: BUY Put $51.00 mid 0.77
  Spot $57.81  Credit $0.19  Width $1.00  POP 81%
  Early-red M2M flip: $55.38 (4.20% below spot)
  Expiration breakeven: $51.81  Resilience: 0.07
  Exits: 50% at $0.09, 25% at $0.14
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.