# Grant Options Income System — Daily Snapshot

Generated: 2026-12-23 23:53 UTC (live data)
Generated (Pacific): Wednesday, December 23, 2026 at 03:53 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.67, spot $58.00, near-ATM IV 54.9%, ATR $3.50

## Trade Proposals
### #1: INTC BEAR_CALL exp 2027-01-08 (16 DTE)
  Mode: INCOME
  Overall score: 22/100 (POP Fit 87, M2M Distance 13, Credit Quality 58, Liquidity 0, Resilience 2)
  Leg: SELL Call $64.00 mid 0.89
  Leg: BUY Call $65.00 mid 0.71
  Spot $58.00  Credit $0.18  Width $1.00  POP 77%
  Early-red M2M flip: $59.97 (3.39% above spot)
  Expiration breakeven: $64.17  Resilience: 0.02
  Exits: 50% at $0.09, 25% at $0.13
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2027-01-08 (16 DTE)
  Mode: INCOME
  Overall score: 21/100 (POP Fit 81, M2M Distance 15, Credit Quality 53, Liquidity 0, Resilience 5)
  Leg: SELL Put $52.00 mid 0.70
  Leg: BUY Put $51.00 mid 0.54
  Spot $58.00  Credit $0.16  Width $1.00  POP 84%
  Early-red M2M flip: $55.78 (3.83% below spot)
  Expiration breakeven: $51.84  Resilience: 0.05
  Exits: 50% at $0.08, 25% at $0.12
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.