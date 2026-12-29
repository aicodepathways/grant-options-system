# Grant Options Income System — Daily Snapshot

Generated: 2026-12-29 23:08 UTC (live data)
Generated (Pacific): Tuesday, December 29, 2026 at 03:08 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- NVDA: score 0.74, spot $140.11, near-ATM IV 48.4%, ATR $6.48
- UNH: score 0.64, spot $353.85, near-ATM IV 39.5%, ATR $8.43
- AMD: score 0.61, spot $476.95, near-ATM IV 56.9%, ATR $28.06
- INTC: score 0.60, spot $57.50, near-ATM IV 60.4%, ATR $3.02
- MS: score 0.55, spot $166.79, near-ATM IV 35.0%, ATR $3.50
- EEM: score 0.43, spot $56.73, near-ATM IV 24.0%, ATR $1.07

## Trade Proposals
### #1: NVDA BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 41/100 (POP Fit 91, M2M Distance 18, Credit Quality 73, Liquidity 49, Resilience 32)
  Leg: SELL Put $130.00 mid 2.12
  Leg: BUY Put $129.00 mid 1.91
  Spot $140.11  Credit $0.22  Width $1.00  POP 78%
  Early-red M2M flip: $134.20 (4.22% below spot)
  Expiration breakeven: $129.78  Resilience: 0.32
  Exits: 50% at $0.11, 25% at $0.16
  Validation: VALID
  Flags: EARLY_RED_VULNERABLE

### #2: NVDA BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 35/100 (POP Fit 91, M2M Distance 18, Credit Quality 73, Liquidity 23, Resilience 25)
  Leg: SELL Put $130.00 mid 2.12
  Leg: BUY Put $128.00 mid 1.69
  Spot $140.11  Credit $0.44  Width $2.00  POP 78%
  Early-red M2M flip: $134.29 (4.15% below spot)
  Expiration breakeven: $129.56  Resilience: 0.25
  Exits: 50% at $0.22, 25% at $0.33
  Validation: VALID
  Flags: EARLY_RED_VULNERABLE

### #3: INTC BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 90, M2M Distance 14, Credit Quality 69, Liquidity 39, Resilience 7)
  Leg: SELL Put $52.50 mid 1.12
  Leg: BUY Put $50.00 mid 0.60
  Spot $57.50  Credit $0.52  Width $2.50  POP 78%
  Early-red M2M flip: $55.13 (4.11% below spot)
  Expiration breakeven: $51.98  Resilience: 0.07
  Exits: 50% at $0.26, 25% at $0.39
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #4: INTC BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 90, M2M Distance 14, Credit Quality 69, Liquidity 39, Resilience 7)
  Leg: SELL Put $52.50 mid 1.12
  Leg: BUY Put $50.00 mid 0.60
  Spot $57.50  Credit $0.52  Width $2.50  POP 78%
  Early-red M2M flip: $55.13 (4.11% below spot)
  Expiration breakeven: $51.98  Resilience: 0.07
  Exits: 50% at $0.26, 25% at $0.39
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #5: UNH BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 53, M2M Distance 13, Credit Quality 97, Liquidity 70, Resilience 10)
  Leg: SELL Put $340.00 mid 6.28
  Leg: BUY Put $337.50 mid 5.50
  Spot $353.85  Credit $0.78  Width $2.50  POP 71%
  Early-red M2M flip: $344.71 (2.58% below spot)
  Expiration breakeven: $339.23  Resilience: 0.10
  Exits: 50% at $0.39, 25% at $0.58
  Validation: INVALID (resilience 0.10 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #6: UNH BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 53, M2M Distance 13, Credit Quality 97, Liquidity 70, Resilience 10)
  Leg: SELL Put $340.00 mid 6.28
  Leg: BUY Put $337.50 mid 5.50
  Spot $353.85  Credit $0.78  Width $2.50  POP 71%
  Early-red M2M flip: $344.71 (2.58% below spot)
  Expiration breakeven: $339.23  Resilience: 0.10
  Exits: 50% at $0.39, 25% at $0.58
  Validation: INVALID (resilience 0.10 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #7: AMD BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 26/100 (POP Fit 94, M2M Distance 14, Credit Quality 64, Liquidity 0, Resilience 5)
  Leg: SELL Put $430.00 mid 7.38
  Leg: BUY Put $420.00 mid 5.45
  Spot $476.95  Credit $1.92  Width $10.00  POP 81%
  Early-red M2M flip: $458.02 (3.97% below spot)
  Expiration breakeven: $428.07  Resilience: 0.05
  Exits: 50% at $0.96, 25% at $1.44
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #8: AMD BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 26/100 (POP Fit 94, M2M Distance 14, Credit Quality 64, Liquidity 0, Resilience 5)
  Leg: SELL Put $430.00 mid 7.38
  Leg: BUY Put $420.00 mid 5.45
  Spot $476.95  Credit $1.92  Width $10.00  POP 81%
  Early-red M2M flip: $458.02 (3.97% below spot)
  Expiration breakeven: $428.07  Resilience: 0.05
  Exits: 50% at $0.96, 25% at $1.44
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #9: MS BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 18/100 (POP Fit 65, M2M Distance 11, Credit Quality 81, Liquidity 0, Resilience 3)
  Leg: SELL Put $160.00 mid 2.23
  Leg: BUY Put $157.50 mid 1.62
  Spot $166.79  Credit $0.61  Width $2.50  POP 73%
  Early-red M2M flip: $163.55 (1.94% below spot)
  Expiration breakeven: $159.39  Resilience: 0.03
  Exits: 50% at $0.30, 25% at $0.46
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #10: MS BULL_PUT exp 2027-01-15 (17 DTE)
  Mode: INCOME
  Overall score: 18/100 (POP Fit 65, M2M Distance 11, Credit Quality 81, Liquidity 0, Resilience 3)
  Leg: SELL Put $160.00 mid 2.23
  Leg: BUY Put $157.50 mid 1.62
  Spot $166.79  Credit $0.61  Width $2.50  POP 73%
  Early-red M2M flip: $163.55 (1.94% below spot)
  Expiration breakeven: $159.39  Resilience: 0.03
  Exits: 50% at $0.30, 25% at $0.46
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.