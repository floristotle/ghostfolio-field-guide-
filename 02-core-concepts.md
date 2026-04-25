# 2. Core concepts

Ghostfolio's data model has six entities you need to understand before importing anything. Each one has a UUID — a 128-bit unique identifier formatted like `a3479323-c473-4017-9ec8-80bd7b907bd6`. UUIDs are how Ghostfolio links things together internally; you'll see them in URLs and import files.

## User

Top-level container. Each user owns their own accounts, activities, asset profiles, and tags. In a self-hosted single-user setup you only ever see one user, but the data model supports multi-user.

## Account

A logical bucket for activities — typically one per broker, exchange, or wallet (e.g. "Bitvavo", "DEGIRO", "Hardware wallet"). An account has:

- A name and optional platform reference
- A base currency (EUR, USD, etc.)
- A `balance` — the current cash sitting in the account
- A `balances` history — `{date, value}` snapshots over time

Balances are independent of activities. Setting a balance to €5000 doesn't create an activity; it just updates a number on the account record. This matters when modeling cash positions versus invested positions.

## Platform

A reference entity describing where an account lives — Bitvavo, DEGIRO, Coinbase, etc. Platforms are shared across users (they're metadata, not user data). Ghostfolio ships with many predefined platforms; you can add your own.

## AssetProfile (also called SymbolProfile internally)

A description of an asset — name, ticker symbol, currency, asset class, data source. This is what activities point to. When you import a `BUY 5 MSFT` activity, Ghostfolio either finds an existing AssetProfile for MSFT or creates a new one by querying the data source (Yahoo Finance for stocks).

Key fields:

- `symbol` — the ticker (e.g. `MSFT`, `BTC-USD`)
- `dataSource` — where to fetch prices: `YAHOO`, `COINGECKO`, `MANUAL`, `GHOSTFOLIO`
- `currency` — the asset's native currency
- `assetClass` and `assetSubClass` — categorization (`EQUITY` / `STOCK`, `LIQUIDITY` / `CASH`, etc.)
- `marketData` — historical price points (only for `MANUAL`)

For data sources Ghostfolio can query directly (Yahoo, CoinGecko), `marketData` is fetched automatically by background jobs. For `MANUAL` you supply it yourself.

## Activity (also called Order internally)

A single financial event. Each activity references one Account and one AssetProfile, and has:

- `type` — `BUY`, `SELL`, `DIVIDEND`, `INTEREST`, `FEE`, `LIABILITY`
- `date` — ISO 8601 timestamp
- `quantity` — how many units
- `unitPrice` — price per unit at the time
- `fee` — transaction fee
- `currency` — currency of the price (often but not always equals the asset's currency)
- `comment` and `tags` — free-form metadata

Activities are immutable in spirit: you don't usually edit them, you delete and recreate. The `currency` field in particular cannot be changed via the UI — see chapter 8.

## Tag

A free-form label you can attach to activities for filtering and reporting. Useful for marking transfers, staking rewards, tax categories, or any custom slice of your data. Tags are user-scoped (each user has their own tag list).

## How they connect

```
User
 ├── Accounts        (Bitvavo, DEGIRO, Wallets, ...)
 │    └── Activities (BUY 5 MSFT @ $300, ...)
 │         ├── references AssetProfile (MSFT)
 │         └── has Tags ([Long-term, US])
 ├── AssetProfiles  (MSFT, BTC-EUR, gold-bar, ...)
 └── Tags           (Long-term, Staking, Transfer, ...)
```

The data model is normalized: an AssetProfile exists once even if 200 activities reference it, and an Account is a single record even if it has thousands of activities.
