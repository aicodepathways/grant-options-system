# Grant Options Income System — Daily Snapshot

Generated: 2026-12-04 21:21 UTC (live data)
Generated (Pacific): Friday, December 04, 2026 at 01:21 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 21.82 elevated (>20.0)

## Candidates
- INTC: score 0.47, spot $58.51, near-ATM IV 76.7%, ATR $4.53

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-18 (14 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 86, M2M Distance 15, Credit Quality 58, Liquidity 33, Resilience 7)
  Leg: SELL Put $51.00 mid 1.04
  Leg: BUY Put $50.00 mid 0.86
  Spot $58.51  Credit $0.18  Width $1.00  POP 83%
  Early-red M2M flip: $55.49 (5.16% below spot)
  Expiration breakeven: $50.83  Resilience: 0.07
  Exits: 50% at $0.09, 25% at $0.13
  Validation: INVALID (IV blew out: max leg IV 82% > cap 80%)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-18 (14 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 86, M2M Distance 18, Credit Quality 68, Liquidity 0, Resilience 13)
  Leg: SELL Put $51.00 mid 1.04
  Leg: BUY Put $49.00 mid 0.62
  Spot $58.51  Credit $0.41  Width $2.00  POP 83%
  Early-red M2M flip: $55.00 (6.00% below spot)
  Expiration breakeven: $50.59  Resilience: 0.13
  Exits: 50% at $0.21, 25% at $0.31
  Validation: INVALID (IV blew out: max leg IV 82% > cap 80%)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.