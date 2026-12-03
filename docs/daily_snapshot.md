# Grant Options Income System — Daily Snapshot

Generated: 2026-12-03 19:21 UTC (live data)
Generated (Pacific): Thursday, December 03, 2026 at 11:21 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- LLY: score 0.56, spot $1387.07, near-ATM IV 36.4%, ATR $38.99
- INTC: score 0.54, spot $62.09, near-ATM IV 70.6%, ATR $4.46
- XLE: score 0.46, spot $63.18, near-ATM IV 24.5%, ATR $1.30
- CVX: score 0.45, spot $213.63, near-ATM IV 26.2%, ATR $4.49
- MCD: score 0.40, spot $280.16, near-ATM IV 21.4%, ATR $5.75
- XLP: score 0.36, spot $91.60, near-ATM IV 17.7%, ATR $1.38

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 38/100 (POP Fit 94, M2M Distance 16, Credit Quality 73, Liquidity 50, Resilience 7)
  Leg: SELL Put $55.00 mid 1.14
  Leg: BUY Put $54.00 mid 0.92
  Spot $62.07  Credit $0.22  Width $1.00  POP 81%
  Early-red M2M flip: $58.95 (5.03% below spot)
  Expiration breakeven: $54.78  Resilience: 0.07
  Exits: 50% at $0.11, 25% at $0.17
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 34/100 (POP Fit 94, M2M Distance 16, Credit Quality 61, Liquidity 38, Resilience 7)
  Leg: SELL Put $55.00 mid 1.14
  Leg: BUY Put $52.50 mid 0.68
  Spot $62.07  Credit $0.46  Width $2.50  POP 81%
  Early-red M2M flip: $58.95 (5.02% below spot)
  Expiration breakeven: $54.54  Resilience: 0.07
  Exits: 50% at $0.23, 25% at $0.35
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #3: CVX BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 97, M2M Distance 14, Credit Quality 57, Liquidity 66, Resilience 7)
  Leg: SELL Put $205.00 mid 1.56
  Leg: BUY Put $202.50 mid 1.13
  Spot $213.67  Credit $0.43  Width $2.50  POP 79%
  Early-red M2M flip: $210.13 (1.66% below spot)
  Expiration breakeven: $204.57  Resilience: 0.07
  Exits: 50% at $0.21, 25% at $0.32
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #4: CVX BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 30/100 (POP Fit 97, M2M Distance 14, Credit Quality 57, Liquidity 66, Resilience 7)
  Leg: SELL Put $205.00 mid 1.56
  Leg: BUY Put $202.50 mid 1.13
  Spot $213.67  Credit $0.43  Width $2.50  POP 79%
  Early-red M2M flip: $210.13 (1.66% below spot)
  Expiration breakeven: $204.57  Resilience: 0.07
  Exits: 50% at $0.21, 25% at $0.32
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #5: LLY BEAR_CALL exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 23/100 (POP Fit 70, M2M Distance 12, Credit Quality 74, Liquidity 40, Resilience 3)
  Leg: SELL Call $1460.00 mid 15.10
  Leg: BUY Call $1480.00 mid 10.68
  Spot $1387.31  Credit $4.43  Width $20.00  POP 74%
  Early-red M2M flip: $1415.82 (2.05% above spot)
  Expiration breakeven: $1464.42  Resilience: 0.03
  Exits: 50% at $2.21, 25% at $3.32
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #6: LLY BEAR_CALL exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 23/100 (POP Fit 70, M2M Distance 12, Credit Quality 74, Liquidity 40, Resilience 3)
  Leg: SELL Call $1460.00 mid 15.10
  Leg: BUY Call $1480.00 mid 10.68
  Spot $1387.31  Credit $4.43  Width $20.00  POP 74%
  Early-red M2M flip: $1415.82 (2.05% above spot)
  Expiration breakeven: $1464.42  Resilience: 0.03
  Exits: 50% at $2.21, 25% at $3.32
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #7: XLE BEAR_CALL exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 22/100 (POP Fit 58, M2M Distance 18, Credit Quality 73, Liquidity 0, Resilience 25)
  Leg: SELL Call $65.50 mid 0.50
  Leg: BUY Call $66.50 mid 0.28
  Spot $63.17  Credit $0.22  Width $1.00  POP 72%
  Early-red M2M flip: $64.69 (2.40% above spot)
  Expiration breakeven: $65.72  Resilience: 0.25
  Exits: 50% at $0.11, 25% at $0.16
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #8: MCD BULL_PUT exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 21/100 (POP Fit 96, M2M Distance 16, Credit Quality 56, Liquidity 0, Resilience 10)
  Leg: SELL Put $270.00 mid 1.86
  Leg: BUY Put $265.00 mid 1.02
  Spot $280.18  Credit $0.84  Width $5.00  POP 79%
  Early-red M2M flip: $275.16 (1.79% below spot)
  Expiration breakeven: $269.15  Resilience: 0.10
  Exits: 50% at $0.42, 25% at $0.63
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #9: MCD BULL_PUT exp 2026-12-24 (21 DTE)
  Mode: INCOME
  Overall score: 21/100 (POP Fit 96, M2M Distance 16, Credit Quality 56, Liquidity 0, Resilience 10)
  Leg: SELL Put $270.00 mid 1.86
  Leg: BUY Put $265.00 mid 1.02
  Spot $280.18  Credit $0.84  Width $5.00  POP 79%
  Early-red M2M flip: $275.16 (1.79% below spot)
  Expiration breakeven: $269.15  Resilience: 0.10
  Exits: 50% at $0.42, 25% at $0.63
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #10: XLE BULL_PUT exp 2026-12-18 (15 DTE)
  Mode: INCOME
  Overall score: 17/100 (POP Fit 89, M2M Distance 14, Credit Quality 46, Liquidity 0, Resilience 5)
  Leg: SELL Put $61.00 mid 0.44
  Leg: BUY Put $59.00 mid 0.16
  Spot $63.17  Credit $0.27  Width $2.00  POP 78%
  Early-red M2M flip: $62.22 (1.52% below spot)
  Expiration breakeven: $60.73  Resilience: 0.05
  Exits: 50% at $0.14, 25% at $0.21
  Validation: not run
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.