# Grant Options Income System — Daily Snapshot

Generated: 2026-12-17 00:59 UTC (live data)
Generated (Pacific): Wednesday, December 16, 2026 at 04:59 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 23.77 elevated (>20.0)

## Candidates
- INTC: score 0.52, spot $53.65, near-ATM IV 73.2%, ATR $3.40

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-31 (14 DTE)
  Mode: INCOME
  Overall score: 34/100 (POP Fit 96, M2M Distance 15, Credit Quality 72, Liquidity 37, Resilience 8)
  Leg: SELL Put $48.00 mid 1.14
  Leg: BUY Put $47.00 mid 0.92
  Spot $53.65  Credit $0.22  Width $1.00  POP 79%
  Early-red M2M flip: $51.06 (4.82% below spot)
  Expiration breakeven: $47.78  Resilience: 0.08
  Exits: 50% at $0.11, 25% at $0.16
  Validation: INVALID (resilience 0.10 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-31 (14 DTE)
  Mode: INCOME
  Overall score: 33/100 (POP Fit 96, M2M Distance 15, Credit Quality 67, Liquidity 35, Resilience 10)
  Leg: SELL Put $48.00 mid 1.14
  Leg: BUY Put $46.00 mid 0.73
  Spot $53.65  Credit $0.40  Width $2.00  POP 79%
  Early-red M2M flip: $50.98 (4.98% below spot)
  Expiration breakeven: $47.60  Resilience: 0.10
  Exits: 50% at $0.20, 25% at $0.30
  Validation: INVALID (resilience 0.10 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.