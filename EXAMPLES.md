# PumpScope — Real Example Output

Unedited output of PumpScope v1.0.0, captured 8 Dec 2026 from the actual
release package. The trade file used for `score` is the synthetic sample
in `samples/` — labelled synthetic, included so anyone can reproduce the
run after purchase.

## 1. Price / buy preview

```
$ pumpscope price --sol 1 --app
PumpScope price — bonding curve state
  Real SOL in curve      : 0.0000 SOL
  Spot price             : 0.0000000280 SOL / token
  Market cap (spot x 1B) : 27.96 SOL
  Graduation progress    : 0.00%
  SOL needed to graduate : 86.0814 SOL
  Fee rate for one trade : 1.70% (switches: app)
  Buy 1.0000 SOL -> 34,043,152.70 tokens (fees 0.017000 SOL, price impact +6.66%)
```

## 2. Round-trip simulation — what the fees really cost

```
$ pumpscope simulate --sol 1
PumpScope simulate — round trip with full fee stack
  Buy in                 : 1.0000 SOL (via_app=True, block0=False)
  Tokens received        : 34,043,152.70
  Tokens sold            : 34,043,152.70 (100%)
  Net SOL out            : 0.966289 SOL
  Total fees paid        : 0.033711 SOL
  Net PnL                : -0.033711 SOL (-3.37%)
```

Buying and immediately selling 1 SOL, with nobody else trading in
between, loses **3.37% to fees alone**. That is the number PumpScope
exists to show you up front.

## 3. Risk score from a trade file

```
$ pumpscope score --input samples/sample_trades.json
PumpScope score — samples/sample_trades.json
  Risk score             : 72.55 / 100 -> HIGH
  Data coverage          : 100%
  Trades analysed        : 12 (9 buys, 3 sells)
  - same_block_concentration      84.7  84.7% of buy volume (21.0000 of 24.8000 SOL) landed in the earliest block present in the data (block 250000000).
  - top_wallet_dominance          48.4  Largest single buyer wallet accounts for 48.4% of buy volume (12.0000 of 24.8000 SOL).
  - top3_concentration            84.7  Top 3 buyer wallets together account for 84.7% of buy volume across 9 unique buyer wallets in the input.
  - early_dump_speed              60.5  Sells within the first 300 seconds total 15.0000 SOL, i.e. 60.5% of all buy volume (24.8000 SOL).
  - sell_pressure                 68.5  Total sell volume 17.0000 SOL equals 68.5% of total buy volume 24.8000 SOL in the input.
  - curve_progress                90.8  Net SOL retained in the input (buys minus sells) is 7.8000 SOL, i.e. 9.2% of the ~85 SOL graduation target; low progress scores as higher risk in this heuristic.
  - token_age                     80.0  Metadata states an age of 12 minutes (under 1 hour); younger tokens score as higher risk in this heuristic.
```

Every signal shows its arithmetic. A signal whose data is missing is
reported as "no data" — PumpScope never invents a number.

---

Examples from PumpScope v1.0.0 by Jawaadalah.
