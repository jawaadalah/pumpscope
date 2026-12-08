# PumpScope — Sales Page

**Bonding-curve maths, fee-true simulation, and data-grounded risk scoring for pump.fun — pure Python 3, zero dependencies.**

by Jawaadalah

---

## What PumpScope does

1. **Bonding-curve calculator** — the documented pump.fun curve model:
   price, tokens received after fees, price impact, graduation progress
   and remaining SOL.
2. **Fee-true buy/sell simulator** — the full fee stack (curve 1.25% +
   app fee 0.45% + optional Block0 1%) so the PnL you see is the PnL you
   would actually get. A round trip of 1 SOL with no inflow costs
   **−3.37% in fees alone** — PumpScope shows you that *before* you buy.
3. **Risk scoring from your own data** — 7 signals scored from a trade
   JSON/CSV file you supply, every score traceable to the input data.
   A signal with no data is reported as "no data", never invented.

Full selftest included (`python3 run_tests.py`). Synthetic, clearly
labelled sample data included. README in English and Indonesian.

## What PumpScope is NOT

Not a trading bot. Not a signal service. Not financial advice. It never
trades, never touches a wallet, never reads live on-chain data, and never
promises profit. Its value is honest arithmetic.

## Prices — one-time payment

| Tier | Price | Includes |
|---|---|---|
| **Basic** | **$9** | PumpScope v1 complete: calculator, simulator, risk scoring, samples, selftest. |
| **Pro** | **$19** | Basic + worked risk-score reports for up to 3 of your trade-data files + one fee-model update if pump.fun changes fees within 30 days. |
| **Builder** | **$39** | Pro + explicit commercial-use right for one of your own projects. |

Full terms: `LICENSE-COMMERCIAL.md`. In short — every tier: run it for
your own research, no redistribution. Builder adds one-project
commercial integration.

## How to buy

PumpScope v1.0.0 is packaged and ready (`pumpscope-v1.0.0.zip`).
The purchase channel will be announced by the seller on his official
page. **Do not buy PumpScope from any other source** — if it is not
announced by Jawaadalah, it is not the seller.

Requirements: Python 3.9+, any OS. Zero dependencies — nothing else to
install.

---

PumpScope by Jawaadalah · Commercial License · Prices set 8 Dec 2026.
