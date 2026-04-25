# 4. Data model and JSON import schema

The JSON format Ghostfolio accepts on `POST /api/v1/import` (and via the bulk import in the UI) is the same shape used for export. Understand this format and you can build imports from any source.

## 4.1 Top-level structure

```json
{
  "meta": {
    "date": "2026-04-25T00:00:00.000Z",
    "version": "dev"
  },
  "accounts":      [ /* account objects */ ],
  "platforms":     [ /* platform objects */ ],
  "assetProfiles": [ /* asset profile objects */ ],
  "tags":          [ /* tag objects */ ],
  "activities":    [ /* activity objects */ ],
  "user": {
    "settings": {
      "currency": "EUR",
      "performanceCalculationType": "ROAI"
    }
  }
}
```

Only `activities` is strictly required. The other arrays are optional — leave them out if you're posting activities against accounts that already exist.

`meta` and `user` are accepted but not functional for imports; they're metadata from exports.

## 4.2 Account object

```json
{
  "id": "11111111-2222-4333-8444-555555555555",
  "name": "My Brokerage",
  "currency": "EUR",
  "balance": 2000,
  "balances": [
    { "date": "2024-12-31T00:00:00.000Z", "value": 2000 },
    { "date": "2023-12-31T00:00:00.000Z", "value": 1000 }
  ],
  "comment": null,
  "isExcluded": false,
  "platformId": "9da3a8a7-4795-43e3-a6db-ccb914189737"
}
```

`id` is a UUID you choose. Activities reference it via `accountId`. `platformId` references either an entry in your `platforms` array or an existing platform in the database.

## 4.3 Platform object

```json
{
  "id": "9da3a8a7-4795-43e3-a6db-ccb914189737",
  "name": "Interactive Brokers",
  "url": "https://interactivebrokers.com"
}
```

## 4.4 AssetProfile object

```json
{
  "symbol": "GOLD-BAR-1KG",
  "name": "1kg Gold Bar",
  "dataSource": "MANUAL",
  "currency": "EUR",
  "assetClass": "COMMODITY",
  "assetSubClass": "PRECIOUS_METAL",
  "countries": [],
  "sectors": [],
  "holdings": [],
  "cusip": null,
  "figi": null,
  "figiComposite": null,
  "figiShareClass": null,
  "isin": null,
  "isActive": true,
  "marketData": [
    { "date": "2024-01-01T00:00:00.000Z", "marketPrice": 60000 },
    { "date": "2025-01-01T00:00:00.000Z", "marketPrice": 65000 }
  ],
  "url": null,
  "comment": null
}
```

For Yahoo or CoinGecko-resolved assets you don't supply an AssetProfile — Ghostfolio creates it on the fly. Send AssetProfiles **only** for `MANUAL` items, and **only** when the activity references them.

`marketData` for a MANUAL profile is your hand-curated price series. Leave it as `[]` if you don't have one — Ghostfolio will then show a flat-zero history but accept the import.

**Critical:** the `marketData` field must be present (even as `[]`). Omitting it crashes the import service with `Cannot read properties of undefined (reading 'map')`. See chapter 8.

## 4.5 Tag object

```json
{
  "id": "d77affef-3ee3-4f7d-ab5e-3d7dbbfabad7",
  "name": "Long-term"
}
```

Activities reference tags via the `tags` array, which can hold either tag IDs or full tag objects.

## 4.6 Activity object

```json
{
  "accountId": "11111111-2222-4333-8444-555555555555",
  "symbol": "MSFT",
  "dataSource": "YAHOO",
  "currency": "USD",
  "date": "2021-09-16T00:00:00.000Z",
  "type": "BUY",
  "quantity": 5,
  "unitPrice": 298.58,
  "fee": 1.99,
  "comment": "Initial position",
  "tags": []
}
```

Required: `symbol`, `dataSource`, `currency`, `date`, `type`, `quantity`, `unitPrice`, `fee`.
Optional: `accountId`, `comment`, `tags`.

For `FEE` / `INTEREST` / `LIABILITY`, `dataSource` defaults to `MANUAL` if omitted.

## 4.7 Minimal working import

The smallest valid file is one with just an activities array:

```json
{
  "activities": [
    {
      "accountId": null,
      "fee": 0,
      "quantity": 0.1,
      "type": "BUY",
      "unitPrice": 50000,
      "currency": "EUR",
      "dataSource": "YAHOO",
      "date": "2024-12-12T00:00:00.000Z",
      "symbol": "BTC-EUR"
    }
  ]
}
```

If you omit `accountId`, the activity is imported but not linked to any account — it counts toward portfolio totals but each account on the Accounts page shows zero. Always set `accountId` unless you really want unscoped activities.

## 4.8 Duplicate detection

Ghostfolio marks an activity as a duplicate if **all** of these match an existing one:

`accountId` · `comment` · `currency` · `dataSource` · `date` (to the second) · `fee` · `quantity` · `symbol` · `type` · `unitPrice`

Practical consequence: two genuinely-different trades that happen at the same second with the same price/quantity get collapsed into one. Fix: put a unique value in `comment` (an order ID from your source CSV is ideal).

This also means re-imports are *not idempotent* if anything (even a fee rounded differently) changes. Re-importing a near-identical file produces near-duplicates.

## 4.9 Validator behavior

The import is rejected if any single activity fails validation. There's no per-activity error collection — one bad row breaks the whole batch.

Rules (derived from the source code):

1. **`dataSource` must be in your enabled list.** Defaults: YAHOO, COINGECKO, MANUAL, GHOSTFOLIO.
2. **For `MANUAL + BUY`** (and `FEE`/`INTEREST`/`LIABILITY`): the AssetProfile is auto-created from the activity. No pre-existing profile needed.
3. **For all other type+source combinations**: Ghostfolio first looks up the AssetProfile via the data provider (Yahoo, CoinGecko). If that fails, it falls back to the `assetProfiles` array in your import. If neither works, the import fails with `symbol is not valid for the specified data source`.
4. **`MANUAL` symbols cannot contain hyphens** (`-`). Use `BTC` not `BTC-EUR`. The currency is already in a separate field.
5. **`accountId` must reference either an existing account or an entry in your `accounts` array.**
6. **AssetProfiles in the import must include `marketData`** (empty array is fine), or the post-validation step crashes with a TypeError.

If you understand these six rules, 90% of your import errors become diagnosable.

## 4.10 What happens after import

Once activities are accepted, Ghostfolio queues background jobs to fetch historical market data for each new symbol. These run via a Bull queue; you can inspect them in `Admin → Job Queue` (or `Beheer → Opdracht Wachtrij` on a Dutch interface).

For a fresh import going back several years across many symbols, this can be heavy enough to crash the Node process on small VPS instances. See chapter 8.
