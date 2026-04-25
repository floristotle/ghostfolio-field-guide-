# 1. Overview and philosophy

Ghostfolio is a privacy-friendly, self-hostable wealth management web app. You record your buys, sells, dividends, and other activities; Ghostfolio fetches market prices in the background and shows you positions, performance, and analytics.

## What it tracks

- **Stocks and ETFs** via Yahoo Finance
- **Cryptocurrencies** via CoinGecko or Yahoo
- **Manually defined assets** (private equity, physical gold, real estate) where you supply the price history yourself
- **Cash positions** as account balances, including derived currencies

## What it doesn't do

- No native broker sync. There's no built-in "connect your DEGIRO/IBKR/Revolut account" button. You import from CSV exports or build JSON import files.
- No native transfer activity type. Moving 0.5 BTC from your exchange to your hardware wallet is not modeled directly; you have to fake it with a SELL+BUY pair (see chapter 9).
- No native stock-split correction. If your broker reports pre-split share counts, you adjust them manually before import.
- No serious tax-lot accounting (FIFO, HIFO, specific identification). For tax-grade reporting you'd use Koinly or similar; Ghostfolio is a portfolio tracker, not a tax tool.

## Mental model

Think of Ghostfolio as a **ledger that knows about prices**. You hand it a stream of activity events; it stores them in a Postgres database, and on every page load it replays the events to reconstruct positions, then multiplies positions by current market prices to get values.

The implication: if your activity stream is wrong (duplicates, missing transfers, wrong currencies), the displayed numbers are wrong. Ghostfolio doesn't reconcile against a "source of truth" — it *is* the source of truth, derived from what you fed it.

## Hosting options

- **Self-hosted via Docker** (the canonical path). Postgres, Redis, and the Ghostfolio container.
- **Self-hosted via Home Assistant addon** (community-maintained wrapper around the Docker setup). Convenient if you already run Home Assistant; same software, same database schema, just preconfigured.
- **Hosted by Ghostfolio Inc.** (subscription). Same product, no infrastructure management.

This guide focuses on self-hosted setups because that's where most of the rough edges live.

## Versioning

Ghostfolio uses semantic-ish versioning but breaking changes happen between minor releases too. Always test imports on a non-production database first, and keep your JSON import files version-controlled so you can re-run them after a major upgrade.
