# Grant Options Income System — Daily Snapshot

Generated: 2026-12-18 23:13 UTC (live data)
Generated (Pacific): Friday, December 18, 2026 at 03:13 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.66, spot $58.80, near-ATM IV 59.4%, ATR $3.55

## Trade Proposals
### #1: INTC BULL_PUT exp 2027-01-08 (21 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 92, M2M Distance 14, Credit Quality 87, Liquidity 0, Resilience 3)
  Leg: SELL Put $53.00 mid 1.28
  Leg: BUY Put $52.00 mid 1.02
  Spot $58.80  Credit $0.26  Width $1.00  POP 78%
  Early-red M2M flip: $56.16 (4.49% below spot)
  Expiration breakeven: $52.74  Resilience: 0.03
  Exits: 50% at $0.13, 25% at $0.19
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2027-01-08 (21 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 92, M2M Distance 14, Credit Quality 80, Liquidity 0, Resilience 5)
  Leg: SELL Put $53.00 mid 1.28
  Leg: BUY Put $51.00 mid 0.80
  Spot $58.80  Credit $0.48  Width $2.00  POP 78%
  Early-red M2M flip: $56.14 (4.52% below spot)
  Expiration breakeven: $52.52  Resilience: 0.05
  Exits: 50% at $0.24, 25% at $0.36
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.