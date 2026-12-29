# Grant Options Income System — Daily Snapshot

Generated: 2026-12-29 00:16 UTC (live data)
Generated (Pacific): Monday, December 28, 2026 at 04:16 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_TREND
Decision: DEPLOY
Size multiplier: 1.00
  - SPX above slow SMA — benign trend

## Candidates
- NVDA: score 0.71, spot $141.85, near-ATM IV 50.0%, ATR $6.51
- UNH: score 0.66, spot $355.21, near-ATM IV 41.3%, ATR $9.08
- INTC: score 0.59, spot $58.44, near-ATM IV 61.8%, ATR $3.10
- ORCL: score 0.58, spot $117.71, near-ATM IV 51.6%, ATR $5.60
- MS: score 0.56, spot $167.95, near-ATM IV 36.5%, ATR $3.64
- GS: score 0.50, spot $817.37, near-ATM IV 31.3%, ATR $18.19
- GLD: score 0.45, spot $329.02, near-ATM IV 25.8%, ATR $6.19

## Trade Proposals
### #1: UNH BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 46/100 (POP Fit 59, M2M Distance 19, Credit Quality 90, Liquidity 0, Resilience 73)
  Leg: SELL Put $340.00 mid 5.97
  Leg: BUY Put $337.50 mid 5.30
  Spot $355.21  Credit $0.67  Width $2.50  POP 72%
  Early-red M2M flip: $341.61 (3.83% below spot)
  Expiration breakeven: $339.32  Resilience: 0.73
  Exits: 50% at $0.34, 25% at $0.51
  Validation: VALID

### #2: UNH BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 46/100 (POP Fit 59, M2M Distance 19, Credit Quality 90, Liquidity 0, Resilience 73)
  Leg: SELL Put $340.00 mid 5.97
  Leg: BUY Put $337.50 mid 5.30
  Spot $355.21  Credit $0.67  Width $2.50  POP 72%
  Early-red M2M flip: $341.61 (3.83% below spot)
  Expiration breakeven: $339.32  Resilience: 0.73
  Exits: 50% at $0.34, 25% at $0.51
  Validation: VALID

### #3: NVDA BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 34/100 (POP Fit 85, M2M Distance 13, Credit Quality 78, Liquidity 54, Resilience 3)
  Leg: SELL Put $132.00 mid 2.37
  Leg: BUY Put $131.00 mid 2.13
  Spot $141.85  Credit $0.24  Width $1.00  POP 77%
  Early-red M2M flip: $137.54 (3.04% below spot)
  Expiration breakeven: $131.76  Resilience: 0.03
  Exits: 50% at $0.12, 25% at $0.18
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #4: GS BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 33/100 (POP Fit 62, M2M Distance 16, Credit Quality 63, Liquidity 14, Resilience 52)
  Leg: SELL Put $790.00 mid 10.00
  Leg: BUY Put $785.00 mid 9.05
  Spot $817.37  Credit $0.95  Width $5.00  POP 72%
  Early-red M2M flip: $797.15 (2.47% below spot)
  Expiration breakeven: $789.05  Resilience: 0.52
  Exits: 50% at $0.47, 25% at $0.71
  Validation: VALID
  Flags: M2M_WARN

### #5: GS BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 33/100 (POP Fit 62, M2M Distance 16, Credit Quality 63, Liquidity 14, Resilience 52)
  Leg: SELL Put $790.00 mid 10.00
  Leg: BUY Put $785.00 mid 9.05
  Spot $817.37  Credit $0.95  Width $5.00  POP 72%
  Early-red M2M flip: $797.15 (2.47% below spot)
  Expiration breakeven: $789.05  Resilience: 0.52
  Exits: 50% at $0.47, 25% at $0.71
  Validation: VALID
  Flags: M2M_WARN

### #6: INTC BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 33/100 (POP Fit 96, M2M Distance 13, Credit Quality 73, Liquidity 36, Resilience 7)
  Leg: SELL Put $53.00 mid 1.08
  Leg: BUY Put $52.00 mid 0.86
  Spot $58.44  Credit $0.22  Width $1.00  POP 79%
  Early-red M2M flip: $56.10 (4.01% below spot)
  Expiration breakeven: $52.78  Resilience: 0.07
  Exits: 50% at $0.11, 25% at $0.16
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #7: NVDA BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 85, M2M Distance 13, Credit Quality 67, Liquidity 53, Resilience 3)
  Leg: SELL Put $132.00 mid 2.37
  Leg: BUY Put $128.00 mid 1.56
  Spot $141.85  Credit $0.81  Width $4.00  POP 77%
  Early-red M2M flip: $137.44 (3.11% below spot)
  Expiration breakeven: $131.19  Resilience: 0.03
  Exits: 50% at $0.40, 25% at $0.60
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #8: INTC BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 96, M2M Distance 14, Credit Quality 62, Liquidity 39, Resilience 7)
  Leg: SELL Put $53.00 mid 1.08
  Leg: BUY Put $50.00 mid 0.53
  Spot $58.44  Credit $0.55  Width $3.00  POP 79%
  Early-red M2M flip: $55.98 (4.22% below spot)
  Expiration breakeven: $52.45  Resilience: 0.07
  Exits: 50% at $0.28, 25% at $0.42
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #9: ORCL BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 88, M2M Distance 14, Credit Quality 67, Liquidity 19, Resilience 5)
  Leg: SELL Put $109.00 mid 1.98
  Leg: BUY Put $105.00 mid 1.18
  Spot $117.71  Credit $0.80  Width $4.00  POP 78%
  Early-red M2M flip: $113.72 (3.39% below spot)
  Expiration breakeven: $108.19  Resilience: 0.05
  Exits: 50% at $0.40, 25% at $0.60
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #10: ORCL BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 88, M2M Distance 14, Credit Quality 67, Liquidity 19, Resilience 5)
  Leg: SELL Put $109.00 mid 1.98
  Leg: BUY Put $105.00 mid 1.18
  Spot $117.71  Credit $0.80  Width $4.00  POP 78%
  Early-red M2M flip: $113.72 (3.39% below spot)
  Expiration breakeven: $108.19  Resilience: 0.05
  Exits: 50% at $0.40, 25% at $0.60
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.