# Grant Options Income System — Daily Snapshot

Generated: 2026-12-03 15:35 UTC (live data)
Generated (Pacific): Thursday, December 03, 2026 at 07:35 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- LLY: score 0.56, spot $1392.90, near-ATM IV 36.0%, ATR $37.92
- INTC: score 0.55, spot $62.52, near-ATM IV 69.9%, ATR $4.39
- CVX: score 0.46, spot $213.79, near-ATM IV 27.1%, ATR $4.49

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 86, M2M Distance 15, Credit Quality 63, Liquidity 44, Resilience 7)
  Leg: SELL Put $55.00 mid 1.02
  Leg: BUY Put $54.00 mid 0.83
  Spot $62.53  Credit $0.19  Width $1.00  POP 83%
  Early-red M2M flip: $59.48 (4.88% below spot)
  Expiration breakeven: $54.81  Resilience: 0.07
  Exits: 50% at $0.09, 25% at $0.14
  Validation: INVALID (resilience 0.10 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: CVX BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 91, M2M Distance 15, Credit Quality 69, Liquidity 60, Resilience 7)
  Leg: SELL Put $205.00 mid 1.77
  Leg: BUY Put $202.50 mid 1.25
  Spot $213.69  Credit $0.52  Width $2.50  POP 78%
  Early-red M2M flip: $209.76 (1.84% below spot)
  Expiration breakeven: $204.48  Resilience: 0.07
  Exits: 50% at $0.26, 25% at $0.39
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #3: CVX BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 91, M2M Distance 15, Credit Quality 69, Liquidity 60, Resilience 7)
  Leg: SELL Put $205.00 mid 1.77
  Leg: BUY Put $202.50 mid 1.25
  Spot $213.69  Credit $0.52  Width $2.50  POP 78%
  Early-red M2M flip: $209.76 (1.84% below spot)
  Expiration breakeven: $204.48  Resilience: 0.07
  Exits: 50% at $0.26, 25% at $0.39
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #4: INTC BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 86, M2M Distance 16, Credit Quality 44, Liquidity 39, Resilience 10)
  Leg: SELL Put $55.00 mid 1.02
  Leg: BUY Put $50.00 mid 0.36
  Spot $62.53  Credit $0.66  Width $5.00  POP 83%
  Early-red M2M flip: $59.25 (5.24% below spot)
  Expiration breakeven: $54.34  Resilience: 0.10
  Exits: 50% at $0.33, 25% at $0.49
  Validation: INVALID (resilience 0.10 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #5: LLY BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 71, M2M Distance 12, Credit Quality 77, Liquidity 53, Resilience 7)
  Leg: SELL Put $1335.00 mid 17.73
  Leg: BUY Put $1330.00 mid 16.57
  Spot $1393.12  Credit $1.15  Width $5.00  POP 74%
  Early-red M2M flip: $1364.69 (2.04% below spot)
  Expiration breakeven: $1333.85  Resilience: 0.07
  Exits: 50% at $0.58, 25% at $0.86
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #6: LLY BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 71, M2M Distance 12, Credit Quality 77, Liquidity 53, Resilience 7)
  Leg: SELL Put $1335.00 mid 17.73
  Leg: BUY Put $1330.00 mid 16.57
  Spot $1393.12  Credit $1.15  Width $5.00  POP 74%
  Early-red M2M flip: $1364.69 (2.04% below spot)
  Expiration breakeven: $1333.85  Resilience: 0.07
  Exits: 50% at $0.58, 25% at $0.86
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.