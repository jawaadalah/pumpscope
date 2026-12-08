# PumpScope

**Bonding-curve maths, fee-true simulation, and data-grounded risk scoring for pump.fun — in pure Python 3, zero dependencies.**

by Jawaadalah · Commercial License · Brand accent: blue `#2563EB`

PumpScope is a *research* tool. It never trades, never connects to a wallet,
never sends a transaction, and never reads live on-chain data. You bring the
numbers; PumpScope does the maths and shows its working.

> **This repository is the storefront.** The PumpScope source code is a paid
> product and is not in this repo — see [How to buy](#how-to-buy). What is
> here: the full sales page, the license terms, sample data, and real,
> unedited example output so you can judge the tool before paying.

## What it does

1. **Bonding-curve calculator** — the documented pump.fun curve model:
   spot price, tokens received after fees, price impact, graduation
   progress and remaining SOL.
2. **Fee-true buy/sell simulator** — the full fee stack (curve 1.25% +
   app fee 0.45% + optional Block0 1%). A 1 SOL round trip with no other
   inflow costs **−3.37% in fees alone**; PumpScope shows that *before*
   you buy, not after.
3. **Risk scoring from your own data** — 7 signals scored from a trade
   JSON/CSV file you supply. Every score is traceable to the input data;
   a signal with no data is reported as "no data", never invented.

Full selftest ships with the product (`python3 run_tests.py`, 20 tests).
Requirements: Python 3.9+, any OS, zero dependencies.

## See it run

Real output from v1.0.0, captured 8 Dec 2026 — [EXAMPLES.md](EXAMPLES.md).
The sample data in `samples/` is synthetic and labelled as such.

## Prices — one-time payment

| Tier | Price | Includes |
|---|---|---|
| **Basic** | **$9** | PumpScope v1 complete: calculator, simulator, risk scoring, samples, selftest. |
| **Pro** | **$19** | Basic + worked risk-score reports for up to 3 of your trade-data files + one fee-model update if pump.fun changes fees within 30 days. |
| **Builder** | **$39** | Pro + explicit commercial-use right for one of your own projects. |

Full terms: [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md) ·
Sales page: [SALES.md](SALES.md)

## How to buy

Sales are direct, from the author:

1. Open a GitHub Issue in this repository titled
   `Buy PumpScope — <Basic|Pro|Builder>`.
2. The author replies in that issue with payment instructions.
3. After payment, you receive `pumpscope-v1.0.0.zip` (the complete,
   selftested package) directly.

**Do not buy PumpScope from any other source.** If it was not arranged
with Jawaadalah through this repository, it is not the seller.

## Honest limits

PumpScope is not financial advice, not a trading signal, and not a
promise of profit. Its risk scores are heuristics computed only from the
data you give it.

---

PumpScope by Jawaadalah · Commercial License — see [LICENSE](LICENSE).
