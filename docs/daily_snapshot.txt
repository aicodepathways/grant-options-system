# Grant Options Income System — Daily Snapshot

Generated: 2026-12-02 14:55 UTC (live data)
Generated (Pacific): Wednesday, December 02, 2026 at 06:55 AM Pacific

Freshness note for the reader: this page refreshes several times each weekday morning, roughly 6:45 AM to noon Pacific. Exact times drift because the free scheduler queues jobs. If the date above is not today, today's first run has not completed yet; advise re-checking after 7:30 AM Pacific rather than treating it as a failure.

## Regime
Label: BENIGN_CHOP
Decision: DEPLOY
Size multiplier: 1.00
  - SPX below slow SMA, no compression — benign chop

## Candidates
- INTC: score 0.58, spot $60.74, near-ATM IV 67.8%, ATR $4.41
- HD: score 0.47, spot $357.26, near-ATM IV 25.6%, ATR $8.86
- COST: score 0.47, spot $1081.03, near-ATM IV 28.0%, ATR $16.50
- WMT: score 0.42, spot $127.95, near-ATM IV 26.1%, ATR $2.81
- PG: score 0.39, spot $172.08, near-ATM IV 18.8%, ATR $2.62

## Trade Proposals
### #1: INTC BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 38/100 (POP Fit 98, M2M Distance 16, Credit Quality 83, Liquidity 34, Resilience 7)
  Leg: SELL Put $54.00 mid 1.19
  Leg: BUY Put $53.00 mid 0.94
  Spot $60.69  Credit $0.25  Width $1.00  POP 80%
  Early-red M2M flip: $57.56 (5.16% below spot)
  Expiration breakeven: $53.75  Resilience: 0.07
  Exits: 50% at $0.12, 25% at $0.19
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #2: INTC BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 32/100 (POP Fit 98, M2M Distance 16, Credit Quality 57, Liquidity 27, Resilience 7)
  Leg: SELL Put $54.00 mid 1.19
  Leg: BUY Put $50.00 mid 0.51
  Spot $60.69  Credit $0.68  Width $4.00  POP 80%
  Early-red M2M flip: $57.64 (5.02% below spot)
  Expiration breakeven: $53.32  Resilience: 0.07
  Exits: 50% at $0.34, 25% at $0.51
  Validation: INVALID (resilience 0.07 at or below hard-reject floor 0.10)
  Flags: EARLY_RED_VULNERABLE

### #3: HD BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 24/100 (POP Fit 83, M2M Distance 16, Credit Quality 92, Liquidity 0, Resilience 3)
  Leg: SELL Put $342.50 mid 3.42
  Leg: BUY Put $340.00 mid 2.74
  Spot $357.21  Credit $0.69  Width $2.50  POP 77%
  Early-red M2M flip: $350.26 (1.95% below spot)
  Expiration breakeven: $341.81  Resilience: 0.03
  Exits: 50% at $0.34, 25% at $0.52
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #4: HD BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 24/100 (POP Fit 83, M2M Distance 16, Credit Quality 92, Liquidity 0, Resilience 3)
  Leg: SELL Put $342.50 mid 3.42
  Leg: BUY Put $340.00 mid 2.74
  Spot $357.21  Credit $0.69  Width $2.50  POP 77%
  Early-red M2M flip: $350.26 (1.95% below spot)
  Expiration breakeven: $341.81  Resilience: 0.03
  Exits: 50% at $0.34, 25% at $0.52
  Validation: INVALID (resilience 0.03 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #5: WMT BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 22/100 (POP Fit 88, M2M Distance 14, Credit Quality 77, Liquidity 0, Resilience 5)
  Leg: SELL Put $123.00 mid 1.04
  Leg: BUY Put $122.00 mid 0.80
  Spot $127.93  Credit $0.23  Width $1.00  POP 78%
  Early-red M2M flip: $125.77 (1.69% below spot)
  Expiration breakeven: $122.77  Resilience: 0.05
  Exits: 50% at $0.12, 25% at $0.17
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #6: WMT BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 21/100 (POP Fit 88, M2M Distance 18, Credit Quality 32, Liquidity 0, Resilience 35)
  Leg: SELL Put $123.00 mid 1.04
  Leg: BUY Put $119.00 mid 0.66
  Spot $127.93  Credit $0.38  Width $4.00  POP 78%
  Early-red M2M flip: $125.11 (2.21% below spot)
  Expiration breakeven: $122.62  Resilience: 0.35
  Exits: 50% at $0.19, 25% at $0.29
  Validation: INVALID (resilience 0.05 at or below hard-reject floor 0.10)
  Flags: M2M_WARN, EARLY_RED_VULNERABLE

### #7: PG BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 12/100 (POP Fit 87, M2M Distance 13, Credit Quality 53, Liquidity 36, Resilience 7)
  Leg: SELL Put $167.50 mid 1.04
  Leg: BUY Put $165.00 mid 0.64
  Spot $172.14  Credit $0.40  Width $2.50  POP 77%
  Early-red M2M flip: $170.09 (1.19% below spot)
  Expiration breakeven: $167.10  Resilience: 0.07
  Exits: 50% at $0.20, 25% at $0.30
  Validation: not run
  Flags: M2M_TOO_CLOSE, EARLY_RED_VULNERABLE

### #8: PG BULL_PUT exp 2026-12-18 (16 DTE)
  Mode: INCOME
  Overall score: 12/100 (POP Fit 87, M2M Distance 13, Credit Quality 53, Liquidity 36, Resilience 7)
  Leg: SELL Put $167.50 mid 1.04
  Leg: BUY Put $165.00 mid 0.64
  Spot $172.14  Credit $0.40  Width $2.50  POP 77%
  Early-red M2M flip: $170.09 (1.19% below spot)
  Expiration breakeven: $167.10  Resilience: 0.07
  Exits: 50% at $0.20, 25% at $0.30
  Validation: not run
  Flags: M2M_TOO_CLOSE, EARLY_RED_VULNERABLE

## Notes for the AI advisor
- INCOME mode = conservative spec (wide strikes, 70-90% POP).
- OPPORTUNITY mode = the client's low-vol SPX style (strikes near half the expected move, credit 30-50% of width, POP floor ~55%). Index products only, VIX under 18.
- Early-red M2M flip = price where the trade is down 25% of credit 5 days after entry. The primary risk number.
- Full system documentation: README.md at the repo root.