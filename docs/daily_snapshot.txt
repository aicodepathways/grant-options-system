# Grant Options Income System — Daily Snapshot

Generated: 2026-12-15 14:51 UTC (live data)
Generated (Pacific): Tuesday, December 15, 2026 at 06:51 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: ELEVATED_VOL
Decision: DEPLOY
Size multiplier: 0.50
  - VIX 23.85 elevated (>20.0)

## Candidates
- INTC: score 0.51, spot $52.12, near-ATM IV 73.8%, ATR $3.54

## Trade Proposals
### #1: INTC BEAR_CALL exp 2026-12-31 (16 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 57, M2M Distance 15, Credit Quality 97, Liquidity 0, Resilience 5)
  Leg: SELL Call $58.00 mid 1.44
  Leg: BUY Call $59.00 mid 1.15
  Spot $52.23  Credit $0.29  Width $1.00  POP 71%
  Early-red M2M flip: $54.90 (5.12% above spot)
  Expiration breakeven: $58.29  Resilience: 0.05
  Exits: 50% at $0.15, 25% at $0.22
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-31 (16 DTE)
  Mode: INCOME
  Overall score: 25/100 (POP Fit 87, M2M Distance 14, Credit Quality 65, Liquidity 0, Resilience 7)
  Leg: SELL Put $46.00 mid 0.86
  Leg: BUY Put $45.00 mid 0.67
  Spot $52.23  Credit $0.20  Width $1.00  POP 83%
  Early-red M2M flip: $49.69 (4.86% below spot)
  Expiration breakeven: $45.80  Resilience: 0.07
  Exits: 50% at $0.10, 25% at $0.15
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.