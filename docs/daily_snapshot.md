# Grant Options Income System — Daily Snapshot

Generated: 2026-12-31 20:24 UTC (live data)
Generated (Pacific): Thursday, December 31, 2026 at 12:24 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- NVDA: score 0.73, spot $135.10, near-ATM IV 51.3%, ATR $6.09
- SMH: score 0.70, spot $431.38, near-ATM IV 44.4%, ATR $17.45
- UNH: score 0.68, spot $348.96, near-ATM IV 42.6%, ATR $7.50
- QCOM: score 0.68, spot $157.61, near-ATM IV 48.2%, ATR $6.18
- CAT: score 0.65, spot $567.98, near-ATM IV 38.8%, ATR $13.85
- TSLA: score 0.62, spot $391.05, near-ATM IV 44.1%, ATR $12.51
- MS: score 0.60, spot $163.34, near-ATM IV 37.1%, ATR $3.00
- NKE: score 0.59, spot $32.33, near-ATM IV 34.5%, ATR $0.92
- ORCL: score 0.57, spot $110.88, near-ATM IV 53.2%, ATR $5.49
- BAC: score 0.56, spot $46.47, near-ATM IV 36.5%, ATR $0.80
- AMD: score 0.55, spot $466.17, near-ATM IV 61.7%, ATR $25.75
- GOOGL: score 0.55, spot $280.79, near-ATM IV 33.4%, ATR $7.37
- MSFT: score 0.54, spot $457.04, near-ATM IV 32.1%, ATR $10.23
- WFC: score 0.53, spot $77.92, near-ATM IV 36.2%, ATR $1.36
- JPM: score 0.52, spot $305.41, near-ATM IV 30.6%, ATR $4.80
- EEM: score 0.47, spot $56.42, near-ATM IV 25.4%, ATR $0.97
- GLD: score 0.47, spot $327.54, near-ATM IV 27.2%, ATR $5.13
- SCHW: score 0.42, spot $92.40, near-ATM IV 25.2%, ATR $1.56
- XLF: score 0.38, spot $54.93, near-ATM IV 17.5%, ATR $0.63
- AAPL: score 0.35, spot $337.31, near-ATM IV 23.1%, ATR $5.62

## Trade Proposals
### #1: SMH BEAR_CALL exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 46/100 (POP Fit 86, M2M Distance 22, Credit Quality 97, Liquidity 0, Resilience 45)
  Leg: SELL Call $460.00 mid 4.40
  Leg: BUY Call $462.50 mid 3.67
  Spot $431.41  Credit $0.73  Width $2.50  POP 77%
  Early-red M2M flip: $450.88 (4.51% above spot)
  Expiration breakeven: $460.73  Resilience: 0.45
  Exits: 50% at $0.36, 25% at $0.54
  Validation: VALID

### #2: SMH BEAR_CALL exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 46/100 (POP Fit 86, M2M Distance 22, Credit Quality 97, Liquidity 0, Resilience 45)
  Leg: SELL Call $460.00 mid 4.40
  Leg: BUY Call $462.50 mid 3.67
  Spot $431.41  Credit $0.73  Width $2.50  POP 77%
  Early-red M2M flip: $450.88 (4.51% above spot)
  Expiration breakeven: $460.73  Resilience: 0.45
  Exits: 50% at $0.36, 25% at $0.54
  Validation: VALID

### #3: NVDA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 38/100 (POP Fit 91, M2M Distance 15, Credit Quality 62, Liquidity 91, Resilience 7)
  Leg: SELL Put $125.00 mid 2.15
  Leg: BUY Put $120.00 mid 1.23
  Spot $135.10  Credit $0.93  Width $5.00  POP 78%
  Early-red M2M flip: $130.42 (3.46% below spot)
  Expiration breakeven: $124.08  Resilience: 0.07
  Exits: 50% at $0.46, 25% at $0.69
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #4: NVDA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 38/100 (POP Fit 91, M2M Distance 15, Credit Quality 62, Liquidity 91, Resilience 7)
  Leg: SELL Put $125.00 mid 2.15
  Leg: BUY Put $120.00 mid 1.23
  Spot $135.10  Credit $0.93  Width $5.00  POP 78%
  Early-red M2M flip: $130.42 (3.46% below spot)
  Expiration breakeven: $124.08  Resilience: 0.07
  Exits: 50% at $0.46, 25% at $0.69
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #5: AMD BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 36/100 (POP Fit 98, M2M Distance 16, Credit Quality 71, Liquidity 48, Resilience 8)
  Leg: SELL Put $420.00 mid 8.05
  Leg: BUY Put $410.00 mid 5.92
  Spot $466.01  Credit $2.13  Width $10.00  POP 80%
  Early-red M2M flip: $445.44 (4.41% below spot)
  Expiration breakeven: $417.88  Resilience: 0.08
  Exits: 50% at $1.06, 25% at $1.59
  Validation: INVALID (resilience 0.08 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #6: AMD BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 36/100 (POP Fit 98, M2M Distance 16, Credit Quality 71, Liquidity 48, Resilience 8)
  Leg: SELL Put $420.00 mid 8.05
  Leg: BUY Put $410.00 mid 5.92
  Spot $466.01  Credit $2.13  Width $10.00  POP 80%
  Early-red M2M flip: $445.44 (4.41% below spot)
  Expiration breakeven: $417.88  Resilience: 0.08
  Exits: 50% at $1.06, 25% at $1.59
  Validation: INVALID (resilience 0.08 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #7: ORCL BEAR_CALL exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 85, M2M Distance 15, Credit Quality 67, Liquidity 38, Resilience 12)
  Leg: SELL Call $120.00 mid 1.44
  Leg: BUY Call $121.00 mid 1.23
  Spot $110.88  Credit $0.20  Width $1.00  POP 77%
  Early-red M2M flip: $114.96 (3.68% above spot)
  Expiration breakeven: $120.20  Resilience: 0.12
  Exits: 50% at $0.10, 25% at $0.15
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #8: ORCL BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 86, M2M Distance 16, Credit Quality 58, Liquidity 40, Resilience 12)
  Leg: SELL Put $100.00 mid 1.44
  Leg: BUY Put $97.50 mid 1.00
  Spot $110.88  Credit $0.44  Width $2.50  POP 83%
  Early-red M2M flip: $106.45 (4.00% below spot)
  Expiration breakeven: $99.56  Resilience: 0.12
  Exits: 50% at $0.22, 25% at $0.33
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #9: TSLA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 71, M2M Distance 14, Credit Quality 83, Liquidity 63, Resilience 8)
  Leg: SELL Put $370.00 mid 6.50
  Leg: BUY Put $367.50 mid 5.88
  Spot $391.01  Credit $0.62  Width $2.50  POP 74%
  Early-red M2M flip: $380.02 (2.81% below spot)
  Expiration breakeven: $369.38  Resilience: 0.08
  Exits: 50% at $0.31, 25% at $0.47
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #10: TSLA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 71, M2M Distance 14, Credit Quality 83, Liquidity 63, Resilience 8)
  Leg: SELL Put $370.00 mid 6.50
  Leg: BUY Put $367.50 mid 5.88
  Spot $391.01  Credit $0.62  Width $2.50  POP 74%
  Early-red M2M flip: $380.02 (2.81% below spot)
  Expiration breakeven: $369.38  Resilience: 0.08
  Exits: 50% at $0.31, 25% at $0.47
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.