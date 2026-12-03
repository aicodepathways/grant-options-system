# Grant Options Income System — Daily Snapshot

Generated: 2026-12-03 20:20 UTC (live data)
Generated (Pacific): Thursday, December 03, 2026 at 12:20 PM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- LLY: score 0.56, spot $1390.14, near-ATM IV 36.3%, ATR $38.99
- INTC: score 0.53, spot $62.58, near-ATM IV 71.3%, ATR $4.46
- CVX: score 0.45, spot $212.80, near-ATM IV 26.5%, ATR $4.49
- XLP: score 0.36, spot $91.54, near-ATM IV 17.9%, ATR $1.38

## Trade Proposals
### #1: XLP BULL_PUT exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 51/100 (POP Fit 71, M2M Distance 31, Credit Quality 55, Liquidity 0, Resilience 100)
  Leg: SELL Put $89.00 mid 0.76
  Leg: BUY Put $86.50 mid 0.34
  Spot $91.54  Credit $0.41  Width $2.50  POP 74%
  Early-red M2M flip: $88.80 (3.00% below spot)
  Expiration breakeven: $88.58  Resilience: 1.00
  Exits: 50% at $0.21, 25% at $0.31
  Validation: VALID

### #2: LLY BULL_PUT exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 50/100 (POP Fit 54, M2M Distance 23, Credit Quality 85, Liquidity 0, Resilience 98)
  Leg: SELL Put $1330.00 mid 23.77
  Leg: BUY Put $1325.00 mid 22.50
  Spot $1390.30  Credit $1.27  Width $5.00  POP 71%
  Early-red M2M flip: $1326.70 (4.57% below spot)
  Expiration breakeven: $1328.72  Resilience: 0.98
  Exits: 50% at $0.64, 25% at $0.96
  Validation: VALID

### #3: LLY BULL_PUT exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 50/100 (POP Fit 54, M2M Distance 23, Credit Quality 85, Liquidity 0, Resilience 98)
  Leg: SELL Put $1330.00 mid 23.77
  Leg: BUY Put $1325.00 mid 22.50
  Spot $1390.30  Credit $1.27  Width $5.00  POP 71%
  Early-red M2M flip: $1326.70 (4.57% below spot)
  Expiration breakeven: $1328.72  Resilience: 0.98
  Exits: 50% at $0.64, 25% at $0.96
  Validation: VALID

### #4: XLP BULL_PUT exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 38/100 (POP Fit 71, M2M Distance 27, Credit Quality 31, Liquidity 0, Resilience 90)
  Leg: SELL Put $89.00 mid 0.76
  Leg: BUY Put $85.00 mid 0.38
  Spot $91.54  Credit $0.38  Width $4.00  POP 74%
  Early-red M2M flip: $89.15 (2.62% below spot)
  Expiration breakeven: $88.62  Resilience: 0.90
  Exits: 50% at $0.19, 25% at $0.28
  Validation: VALID
  Flags: M2M_WARN

### #5: INTC BULL_PUT exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 35/100 (POP Fit 98, M2M Distance 15, Credit Quality 95, Liquidity 0, Resilience 7)
  Leg: SELL Put $55.00 mid 1.52
  Leg: BUY Put $54.00 mid 1.20
  Spot $62.60  Credit $0.31  Width $1.00  POP 80%
  Early-red M2M flip: $58.90 (5.91% below spot)
  Expiration breakeven: $54.69  Resilience: 0.07
  Exits: 50% at $0.16, 25% at $0.24
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #6: INTC BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 34/100 (POP Fit 90, M2M Distance 17, Credit Quality 47, Liquidity 50, Resilience 13)
  Leg: SELL Put $55.00 mid 1.13
  Leg: BUY Put $50.00 mid 0.42
  Spot $62.60  Credit $0.71  Width $5.00  POP 82%
  Early-red M2M flip: $59.20 (5.43% below spot)
  Expiration breakeven: $54.29  Resilience: 0.13
  Exits: 50% at $0.35, 25% at $0.53
  Validation: not run
  Flags: EARLY_RED_VULNERABLE

### #7: CVX BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 87, M2M Distance 14, Credit Quality 67, Liquidity 72, Resilience 7)
  Leg: SELL Put $205.00 mid 1.75
  Leg: BUY Put $202.50 mid 1.25
  Spot $212.79  Credit $0.50  Width $2.50  POP 77%
  Early-red M2M flip: $209.08 (1.74% below spot)
  Expiration breakeven: $204.50  Resilience: 0.07
  Exits: 50% at $0.25, 25% at $0.38
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #8: CVX BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 87, M2M Distance 14, Credit Quality 67, Liquidity 72, Resilience 7)
  Leg: SELL Put $205.00 mid 1.75
  Leg: BUY Put $202.50 mid 1.25
  Spot $212.79  Credit $0.50  Width $2.50  POP 77%
  Early-red M2M flip: $209.08 (1.74% below spot)
  Expiration breakeven: $204.50  Resilience: 0.07
  Exits: 50% at $0.25, 25% at $0.38
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.