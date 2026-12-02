# Grant Options Income System — Daily Snapshot

Generated: 2026-12-02 15:50 UTC (live data)
Generated (Pacific): Wednesday, December 02, 2026 at 07:50 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.54, spot $59.43, near-ATM IV 71.0%, ATR $4.45
- CVX: score 0.50, spot $217.51, near-ATM IV 26.1%, ATR $4.53
- COST: score 0.47, spot $1088.90, near-ATM IV 28.1%, ATR $16.93
- HD: score 0.47, spot $356.52, near-ATM IV 24.8%, ATR $8.86
- WMT: score 0.39, spot $128.14, near-ATM IV 23.1%, ATR $2.81
- PG: score 0.39, spot $173.25, near-ATM IV 18.9%, ATR $2.68
- KO: score 0.37, spot $95.39, near-ATM IV 21.3%, ATR $1.80

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 96, M2M Distance 14, Credit Quality 64, Liquidity 41, Resilience 5)
  Leg: SELL Put $52.50 mid 1.17
  Leg: BUY Put $51.00 mid 0.88
  Spot $59.30  Credit $0.29  Width $1.50  POP 81%
  Early-red M2M flip: $56.49 (4.74% below spot)
  Expiration breakeven: $52.21  Resilience: 0.05
  Exits: 50% at $0.15, 25% at $0.22
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 31/100 (POP Fit 96, M2M Distance 15, Credit Quality 51, Liquidity 27, Resilience 7)
  Leg: SELL Put $52.50 mid 1.17
  Leg: BUY Put $48.00 mid 0.47
  Spot $59.30  Credit $0.70  Width $4.50  POP 81%
  Early-red M2M flip: $56.28 (5.10% below spot)
  Expiration breakeven: $51.80  Resilience: 0.07
  Exits: 50% at $0.35, 25% at $0.52
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #3: HD BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 86, M2M Distance 14, Credit Quality 82, Liquidity 42, Resilience 2)
  Leg: SELL Put $342.50 mid 3.09
  Leg: BUY Put $340.00 mid 2.47
  Spot $356.39  Credit $0.62  Width $2.50  POP 77%
  Early-red M2M flip: $350.58 (1.63% below spot)
  Expiration breakeven: $341.88  Resilience: 0.02
  Exits: 50% at $0.31, 25% at $0.46
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #4: HD BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 28/100 (POP Fit 86, M2M Distance 14, Credit Quality 82, Liquidity 42, Resilience 2)
  Leg: SELL Put $342.50 mid 3.09
  Leg: BUY Put $340.00 mid 2.47
  Spot $356.39  Credit $0.62  Width $2.50  POP 77%
  Early-red M2M flip: $350.58 (1.63% below spot)
  Expiration breakeven: $341.88  Resilience: 0.02
  Exits: 50% at $0.31, 25% at $0.46
  Validation: INVALID (resilience 0.02 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #5: WMT BEAR_CALL exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 20/100 (POP Fit 83, M2M Distance 14, Credit Quality 63, Liquidity 8, Resilience 5)
  Leg: SELL Call $133.00 mid 0.79
  Leg: BUY Call $134.00 mid 0.60
  Spot $128.11  Credit $0.19  Width $1.00  POP 77%
  Early-red M2M flip: $130.07 (1.53% above spot)
  Expiration breakeven: $133.19  Resilience: 0.05
  Exits: 50% at $0.09, 25% at $0.14
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #6: CVX BEAR_CALL exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 18/100 (POP Fit 62, M2M Distance 15, Credit Quality 68, Liquidity 0, Resilience 15)
  Leg: SELL Call $225.00 mid 1.81
  Leg: BUY Call $227.50 mid 1.31
  Spot $217.39  Credit $0.51  Width $2.50  POP 72%
  Early-red M2M flip: $221.48 (1.88% above spot)
  Expiration breakeven: $225.51  Resilience: 0.15
  Exits: 50% at $0.25, 25% at $0.38
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #7: CVX BEAR_CALL exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 18/100 (POP Fit 62, M2M Distance 15, Credit Quality 68, Liquidity 0, Resilience 15)
  Leg: SELL Call $225.00 mid 1.81
  Leg: BUY Call $227.50 mid 1.31
  Spot $217.39  Credit $0.51  Width $2.50  POP 72%
  Early-red M2M flip: $221.48 (1.88% above spot)
  Expiration breakeven: $225.51  Resilience: 0.15
  Exits: 50% at $0.25, 25% at $0.38
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #8: WMT BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 16/100 (POP Fit 95, M2M Distance 15, Credit Quality 38, Liquidity 0, Resilience 5)
  Leg: SELL Put $123.00 mid 0.74
  Leg: BUY Put $119.00 mid 0.29
  Spot $128.11  Credit $0.45  Width $4.00  POP 81%
  Early-red M2M flip: $126.09 (1.58% below spot)
  Expiration breakeven: $122.55  Resilience: 0.05
  Exits: 50% at $0.23, 25% at $0.34
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #9: KO BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 9/100 (POP Fit 92, M2M Distance 15, Credit Quality 53, Liquidity 0, Resilience 8)
  Leg: SELL Put $92.50 mid 0.58
  Leg: BUY Put $91.00 mid 0.34
  Spot $95.42  Credit $0.24  Width $1.50  POP 78%
  Early-red M2M flip: $94.01 (1.48% below spot)
  Expiration breakeven: $92.26  Resilience: 0.08
  Exits: 50% at $0.12, 25% at $0.18
  Validation: not run
  Flags: M2M_TOO_CLOSE, EARLY_RED_VULNERABLE

### #10: PG BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 8/100 (POP Fit 93, M2M Distance 15, Credit Quality 49, Liquidity 0, Resilience 8)
  Leg: SELL Put $167.50 mid 0.82
  Leg: BUY Put $165.00 mid 0.46
  Spot $173.30  Credit $0.36  Width $2.50  POP 81%
  Early-red M2M flip: $171.04 (1.30% below spot)
  Expiration breakeven: $167.13  Resilience: 0.08
  Exits: 50% at $0.18, 25% at $0.27
  Validation: not run
  Flags: M2M_TOO_CLOSE, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.