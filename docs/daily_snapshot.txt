# Grant Options Income System — Daily Snapshot

Generated: 2026-12-17 21:49 UTC (live data)
Generated (Pacific): Thursday, December 17, 2026 at 01:49 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 20.38 elevated (>20.0)

## Candidates
- INTC: score 0.60, spot $58.59, near-ATM IV 65.3%, ATR $3.49

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-31 (14 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 99, M2M Distance 14, Credit Quality 67, Liquidity 0, Resilience 7)
  Leg: SELL Put $53.00 mid 1.04
  Leg: BUY Put $52.00 mid 0.84
  Spot $58.59  Credit $0.20  Width $1.00  POP 80%
  Early-red M2M flip: $56.16 (4.15% below spot)
  Expiration breakeven: $52.80  Resilience: 0.07
  Exits: 50% at $0.10, 25% at $0.15
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-31 (14 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 99, M2M Distance 15, Credit Quality 62, Liquidity 0, Resilience 7)
  Leg: SELL Put $53.00 mid 1.04
  Leg: BUY Put $51.00 mid 0.67
  Spot $58.59  Credit $0.38  Width $2.00  POP 80%
  Early-red M2M flip: $56.03 (4.37% below spot)
  Expiration breakeven: $52.62  Resilience: 0.07
  Exits: 50% at $0.19, 25% at $0.28
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.