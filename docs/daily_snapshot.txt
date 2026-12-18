# Grant Options Income System — Daily Snapshot

Generated: 2026-12-18 17:59 UTC (live data)
Generated (Pacific): Friday, December 18, 2026 at 09:59 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.65, spot $57.85, near-ATM IV 61.1%, ATR $3.53

## Trade Proposals
### #1: INTC BULL_PUT exp 2027-01-08 (21 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 96, M2M Distance 12, Credit Quality 67, Liquidity 29, Resilience 3)
  Leg: SELL Put $52.00 mid 1.17
  Leg: BUY Put $50.00 mid 0.78
  Spot $57.88  Credit $0.40  Width $2.00  POP 79%
  Early-red M2M flip: $55.50 (4.11% below spot)
  Expiration breakeven: $51.60  Resilience: 0.03
  Exits: 50% at $0.20, 25% at $0.30
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2027-01-08 (21 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 96, M2M Distance 12, Credit Quality 72, Liquidity 20, Resilience 2)
  Leg: SELL Put $52.00 mid 1.17
  Leg: BUY Put $51.00 mid 0.96
  Spot $57.88  Credit $0.21  Width $1.00  POP 79%
  Early-red M2M flip: $55.57 (3.99% below spot)
  Expiration breakeven: $51.78  Resilience: 0.02
  Exits: 50% at $0.11, 25% at $0.16
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.