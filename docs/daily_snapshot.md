# Grant Options Income System — Daily Snapshot

Generated: 2026-12-30 20:02 UTC (live data)
Generated (Pacific): Wednesday, December 30, 2026 at 12:02 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- NVDA: score 0.73, spot $135.93, near-ATM IV 50.2%, ATR $6.45
- UNH: score 0.66, spot $349.73, near-ATM IV 40.7%, ATR $8.30
- CAT: score 0.63, spot $572.84, near-ATM IV 37.7%, ATR $16.37
- MS: score 0.58, spot $164.33, near-ATM IV 37.1%, ATR $3.38
- TSLA: score 0.57, spot $384.62, near-ATM IV 41.1%, ATR $13.13
- AMD: score 0.56, spot $471.48, near-ATM IV 59.9%, ATR $27.73
- MSFT: score 0.51, spot $459.36, near-ATM IV 31.6%, ATR $11.16
- JPM: score 0.49, spot $307.92, near-ATM IV 30.0%, ATR $5.35

## Trade Proposals
### #1: MS BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 51/100 (POP Fit 64, M2M Distance 23, Credit Quality 96, Liquidity 0, Resilience 85)
  Leg: SELL Put $157.50 mid 2.40
  Leg: BUY Put $152.50 mid 0.96
  Spot $164.33  Credit $1.44  Width $5.00  POP 73%
  Early-red M2M flip: $157.74 (4.01% below spot)
  Expiration breakeven: $156.06  Resilience: 0.85
  Exits: 50% at $0.72, 25% at $1.08
  Validation: VALID

### #2: MS BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 51/100 (POP Fit 64, M2M Distance 23, Credit Quality 96, Liquidity 0, Resilience 85)
  Leg: SELL Put $157.50 mid 2.40
  Leg: BUY Put $152.50 mid 0.96
  Spot $164.33  Credit $1.44  Width $5.00  POP 73%
  Early-red M2M flip: $157.74 (4.01% below spot)
  Expiration breakeven: $156.06  Resilience: 0.85
  Exits: 50% at $0.72, 25% at $1.08
  Validation: VALID

### #3: NVDA BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 40/100 (POP Fit 89, M2M Distance 14, Credit Quality 77, Liquidity 90, Resilience 3)
  Leg: SELL Put $126.00 mid 2.20
  Leg: BUY Put $125.00 mid 1.97
  Spot $135.96  Credit $0.23  Width $1.00  POP 78%
  Early-red M2M flip: $131.58 (3.23% below spot)
  Expiration breakeven: $125.77  Resilience: 0.03
  Exits: 50% at $0.12, 25% at $0.17
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #4: NVDA BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 37/100 (POP Fit 89, M2M Distance 14, Credit Quality 59, Liquidity 91, Resilience 5)
  Leg: SELL Put $126.00 mid 2.20
  Leg: BUY Put $120.00 mid 1.13
  Spot $135.96  Credit $1.07  Width $6.00  POP 78%
  Early-red M2M flip: $131.37 (3.38% below spot)
  Expiration breakeven: $124.94  Resilience: 0.05
  Exits: 50% at $0.53, 25% at $0.80
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #5: AMD BEAR_CALL exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 70, M2M Distance 14, Credit Quality 88, Liquidity 43, Resilience 3)
  Leg: SELL Call $515.00 mid 8.93
  Leg: BUY Call $520.00 mid 7.60
  Spot $471.41  Credit $1.33  Width $5.00  POP 74%
  Early-red M2M flip: $489.85 (3.91% above spot)
  Expiration breakeven: $516.33  Resilience: 0.03
  Exits: 50% at $0.66, 25% at $0.99
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #6: AMD BEAR_CALL exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 70, M2M Distance 14, Credit Quality 88, Liquidity 43, Resilience 3)
  Leg: SELL Call $515.00 mid 8.93
  Leg: BUY Call $520.00 mid 7.60
  Spot $471.41  Credit $1.33  Width $5.00  POP 74%
  Early-red M2M flip: $489.85 (3.91% above spot)
  Expiration breakeven: $516.33  Resilience: 0.03
  Exits: 50% at $0.66, 25% at $0.99
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #7: UNH BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 59, M2M Distance 13, Credit Quality 97, Liquidity 49, Resilience 12)
  Leg: SELL Put $335.00 mid 5.83
  Leg: BUY Put $332.50 mid 5.10
  Spot $349.73  Credit $0.73  Width $2.50  POP 72%
  Early-red M2M flip: $340.72 (2.58% below spot)
  Expiration breakeven: $334.27  Resilience: 0.12
  Exits: 50% at $0.36, 25% at $0.54
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #8: UNH BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 59, M2M Distance 13, Credit Quality 97, Liquidity 49, Resilience 12)
  Leg: SELL Put $335.00 mid 5.83
  Leg: BUY Put $332.50 mid 5.10
  Spot $349.73  Credit $0.73  Width $2.50  POP 72%
  Early-red M2M flip: $340.72 (2.58% below spot)
  Expiration breakeven: $334.27  Resilience: 0.12
  Exits: 50% at $0.36, 25% at $0.54
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #9: TSLA BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 71, M2M Distance 13, Credit Quality 80, Liquidity 63, Resilience 3)
  Leg: SELL Put $365.00 mid 6.10
  Leg: BUY Put $360.00 mid 4.90
  Spot $384.73  Credit $1.20  Width $5.00  POP 74%
  Early-red M2M flip: $375.00 (2.53% below spot)
  Expiration breakeven: $363.80  Resilience: 0.03
  Exits: 50% at $0.60, 25% at $0.90
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #10: TSLA BULL_PUT exp 2027-01-15 (16 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 71, M2M Distance 13, Credit Quality 80, Liquidity 63, Resilience 3)
  Leg: SELL Put $365.00 mid 6.10
  Leg: BUY Put $360.00 mid 4.90
  Spot $384.73  Credit $1.20  Width $5.00  POP 74%
  Early-red M2M flip: $375.00 (2.53% below spot)
  Expiration breakeven: $363.80  Resilience: 0.03
  Exits: 50% at $0.60, 25% at $0.90
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.