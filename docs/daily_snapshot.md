# Grant Options Income System — Daily Snapshot

Generated: 2026-12-28 23:11 UTC (live data)
Generated (Pacific): Monday, December 28, 2026 at 03:11 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_TREND
Decision: DEPLOY
Size multiplier: 1.00
  - SPX above slow SMA — benign trend

## Candidates
- NVDA: score 0.73, spot $141.85, near-ATM IV 48.7%, ATR $6.51
- UNH: score 0.65, spot $355.21, near-ATM IV 40.2%, ATR $9.08
- INTC: score 0.61, spot $58.44, near-ATM IV 60.2%, ATR $3.10
- ORCL: score 0.59, spot $117.71, near-ATM IV 50.4%, ATR $5.60
- MS: score 0.54, spot $167.95, near-ATM IV 35.5%, ATR $3.64
- GS: score 0.50, spot $817.37, near-ATM IV 30.4%, ATR $18.19
- GLD: score 0.44, spot $329.02, near-ATM IV 25.1%, ATR $6.19

## Trade Proposals
### #1: UNH BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 46/100 (POP Fit 59, M2M Distance 19, Credit Quality 90, Liquidity 0, Resilience 73)
  Leg: SELL Put $340.00 mid 5.97
  Leg: BUY Put $337.50 mid 5.30
  Spot $355.21  Credit $0.67  Width $2.50  POP 72%
  Early-red M2M flip: $341.53 (3.85% below spot)
  Expiration breakeven: $339.32  Resilience: 0.73
  Exits: 50% at $0.34, 25% at $0.51
  Validation: VALID

### #2: UNH BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 46/100 (POP Fit 59, M2M Distance 19, Credit Quality 90, Liquidity 0, Resilience 73)
  Leg: SELL Put $340.00 mid 5.97
  Leg: BUY Put $337.50 mid 5.30
  Spot $355.21  Credit $0.67  Width $2.50  POP 72%
  Early-red M2M flip: $341.53 (3.85% below spot)
  Expiration breakeven: $339.32  Resilience: 0.73
  Exits: 50% at $0.34, 25% at $0.51
  Validation: VALID

### #3: GS BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 34/100 (POP Fit 62, M2M Distance 16, Credit Quality 63, Liquidity 14, Resilience 53)
  Leg: SELL Put $790.00 mid 10.00
  Leg: BUY Put $785.00 mid 9.05
  Spot $817.37  Credit $0.95  Width $5.00  POP 72%
  Early-red M2M flip: $796.88 (2.51% below spot)
  Expiration breakeven: $789.05  Resilience: 0.53
  Exits: 50% at $0.47, 25% at $0.71
  Validation: VALID
  Flags: M2M_WARN

### #4: GS BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 34/100 (POP Fit 62, M2M Distance 16, Credit Quality 63, Liquidity 14, Resilience 53)
  Leg: SELL Put $790.00 mid 10.00
  Leg: BUY Put $785.00 mid 9.05
  Spot $817.37  Credit $0.95  Width $5.00  POP 72%
  Early-red M2M flip: $796.88 (2.51% below spot)
  Expiration breakeven: $789.05  Resilience: 0.53
  Exits: 50% at $0.47, 25% at $0.71
  Validation: VALID
  Flags: M2M_WARN

### #5: INTC BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 95, M2M Distance 13, Credit Quality 73, Liquidity 36, Resilience 5)
  Leg: SELL Put $53.00 mid 1.08
  Leg: BUY Put $52.00 mid 0.86
  Spot $58.44  Credit $0.22  Width $1.00  POP 79%
  Early-red M2M flip: $56.16 (3.90% below spot)
  Expiration breakeven: $52.78  Resilience: 0.05
  Exits: 50% at $0.11, 25% at $0.16
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #6: INTC BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 95, M2M Distance 14, Credit Quality 62, Liquidity 39, Resilience 7)
  Leg: SELL Put $53.00 mid 1.08
  Leg: BUY Put $50.00 mid 0.53
  Spot $58.44  Credit $0.55  Width $3.00  POP 79%
  Early-red M2M flip: $56.04 (4.11% below spot)
  Expiration breakeven: $52.45  Resilience: 0.07
  Exits: 50% at $0.28, 25% at $0.42
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #7: NVDA BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 29/100 (POP Fit 84, M2M Distance 13, Credit Quality 73, Liquidity 29, Resilience 5)
  Leg: SELL Put $132.00 mid 2.37
  Leg: BUY Put $129.00 mid 1.71
  Spot $141.85  Credit $0.66  Width $3.00  POP 77%
  Early-red M2M flip: $137.31 (3.20% below spot)
  Expiration breakeven: $131.34  Resilience: 0.05
  Exits: 50% at $0.33, 25% at $0.50
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #8: ORCL BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 88, M2M Distance 13, Credit Quality 67, Liquidity 19, Resilience 5)
  Leg: SELL Put $109.00 mid 1.98
  Leg: BUY Put $105.00 mid 1.18
  Spot $117.71  Credit $0.80  Width $4.00  POP 78%
  Early-red M2M flip: $113.78 (3.33% below spot)
  Expiration breakeven: $108.19  Resilience: 0.05
  Exits: 50% at $0.40, 25% at $0.60
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #9: ORCL BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 88, M2M Distance 13, Credit Quality 67, Liquidity 19, Resilience 5)
  Leg: SELL Put $109.00 mid 1.98
  Leg: BUY Put $105.00 mid 1.18
  Spot $117.71  Credit $0.80  Width $4.00  POP 78%
  Early-red M2M flip: $113.78 (3.33% below spot)
  Expiration breakeven: $108.19  Resilience: 0.05
  Exits: 50% at $0.40, 25% at $0.60
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #10: GLD BULL_PUT exp 2027-01-15 (18 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 69, M2M Distance 13, Credit Quality 85, Liquidity 50, Resilience 7)
  Leg: SELL Put $319.00 mid 3.22
  Leg: BUY Put $318.00 mid 2.97
  Spot $329.02  Credit $0.25  Width $1.00  POP 74%
  Early-red M2M flip: $323.84 (1.58% below spot)
  Expiration breakeven: $318.75  Resilience: 0.07
  Exits: 50% at $0.13, 25% at $0.19
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.