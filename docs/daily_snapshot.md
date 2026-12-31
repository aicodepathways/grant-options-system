# Grant Options Income System — Daily Snapshot

Generated: 2026-12-31 00:43 UTC (live data)
Generated (Pacific): Wednesday, December 30, 2026 at 04:43 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- NVDA: score 0.72, spot $136.67, near-ATM IV 51.2%, ATR $6.45
- UNH: score 0.68, spot $349.50, near-ATM IV 42.7%, ATR $8.30
- CAT: score 0.65, spot $574.12, near-ATM IV 39.6%, ATR $16.37
- TSLA: score 0.58, spot $387.54, near-ATM IV 42.0%, ATR $13.13
- AMD: score 0.55, spot $473.05, near-ATM IV 61.3%, ATR $27.73
- MSFT: score 0.52, spot $462.17, near-ATM IV 32.6%, ATR $11.16
- JPM: score 0.49, spot $308.22, near-ATM IV 30.9%, ATR $5.35

## Trade Proposals
### #1: MSFT BEAR_CALL exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 50/100 (POP Fit 53, M2M Distance 24, Credit Quality 87, Liquidity 0, Resilience 95)
  Leg: SELL Call $480.00 mid 5.10
  Leg: BUY Call $482.50 mid 4.45
  Spot $462.17  Credit $0.65  Width $2.50  POP 71%
  Early-red M2M flip: $478.82 (3.60% above spot)
  Expiration breakeven: $480.65  Resilience: 0.95
  Exits: 50% at $0.32, 25% at $0.49
  Validation: VALID

### #2: MSFT BEAR_CALL exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 50/100 (POP Fit 53, M2M Distance 24, Credit Quality 87, Liquidity 0, Resilience 95)
  Leg: SELL Call $480.00 mid 5.10
  Leg: BUY Call $482.50 mid 4.45
  Spot $462.17  Credit $0.65  Width $2.50  POP 71%
  Early-red M2M flip: $478.82 (3.60% above spot)
  Expiration breakeven: $480.65  Resilience: 0.95
  Exits: 50% at $0.32, 25% at $0.49
  Validation: VALID

### #3: NVDA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 39/100 (POP Fit 97, M2M Distance 14, Credit Quality 68, Liquidity 87, Resilience 5)
  Leg: SELL Put $126.00 mid 1.99
  Leg: BUY Put $125.00 mid 1.79
  Spot $136.67  Credit $0.20  Width $1.00  POP 79%
  Early-red M2M flip: $132.25 (3.24% below spot)
  Expiration breakeven: $125.80  Resilience: 0.05
  Exits: 50% at $0.10, 25% at $0.15
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #4: NVDA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 37/100 (POP Fit 97, M2M Distance 15, Credit Quality 55, Liquidity 83, Resilience 7)
  Leg: SELL Put $126.00 mid 1.99
  Leg: BUY Put $120.00 mid 1.01
  Spot $136.67  Credit $0.98  Width $6.00  POP 79%
  Early-red M2M flip: $131.87 (3.51% below spot)
  Expiration breakeven: $125.02  Resilience: 0.07
  Exits: 50% at $0.49, 25% at $0.74
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #5: AMD BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 97, M2M Distance 15, Credit Quality 70, Liquidity 0, Resilience 7)
  Leg: SELL Put $430.00 mid 8.20
  Leg: BUY Put $420.00 mid 6.10
  Spot $473.05  Credit $2.10  Width $10.00  POP 79%
  Early-red M2M flip: $453.79 (4.07% below spot)
  Expiration breakeven: $427.90  Resilience: 0.07
  Exits: 50% at $1.05, 25% at $1.57
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #6: AMD BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 97, M2M Distance 15, Credit Quality 70, Liquidity 0, Resilience 7)
  Leg: SELL Put $430.00 mid 8.20
  Leg: BUY Put $420.00 mid 6.10
  Spot $473.05  Credit $2.10  Width $10.00  POP 79%
  Early-red M2M flip: $453.79 (4.07% below spot)
  Expiration breakeven: $427.90  Resilience: 0.07
  Exits: 50% at $1.05, 25% at $1.57
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #7: CAT BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 72, M2M Distance 16, Credit Quality 97, Liquidity 3, Resilience 20)
  Leg: SELL Put $547.50 mid 7.88
  Leg: BUY Put $545.00 mid 7.15
  Spot $574.12  Credit $0.72  Width $2.50  POP 74%
  Early-red M2M flip: $557.05 (2.97% below spot)
  Expiration breakeven: $546.77  Resilience: 0.20
  Exits: 50% at $0.36, 25% at $0.54
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #8: CAT BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 72, M2M Distance 16, Credit Quality 97, Liquidity 3, Resilience 20)
  Leg: SELL Put $547.50 mid 7.88
  Leg: BUY Put $545.00 mid 7.15
  Spot $574.12  Credit $0.72  Width $2.50  POP 74%
  Early-red M2M flip: $557.05 (2.97% below spot)
  Expiration breakeven: $546.77  Resilience: 0.20
  Exits: 50% at $0.36, 25% at $0.54
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #9: TSLA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 25/100 (POP Fit 75, M2M Distance 12, Credit Quality 83, Liquidity 39, Resilience 2)
  Leg: SELL Put $367.50 mid 5.67
  Leg: BUY Put $365.00 mid 5.05
  Spot $387.54  Credit $0.62  Width $2.50  POP 75%
  Early-red M2M flip: $378.42 (2.35% below spot)
  Expiration breakeven: $366.88  Resilience: 0.02
  Exits: 50% at $0.31, 25% at $0.47
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #10: TSLA BULL_PUT exp 2027-01-15 (15 DTE)
  Mode: INCOME
  Overall score: 25/100 (POP Fit 75, M2M Distance 12, Credit Quality 83, Liquidity 39, Resilience 2)
  Leg: SELL Put $367.50 mid 5.67
  Leg: BUY Put $365.00 mid 5.05
  Spot $387.54  Credit $0.62  Width $2.50  POP 75%
  Early-red M2M flip: $378.42 (2.35% below spot)
  Expiration breakeven: $366.88  Resilience: 0.02
  Exits: 50% at $0.31, 25% at $0.47
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.