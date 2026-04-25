# 8. Gotchas and pitfalls

The single most useful chapter, organized by the error message or symptom you'll see.

## "Unexpected format" on UI import

**Cause:** the JSON has no `activities` array, or it's empty.

The UI import requires at least one activity. To update only account balances, use the REST API (`PUT /api/v1/account/{id}`) or edit the account in the UI. To pre-create accounts without activities, send `{"accounts": [...], "activities": []}` won't work either — the UI rejects empty activities.

## "symbol is not valid for the specified data source"

**Cause 1:** MANUAL symbol contains a hyphen.

`DGD-EUR` is invalid for MANUAL. Use `DGD`. Currency goes in the `currency` field.

**Cause 2:** MANUAL activity (non-BUY type) without an AssetProfile.

For `MANUAL + BUY`, Ghostfolio auto-creates the AssetProfile from the activity. For `MANUAL + SELL` (or DIVIDEND, etc.), it expects the AssetProfile to exist already, either in the database or in the same import's `assetProfiles` array. Send the profile alongside the activity:

```json
"assetProfiles": [
  {
    "symbol": "DGD",
    "dataSource": "MANUAL",
    "currency": "EUR",
    "name": "DigixDAO",
    "marketData": []
  }
]
```

**Cause 3:** Yahoo doesn't recognize the ticker (delisted, renamed).

Switch the activity's `dataSource` to `MANUAL` and provide an AssetProfile.

## "Cannot read properties of undefined (reading 'map')"

**Cause:** AssetProfile in your import is missing the `marketData` field.

The import service does `assetProfileWithMarketData.marketData.map(...)` without a null-check. Always include `marketData: []` (empty array is fine):

```json
{
  "symbol": "DGD",
  "dataSource": "MANUAL",
  "currency": "EUR",
  "name": "DigixDAO",
  "marketData": []
}
```

## All accounts show 0 activities, but Admin shows hundreds

**Cause:** activities were imported with `accountId: null` or with UUIDs that don't match any account.

Activities without a valid `accountId` count toward the global portfolio total but aren't attached to any account. The Accounts page therefore shows 0 for each, while the Admin panel correctly counts the activities.

**Fix:** delete the orphaned activities and re-import with proper `accountId` values. Get the UUIDs from `Accounts → ... → Edit` (the UUID is in the form, or in the URL on some Ghostfolio versions).

## Activity duplicates after re-import

**Cause:** the duplicate detector matches on a strict 10-field key that includes `comment`, `fee`, and `unitPrice`. If anything is rounded differently between runs, a "near duplicate" sneaks through.

**Fix:** make `comment` unique per source row (use the broker's order ID, transaction hash, or a sequence number). Then re-imports either skip or replace cleanly.

## Cannot edit the currency of an existing activity

**Cause:** Ghostfolio's UI doesn't expose currency editing. The field is set at creation and locked.

**Fix:** delete the activity and recreate with the right currency. Bulk-fix via the REST API (`DELETE /api/v1/order/{id}` followed by `POST /api/v1/order`).

## Stock split shows wrong quantity / price

**Cause:** Yahoo returns split-adjusted prices, but your broker's CSV has pre-split data.

Ghostfolio has no native SPLIT activity. A community PR was rejected in 2025 with the rationale that splits should be handled by adjusting the import data.

**Fix:** before importing, multiply pre-split quantities by the split factor and divide prices by the same factor. For a 5-for-1 split, 4 shares at $900 becomes 20 shares at $180.

For reverse splits with ISIN changes (e.g. small biotech reverse splits), treat each ISIN as a separate MANUAL symbol and bridge them with paired SELL/BUY activities.

## OOM crash during background data gathering

**Cause:** the `GATHER_HISTORICAL_MARKET_DATA` job iterates many symbols across many years; the Node process exceeds its heap limit.

Mitigations from chapter 7: increase `NODE_OPTIONS`, pause the queue, batch imports.

## Yahoo Finance breaks every few months

**Cause:** Yahoo periodically changes its anti-scraping mechanism (cookies, "crumbs"). Ghostfolio's adapter then needs a patch.

**Fix:** wait for an upstream release, or temporarily switch affected symbols to MANUAL with hand-curated `marketData`.

## Missing market data after import

**Cause:** the data-gathering queue is still working through your symbols.

**Fix:** wait, or trigger manually from `Admin → Market Data → [symbol] → refresh`.

## Negative balance after a SELL

**Cause:** the SELL exists but the corresponding BUY (or deposit-as-BUY for a wallet) is missing from your import.

**Fix:** add a BUY for the missing inflow. For wallet RECVs that you can't easily price, use `unitPrice: 0` to add the position without polluting cost basis.

## DIVIDEND shows up in cash but not in performance

**Cause:** in some Ghostfolio versions DIVIDEND is treated as a cash event only, not as a return component, depending on the `performanceCalculationType` setting.

**Fix:** check the user setting (ROAI vs TWR vs MWR — Time-Weighted Return is the SaaS-style standard, ROAI is Ghostfolio's "Rate Of Adjusted Investment"). Different settings count dividends differently.

## Future-dated activities silently become drafts

**Cause:** if you accidentally set a date in the future (timezone bug, wrong year), Ghostfolio stores the activity as a draft. It doesn't count toward positions or performance.

**Fix:** check the Activities filter for "drafts". Edit the date and save to promote.

## LIABILITY values don't show in dashboard

**Cause:** known incomplete UI integration. The values are in the database but not reflected in all summaries.

**Workaround:** track liabilities outside Ghostfolio for net-worth purposes, or wait for upstream improvements.

## `GHOSTFOLIO` data source missing

**Cause:** the GHOSTFOLIO meta-provider requires either a Premium subscription (SaaS) or a server API key (self-hosted with paid access).

**Fix:** fall back to YAHOO or COINGECKO, or use MANUAL with your own data.

## Performance number looks too low

**Cause:** transfers between your accounts are imported as SELL+BUY pairs at market price. Each transfer adds to "amount invested" without adding to your real capital outlay, deflating the percentage.

See chapter 9 for the full explanation and fix options.
