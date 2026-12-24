# Grant Options Income System — Daily Snapshot

Generated: 2026-12-24 19:22 UTC (live data)
Generated (Pacific): Thursday, December 24, 2026 at 11:22 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_TREND
Decision: DEPLOY
Size multiplier: 1.00
  - SPX above slow SMA — benign trend

## Candidates
- NVDA: score 0.68, spot $141.83, near-ATM IV 43.4%, ATR $7.06
- INTC: score 0.68, spot $57.07, near-ATM IV 54.0%, ATR $3.20
- GLD: score 0.43, spot $332.44, near-ATM IV 22.9%, ATR $6.15

## Trade Proposals
### #1: INTC BULL_PUT exp 2027-01-08 (15 DTE)
  Mode: INCOME
  Overall score: 27/100 (POP Fit 92, M2M Distance 16, Credit Quality 68, Liquidity 0, Resilience 7)
  Leg: SELL Put $52.00 mid 0.76
  Leg: BUY Put $51.00 mid 0.55
  Spot $57.07  Credit $0.21  Width $1.00  POP 82%
  Early-red M2M flip: $54.86 (3.87% below spot)
  Expiration breakeven: $51.80  Resilience: 0.07
  Exits: 50% at $0.10, 25% at $0.15
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2027-01-08 (15 DTE)
  Mode: INCOME
  Overall score: 25/100 (POP Fit 92, M2M Distance 16, Credit Quality 57, Liquidity 0, Resilience 7)
  Leg: SELL Put $52.00 mid 0.76
  Leg: BUY Put $50.00 mid 0.42
  Spot $57.07  Credit $0.34  Width $2.00  POP 82%
  Early-red M2M flip: $54.86 (3.86% below spot)
  Expiration breakeven: $51.66  Resilience: 0.07
  Exits: 50% at $0.17, 25% at $0.26
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #3: NVDA BEAR_CALL exp 2027-01-08 (15 DTE)
  Mode: INCOME
  Overall score: 20/100 (POP Fit 88, M2M Distance 14, Credit Quality 37, Liquidity 39, Resilience 3)
  Leg: SELL Call $155.00 mid 1.19
  Leg: BUY Call $160.00 mid 0.63
  Spot $141.83  Credit $0.56  Width $5.00  POP 82%
  Early-red M2M flip: $145.88 (2.85% above spot)
  Expiration breakeven: $155.56  Resilience: 0.03
  Exits: 50% at $0.28, 25% at $0.42
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #4: NVDA BEAR_CALL exp 2027-01-08 (15 DTE)
  Mode: INCOME
  Overall score: 20/100 (POP Fit 88, M2M Distance 14, Credit Quality 37, Liquidity 39, Resilience 3)
  Leg: SELL Call $155.00 mid 1.19
  Leg: BUY Call $160.00 mid 0.63
  Spot $141.83  Credit $0.56  Width $5.00  POP 82%
  Early-red M2M flip: $145.88 (2.85% above spot)
  Expiration breakeven: $155.56  Resilience: 0.03
  Exits: 50% at $0.28, 25% at $0.42
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #5: GLD BULL_PUT exp 2027-01-08 (15 DTE)
  Mode: INCOME
  Overall score: 15/100 (POP Fit 79, M2M Distance 11, Credit Quality 71, Liquidity 53, Resilience 2)
  Leg: SELL Put $323.00 mid 2.42
  Leg: BUY Put $320.00 mid 1.79
  Spot $332.44  Credit $0.63  Width $3.00  POP 76%
  Early-red M2M flip: $328.44 (1.20% below spot)
  Expiration breakeven: $322.37  Resilience: 0.02
  Exits: 50% at $0.32, 25% at $0.48
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10; builder flagged M2M_TOO_CLOSE at construction)
  Flags: M2M_TOO_CLOSE, EARLY_RED_VULNERABLE

### #6: GLD BULL_PUT exp 2027-01-08 (15 DTE)
  Mode: INCOME
  Overall score: 13/100 (POP Fit 79, M2M Distance 10, Credit Quality 66, Liquidity 50, Resilience 0)
  Leg: SELL Put $323.00 mid 2.42
  Leg: BUY Put $321.00 mid 2.02
  Spot $332.44  Credit $0.40  Width $2.00  POP 76%
  Early-red M2M flip: $328.98 (1.04% below spot)
  Expiration breakeven: $322.61  Resilience: 0.00
  Exits: 50% at $0.20, 25% at $0.30
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10; builder flagged M2M_TOO_CLOSE at construction)
  Flags: M2M_TOO_CLOSE, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.