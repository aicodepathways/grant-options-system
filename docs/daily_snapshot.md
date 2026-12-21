# Grant Options Income System — Daily Snapshot

Generated: 2026-12-21 21:26 UTC (live data)
Generated (Pacific): Monday, December 21, 2026 at 01:26 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.67, spot $59.20, near-ATM IV 58.2%, ATR $3.49

## Trade Proposals
### #1: INTC BULL_PUT exp 2027-01-08 (18 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 96, M2M Distance 16, Credit Quality 80, Liquidity 0, Resilience 7)
  Leg: SELL Put $53.00 mid 1.03
  Leg: BUY Put $52.00 mid 0.79
  Spot $59.20  Credit $0.24  Width $1.00  POP 81%
  Early-red M2M flip: $56.50 (4.56% below spot)
  Expiration breakeven: $52.76  Resilience: 0.07
  Exits: 50% at $0.12, 25% at $0.18
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2027-01-08 (18 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 96, M2M Distance 16, Credit Quality 70, Liquidity 0, Resilience 7)
  Leg: SELL Put $53.00 mid 1.03
  Leg: BUY Put $51.00 mid 0.61
  Spot $59.20  Credit $0.42  Width $2.00  POP 81%
  Early-red M2M flip: $56.52 (4.53% below spot)
  Expiration breakeven: $52.58  Resilience: 0.07
  Exits: 50% at $0.21, 25% at $0.32
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.