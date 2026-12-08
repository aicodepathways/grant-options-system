# Grant Options Income System — Daily Snapshot

Generated: 2026-12-08 23:54 UTC (live data)
Generated (Pacific): Tuesday, December 08, 2026 at 03:54 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 21.83 elevated (>20.0)

## Candidates
- INTC: score 0.46, spot $55.35, near-ATM IV 78.0%, ATR $4.44

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-24 (16 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 91, M2M Distance 15, Credit Quality 72, Liquidity 0, Resilience 7)
  Leg: SELL Put $48.00 mid 1.15
  Leg: BUY Put $47.00 mid 0.93
  Spot $55.35  Credit $0.22  Width $1.00  POP 82%
  Early-red M2M flip: $52.20 (5.68% below spot)
  Expiration breakeven: $47.78  Resilience: 0.07
  Exits: 50% at $0.11, 25% at $0.16
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-24 (16 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 91, M2M Distance 15, Credit Quality 63, Liquidity 0, Resilience 7)
  Leg: SELL Put $48.00 mid 1.15
  Leg: BUY Put $46.00 mid 0.76
  Spot $55.35  Credit $0.38  Width $2.00  POP 82%
  Early-red M2M flip: $52.23 (5.63% below spot)
  Expiration breakeven: $47.62  Resilience: 0.07
  Exits: 50% at $0.19, 25% at $0.29
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.