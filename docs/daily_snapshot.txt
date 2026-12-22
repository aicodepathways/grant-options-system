# Grant Options Income System — Daily Snapshot

Generated: 2026-12-22 19:49 UTC (live data)
Generated (Pacific): Tuesday, December 22, 2026 at 11:49 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.61, spot $56.69, near-ATM IV 60.6%, ATR $3.49
- UNH: score 0.51, spot $345.23, near-ATM IV 27.2%, ATR $9.48

## Trade Proposals
### #1: INTC BULL_PUT exp 2027-01-08 (17 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 97, M2M Distance 14, Credit Quality 70, Liquidity 32, Resilience 5)
  Leg: SELL Put $51.00 mid 0.96
  Leg: BUY Put $50.00 mid 0.75
  Spot $56.69  Credit $0.21  Width $1.00  POP 81%
  Early-red M2M flip: $54.30 (4.20% below spot)
  Expiration breakeven: $50.79  Resilience: 0.05
  Exits: 50% at $0.10, 25% at $0.16
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2027-01-08 (17 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 97, M2M Distance 15, Credit Quality 56, Liquidity 37, Resilience 7)
  Leg: SELL Put $51.00 mid 0.96
  Leg: BUY Put $48.00 mid 0.46
  Spot $56.69  Credit $0.50  Width $3.00  POP 81%
  Early-red M2M flip: $54.25 (4.29% below spot)
  Expiration breakeven: $50.50  Resilience: 0.07
  Exits: 50% at $0.25, 25% at $0.38
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #3: UNH BULL_PUT exp 2027-01-08 (17 DTE)
  Mode: INCOME
  Overall score: 20/100 (POP Fit 96, M2M Distance 12, Credit Quality 61, Liquidity 0, Resilience 2)
  Leg: SELL Put $330.00 mid 2.66
  Leg: BUY Put $325.00 mid 1.73
  Spot $345.25  Credit $0.92  Width $5.00  POP 79%
  Early-red M2M flip: $339.62 (1.63% below spot)
  Expiration breakeven: $329.08  Resilience: 0.02
  Exits: 50% at $0.46, 25% at $0.69
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #4: UNH BULL_PUT exp 2027-01-08 (17 DTE)
  Mode: INCOME
  Overall score: 20/100 (POP Fit 96, M2M Distance 12, Credit Quality 61, Liquidity 0, Resilience 2)
  Leg: SELL Put $330.00 mid 2.66
  Leg: BUY Put $325.00 mid 1.73
  Spot $345.25  Credit $0.92  Width $5.00  POP 79%
  Early-red M2M flip: $339.62 (1.63% below spot)
  Expiration breakeven: $329.08  Resilience: 0.02
  Exits: 50% at $0.46, 25% at $0.69
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.