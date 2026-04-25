# 3. Activity types

Ghostfolio supports six activity types. Each one affects positions, cash, or both, in slightly different ways.

## BUY

The standard purchase. Increases your position by `quantity` and (conceptually) decreases your cash by `quantity × unitPrice + fee`. The `currency` field on the activity is the currency you paid in.

**Edge case:** if you `BUY` a `MANUAL` AssetProfile that doesn't exist yet, Ghostfolio auto-creates the AssetProfile from the activity. This is the only activity type that does this — for SELL/DIVIDEND/etc., the AssetProfile must already exist or be supplied via the `assetProfiles` array in your import.

## SELL

The standard disposal. Decreases your position by `quantity` and increases your cash by `quantity × unitPrice − fee`. Cost basis tracking is FIFO under the hood (Ghostfolio doesn't expose lot selection in the UI).

**Edge case:** if you SELL more than you own, you end up with a negative position. Ghostfolio doesn't block this; it'll happily display a negative balance. Usually a sign that a deposit or transfer wasn't imported.

## DIVIDEND

A cash payment from an asset you hold. In modern Ghostfolio versions:
- It does **not** change your position quantity (unlike a stock dividend or DRIP — those are a separate event)
- It increases your cash
- It contributes to performance metrics

The `quantity` field on a DIVIDEND activity is the number of underlying shares used for the per-share dividend calculation. The `unitPrice` is dividend-per-share.

**Edge case:** in some older Ghostfolio versions (and in some import paths) DIVIDEND quantity *did* affect the position. If you're importing staking rewards on Bitvavo and they show up as DIVIDEND in your CSV, decide carefully whether to keep them as DIVIDEND or convert to BUY-with-unitPrice-zero. See chapter 8.

## INTEREST

Cash earned without an underlying asset (savings account interest, lending interest). Pure cash inflow. Doesn't have a position — the `symbol` field is conventionally something like `EUR` or a custom MANUAL symbol representing the source.

`dataSource` defaults to `MANUAL` if you omit it.

## FEE

Cash outflow without a corresponding trade (account fees, custody fees). Decreases cash. No position impact.

## LIABILITY

A debt or short position. Has negative net-worth impact. In practice: rarely used because the UI/dashboard support is incomplete. Some users report that LIABILITY activities don't always feed into the analysis numbers (Ghostfolio Discussions has open threads about this). For strict net-worth tracking with debts, you may need to track outside Ghostfolio.

## Deprecated: ITEM

Older docs and scripts reference an `ITEM` activity type for physical goods (gold bars, art). This has been replaced by a regular `BUY` against a `MANUAL` AssetProfile. Sending `ITEM` in a current import is rejected.

## Picking the right type

When you're not sure:

| You receive... | Type |
|----------------|------|
| Dividend from a stock | `DIVIDEND` |
| Staking reward in crypto | `BUY` with `unitPrice: 0` (most reliable) |
| Interest on a savings account | `INTEREST` |
| An airdrop or fork | `BUY` with `unitPrice: 0` |
| A referral bonus in fiat | `INTEREST` |
| A referral bonus in crypto | `BUY` with `unitPrice: 0` |
| Cashback in fiat | `INTEREST` |
| A gift of crypto | `BUY` with `unitPrice: 0` (or market price if you want cost basis) |

The `BUY` with `unitPrice: 0` pattern is your friend for "I received this for free" scenarios, because it cleanly increases position without polluting your cost basis.
