# Grant Options Income System — Daily Snapshot

Generated: 2027-01-02 00:58 UTC (live data)
Generated (Pacific): Friday, January 01, 2027 at 04:58 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- NVDA: score 0.73, spot $134.85, near-ATM IV 51.5%, ATR $6.09
- TSLA: score 0.64, spot $389.99, near-ATM IV 45.4%, ATR $12.62
- AMD: score 0.54, spot $466.37, near-ATM IV 62.7%, ATR $25.75
- GLD: score 0.47, spot $326.88, near-ATM IV 27.1%, ATR $5.13
- AAPL: score 0.36, spot $337.33, near-ATM IV 24.3%, ATR $5.62

## Trade Proposals
### #1: TSLA BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 58, M2M Distance 15, Credit Quality 88, Liquidity 35, Resilience 22)
  Leg: SELL Put $370.00 mid 8.25
  Leg: BUY Put $365.00 mid 6.92
  Spot $389.99  Credit $1.33  Width $5.00  POP 72%
  Early-red M2M flip: $376.30 (3.51% below spot)
  Expiration breakeven: $368.68  Resilience: 0.22
  Exits: 50% at $0.66, 25% at $0.99
  Validation: VALID
  Flags: EARLY_RED_VULNERABLE

### #2: TSLA BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 58, M2M Distance 15, Credit Quality 88, Liquidity 35, Resilience 22)
  Leg: SELL Put $370.00 mid 8.25
  Leg: BUY Put $365.00 mid 6.92
  Spot $389.99  Credit $1.33  Width $5.00  POP 72%
  Early-red M2M flip: $376.30 (3.51% below spot)
  Expiration breakeven: $368.68  Resilience: 0.22
  Exits: 50% at $0.66, 25% at $0.99
  Validation: VALID
  Flags: EARLY_RED_VULNERABLE

### #3: NVDA BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 78, M2M Distance 12, Credit Quality 71, Liquidity 54, Resilience 3)
  Leg: SELL Put $125.00 mid 2.79
  Leg: BUY Put $120.00 mid 1.73
  Spot $134.85  Credit $1.06  Width $5.00  POP 76%
  Early-red M2M flip: $130.30 (3.37% below spot)
  Expiration breakeven: $123.94  Resilience: 0.03
  Exits: 50% at $0.53, 25% at $0.80
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #4: NVDA BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 78, M2M Distance 12, Credit Quality 71, Liquidity 54, Resilience 3)
  Leg: SELL Put $125.00 mid 2.79
  Leg: BUY Put $120.00 mid 1.73
  Spot $134.85  Credit $1.06  Width $5.00  POP 76%
  Early-red M2M flip: $130.30 (3.37% below spot)
  Expiration breakeven: $123.94  Resilience: 0.03
  Exits: 50% at $0.53, 25% at $0.80
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #5: AMD BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 79, M2M Distance 14, Credit Quality 100, Liquidity 0, Resilience 3)
  Leg: SELL Put $425.00 mid 11.95
  Leg: BUY Put $420.00 mid 10.45
  Spot $466.37  Credit $1.50  Width $5.00  POP 76%
  Early-red M2M flip: $445.00 (4.58% below spot)
  Expiration breakeven: $423.50  Resilience: 0.03
  Exits: 50% at $0.75, 25% at $1.12
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #6: AMD BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 79, M2M Distance 14, Credit Quality 100, Liquidity 0, Resilience 3)
  Leg: SELL Put $425.00 mid 11.95
  Leg: BUY Put $420.00 mid 10.45
  Spot $466.37  Credit $1.50  Width $5.00  POP 76%
  Early-red M2M flip: $445.00 (4.58% below spot)
  Expiration breakeven: $423.50  Resilience: 0.03
  Exits: 50% at $0.75, 25% at $1.12
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #7: AAPL BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 18/100 (POP Fit 78, M2M Distance 12, Credit Quality 60, Liquidity 9, Resilience 7)
  Leg: SELL Put $325.00 mid 3.27
  Leg: BUY Put $320.00 mid 2.38
  Spot $337.33  Credit $0.90  Width $5.00  POP 76%
  Early-red M2M flip: $332.18 (1.53% below spot)
  Expiration breakeven: $324.10  Resilience: 0.07
  Exits: 50% at $0.45, 25% at $0.67
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #8: AAPL BULL_PUT exp 2027-01-22 (20 DTE)
  Mode: INCOME
  Overall score: 18/100 (POP Fit 78, M2M Distance 12, Credit Quality 60, Liquidity 9, Resilience 7)
  Leg: SELL Put $325.00 mid 3.27
  Leg: BUY Put $320.00 mid 2.38
  Spot $337.33  Credit $0.90  Width $5.00  POP 76%
  Early-red M2M flip: $332.18 (1.53% below spot)
  Expiration breakeven: $324.10  Resilience: 0.07
  Exits: 50% at $0.45, 25% at $0.67
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.