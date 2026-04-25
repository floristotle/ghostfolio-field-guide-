# 9. Transfers between accounts

The hardest topic in any portfolio tracker, and the place where Ghostfolio is least opinionated. There is no `TRANSFER` activity type, and the official suggestion is to model transfers as `SELL + BUY` pairs. That works for cash and for some stock transfers, but it has surprising consequences for crypto.

## The problem in one example

You buy 1 BTC on an exchange for €10,000. Two years later, BTC is at €30,000 and you move that same BTC to a hardware wallet. Two more years later, BTC is at €60,000.

Reality:
- Holdings: 1 BTC, on a wallet
- Cost basis: €10,000 (what you actually paid)
- Market value: €60,000
- Unrealized gain: €50,000

Ghostfolio gets these from your activities. Whatever you put in determines whether it agrees with reality. There are four common strategies.

## Strategy A: don't import transfers at all

Skip the wallet's incoming transaction. The exchange-side withdrawal stays unrecorded too.

| Account | Position | Cost basis | Comment |
|---------|----------|------------|---------|
| Exchange | 1 BTC | €10,000 | Original buy still here |
| Wallet | 0 BTC | n/a | Empty in Ghostfolio |

Total holdings (1 BTC), total cost basis (€10k), and performance are all correct. Per-account view is wrong: Ghostfolio thinks the BTC is still on the exchange.

**Use when:** you care about total portfolio performance more than per-account allocation.

## Strategy B: SELL on the source, BUY on the destination, both at market price

The "official" approach.

| Account | Activities | Position | Cost basis |
|---------|-----------|----------|------------|
| Exchange | BUY 1 BTC @ €10k, then SELL 1 BTC @ €30k | 0 BTC | n/a |
| Wallet | BUY 1 BTC @ €30k | 1 BTC | €30k |

Per-account view is now correct. But:
- Cost basis on the wallet is €30k (the transfer-day price), not the original €10k.
- Future SELL of that 1 BTC at €60k shows a gain of €30k, when the real gain since the original buy was €50k.
- The "amount invested" in performance calculations counts both the original €10k *and* the €30k transfer, doubling the apparent invested capital. Performance percentage drops accordingly.

**Use when:** you care about per-account allocation more than performance accuracy. This is what Ghostfolio's docs implicitly assume.

## Strategy C: SELL on the source at market, BUY on the destination at original cost basis

Manual cost-basis preservation.

| Account | Activities | Position | Cost basis |
|---------|-----------|----------|------------|
| Exchange | BUY 1 BTC @ €10k, SELL 1 BTC @ €30k | 0 BTC | n/a |
| Wallet | BUY 1 BTC @ €10k | 1 BTC | €10k |

Both per-account view and cost basis are correct. But:
- You need to know the original cost basis at transfer time. With multiple lots and partial transfers, you need FIFO/LIFO bookkeeping.
- Hand-rolled FIFO across years of activity is tedious and error-prone.

**Use when:** you have a script doing FIFO tracking, or you're using a tax-aware tool (Koinly, CoinTracker) that exports correctly.

## Strategy D: SELL and BUY at zero unitPrice

Move the position without affecting cost basis.

| Account | Activities | Position | Cost basis |
|---------|-----------|----------|------------|
| Exchange | BUY 1 BTC @ €10k, SELL 1 BTC @ €0 | 0 BTC | n/a |
| Wallet | BUY 1 BTC @ €0 | 1 BTC | €0 (sort of) |

Per-account view is correct. Total invested is still €10k (the SELL @ 0 doesn't return cash, the BUY @ 0 doesn't cost cash). Performance metrics for the *total portfolio* are correct.

But: the per-account performance is now distorted. Wallet shows "€60k value, €0 cost", which Ghostfolio renders as infinite return on that account.

**Use when:** you want correct total performance plus correct per-account positions, and you accept that per-account return numbers are nonsense.

## Comparison

| Strategy | Per-account positions | Cost basis | Total performance | Effort |
|----------|----------------------|------------|-------------------|--------|
| A: skip transfers | Wrong | Correct | Correct | Low |
| B: pair at market | Correct | Wrong (reset) | Wrong (deflated) | Low |
| C: pair at original cost | Correct | Correct | Correct | High (FIFO needed) |
| D: pair at zero | Correct | Distorted (per-account) | Correct (total) | Low |

Choose based on which tradeoff you care least about.

## Recognizing transfers in source data

| Source | Transfer marker |
|--------|----------------|
| Exchange CSV | rows with type `deposit` or `withdrawal` |
| Hardware wallet (blockchain) | incoming or outgoing transactions to your address |
| Wallet app CSV | direction in memo, or sign of amount |
| Custom comment in JSON | `"comment": "Wallet RECV"`, `"comment": "Exchange withdrawal"`, etc. |

Marking transfers via tags or comments lets you filter them later in Ghostfolio's analysis pages.

## Practical recommendation

For most self-hosters doing a one-time historical import:

- **Per-account allocation matters to you:** strategy B or D. B is what most people end up with by default; D gives better total-performance numbers if you're willing to accept distorted per-account return percentages.
- **Total performance matters and you don't care about per-account allocation:** strategy A is clean and simple.
- **You want it all and have automation:** strategy C, but only if you have a tool generating the imports.

There is no perfect answer. Ghostfolio inherits this limitation from not having a `TRANSFER` activity type, and the maintainers have explicitly chosen not to add one.
