# 10. Reconciliation strategy

After importing thousands of activities, how do you know it worked? You compare Ghostfolio's computed positions to a known reality. This is reconciliation.

## The reconciliation principle

For each account/wallet, you have a target end state: "I have X BTC on this exchange right now, Y ETH on that wallet". Your import is correct iff Ghostfolio (or a quick replay of your activities) yields the same numbers.

If they don't match, the difference tells you what's missing or wrong. Reconciliation is the feedback loop that makes large imports tractable.

## Step-by-step

### 1. Capture target balances

Take a screenshot or note of every account's current holdings. For exchanges this is the wallet/balances page; for hardware wallets it's the device app or a blockchain explorer.

Be precise to enough decimals: 0.00000001 BTC matters when matching dust positions to zero.

### 2. Compute imported balances

For each import file, sum BUY quantities minus SELL quantities per asset. Pseudocode:

```python
balances = defaultdict(Decimal)
for activity in activities:
    base = activity['symbol'].split('-')[0]  # BTC-EUR -> BTC
    if activity['type'] == 'BUY':
        balances[base] += Decimal(activity['quantity'])
    elif activity['type'] == 'SELL':
        balances[base] -= Decimal(activity['quantity'])
```

This gives you the expected end position per account, before any cross-pair fee adjustments.

### 3. Compare and diagnose

For each (account, asset) pair, expected − actual = the discrepancy. Common categories:

| Discrepancy size | Likely cause |
|------------------|--------------|
| Below dust (< 1e-6) | Floating-point rounding; ignore |
| 0.001 to 0.1 of a coin | Staking rewards, affiliate bonuses, or trading fees not booked |
| Significant fraction | Missing transfer, missing trade, wrong type |
| Sign-flipped | Direction confusion (BUY vs SELL swapped) |

### 4. Resolve or accept

For each non-trivial discrepancy:

- **Find the missing source data.** Often a CSV column you didn't parse (staking, affiliate, rebate, deposit, withdrawal types).
- **Add a correction activity.** A small BUY or SELL on a representative date, marked with `"comment": "Reconciliation correction"`.
- **Accept it as noise.** If the value is below your threshold (say, €5 or €50 depending on portfolio scale), document it and move on.

### 5. Rerun

After corrections, recompute. Iterate until you're satisfied.

## Common discrepancy sources

### Staking rewards

Exchanges export staking rewards as a separate transaction type (`staking`, `interest`, `rebate`). If your CSV parser only handles `buy` and `sell`, you'll miss them. Sum these up — they add real position over years.

### Cross-pair trades

Trading BCH/BTC on an exchange uses BTC as the quote currency. The fee is typically charged in BTC. A naive BUY/SELL booking misses the BTC fee impact. Use the exchange's ledger CSV (which lists every asset movement explicitly) instead of just the trade history.

### Internal transfers

If a deposit on exchange A doesn't have a matching withdrawal in your imports (because exchange A is the only thing imported), you end up with phantom holdings. Either import both sides, or skip both (strategy A from chapter 9).

### Lost/forgotten withdrawals

You sent crypto to an external address (paid for something, sent to a friend) and never recorded a SELL. The exchange shows a withdrawal but you only imported trades. Add a SELL at market price to balance.

### Forks and airdrops

You received BSV from the BCH fork, ETHW from the Ethereum merge, FLR/SGB airdrops. These often go untracked in user CSVs and need to be added as small BUYs at unitPrice 0 or at distribution-time market price.

## Reconciliation as a habit

Run reconciliation:
- After each new exchange/wallet import (per-account check)
- Before tax season (full-portfolio check)
- After any Ghostfolio version upgrade (sanity check that nothing got dropped)

A small Python script (50 lines) is enough to do this end-to-end and catches more issues than visual inspection ever will.
