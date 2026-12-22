# Grant Options Income System — Daily Snapshot

Generated: 2026-12-22 22:46 UTC (live data)
Generated (Pacific): Tuesday, December 22, 2026 at 02:46 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.63, spot $56.87, near-ATM IV 59.3%, ATR $3.49

## Trade Proposals
### #1: INTC BULL_PUT exp 2027-01-08 (17 DTE)
  Mode: INCOME
  Overall score: 24/100 (POP Fit 92, M2M Distance 14, Credit Quality 60, Liquidity 0, Resilience 3)
  Leg: SELL Put $51.00 mid 0.89
  Leg: BUY Put $50.00 mid 0.71
  Spot $56.87  Credit $0.18  Width $1.00  POP 82%
  Early-red M2M flip: $54.65 (3.90% below spot)
  Expiration breakeven: $50.82  Resilience: 0.03
  Exits: 50% at $0.09, 25% at $0.13
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2027-01-08 (17 DTE)
  Mode: INCOME
  Overall score: 24/100 (POP Fit 92, M2M Distance 14, Credit Quality 56, Liquidity 0, Resilience 5)
  Leg: SELL Put $51.00 mid 0.89
  Leg: BUY Put $49.00 mid 0.55
  Spot $56.87  Credit $0.33  Width $2.00  POP 82%
  Early-red M2M flip: $54.55 (4.08% below spot)
  Expiration breakeven: $50.66  Resilience: 0.05
  Exits: 50% at $0.17, 25% at $0.25
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.