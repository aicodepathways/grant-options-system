# Grant Options Income System — Daily Snapshot

Generated: 2026-12-05 00:39 UTC (live data)
Generated (Pacific): Friday, December 04, 2026 at 04:39 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 21.67 elevated (>20.0)

## Candidates
- INTC: score 0.48, spot $58.51, near-ATM IV 76.2%, ATR $4.53

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-24 (19 DTE)
  Mode: INCOME
  Overall score: 25/100 (POP Fit 92, M2M Distance 13, Credit Quality 50, Liquidity 0, Resilience 3)
  Leg: SELL Put $51.00 mid 1.21
  Leg: BUY Put $47.00 mid 0.60
  Spot $58.51  Credit $0.60  Width $4.00  POP 82%
  Early-red M2M flip: $55.57 (5.02% below spot)
  Expiration breakeven: $50.40  Resilience: 0.03
  Exits: 50% at $0.30, 25% at $0.45
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-24 (19 DTE)
  Mode: INCOME
  Overall score: 25/100 (POP Fit 92, M2M Distance 13, Credit Quality 47, Liquidity 0, Resilience 5)
  Leg: SELL Put $51.00 mid 1.21
  Leg: BUY Put $46.00 mid 0.49
  Spot $58.51  Credit $0.71  Width $5.00  POP 82%
  Early-red M2M flip: $55.51 (5.12% below spot)
  Expiration breakeven: $50.29  Resilience: 0.05
  Exits: 50% at $0.36, 25% at $0.53
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.