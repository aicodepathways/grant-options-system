# Grant Options Income System — Daily Snapshot

Generated: 2026-12-25 19:11 UTC (live data)
Generated (Pacific): Friday, December 25, 2026 at 11:11 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_TREND
Decision: DEPLOY
Size multiplier: 1.00
  - SPX above slow SMA — benign trend

## Candidates
- NVDA: score 0.70, spot $141.83, near-ATM IV 44.8%, ATR $7.06
- INTC: score 0.66, spot $57.07, near-ATM IV 55.7%, ATR $3.20
- GLD: score 0.44, spot $332.44, near-ATM IV 23.7%, ATR $6.15

## Trade Proposals
### #1: GLD BULL_PUT exp 2027-01-15 (21 DTE)
  Mode: INCOME
  Overall score: 33/100 (POP Fit 60, M2M Distance 18, Credit Quality 100, Liquidity 43, Resilience 25)
  Leg: SELL Put $323.00 mid 3.67
  Leg: BUY Put $322.00 mid 3.38
  Spot $332.44  Credit $0.30  Width $1.00  POP 72%
  Early-red M2M flip: $324.99 (2.24% below spot)
  Expiration breakeven: $322.70  Resilience: 0.25
  Exits: 50% at $0.15, 25% at $0.22
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #2: NVDA BULL_PUT exp 2027-01-15 (21 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 99, M2M Distance 14, Credit Quality 57, Liquidity 38, Resilience 7)
  Leg: SELL Put $130.00 mid 2.13
  Leg: BUY Put $125.00 mid 1.29
  Spot $141.83  Credit $0.85  Width $5.00  POP 80%
  Early-red M2M flip: $136.92 (3.46% below spot)
  Expiration breakeven: $129.15  Resilience: 0.07
  Exits: 50% at $0.42, 25% at $0.64
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #3: NVDA BULL_PUT exp 2027-01-15 (21 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 99, M2M Distance 14, Credit Quality 57, Liquidity 38, Resilience 7)
  Leg: SELL Put $130.00 mid 2.13
  Leg: BUY Put $125.00 mid 1.29
  Spot $141.83  Credit $0.85  Width $5.00  POP 80%
  Early-red M2M flip: $136.92 (3.46% below spot)
  Expiration breakeven: $129.15  Resilience: 0.07
  Exits: 50% at $0.42, 25% at $0.64
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #4: GLD BULL_PUT exp 2027-01-15 (21 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 60, M2M Distance 12, Credit Quality 90, Liquidity 57, Resilience 5)
  Leg: SELL Put $323.00 mid 3.67
  Leg: BUY Put $320.00 mid 2.87
  Spot $332.44  Credit $0.81  Width $3.00  POP 72%
  Early-red M2M flip: $327.21 (1.57% below spot)
  Expiration breakeven: $322.19  Resilience: 0.05
  Exits: 50% at $0.40, 25% at $0.61
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #5: INTC BULL_PUT exp 2027-01-08 (14 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 92, M2M Distance 16, Credit Quality 68, Liquidity 0, Resilience 7)
  Leg: SELL Put $52.00 mid 0.76
  Leg: BUY Put $51.00 mid 0.55
  Spot $57.07  Credit $0.21  Width $1.00  POP 82%
  Early-red M2M flip: $54.79 (3.99% below spot)
  Expiration breakeven: $51.80  Resilience: 0.07
  Exits: 50% at $0.10, 25% at $0.15
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #6: INTC BULL_PUT exp 2027-01-15 (21 DTE)
  Mode: INCOME
  Overall score: 26/100 (POP Fit 80, M2M Distance 14, Credit Quality 44, Liquidity 47, Resilience 5)
  Leg: SELL Put $50.00 mid 0.82
  Leg: BUY Put $47.00 mid 0.43
  Spot $57.07  Credit $0.40  Width $3.00  POP 84%
  Early-red M2M flip: $54.65 (4.23% below spot)
  Expiration breakeven: $49.60  Resilience: 0.05
  Exits: 50% at $0.20, 25% at $0.30
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.