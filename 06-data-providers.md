# 6. Data providers

Ghostfolio fetches market prices and asset metadata from external providers. Each one has its own conventions and quirks.

## YAHOO

The default for stocks, ETFs, and major cryptocurrencies. Free, no API key required.

**Symbol conventions:**
- US stocks: bare ticker (`MSFT`, `AAPL`, `TSLA`)
- Non-US stocks: ticker with exchange suffix (`SHELL.AS` for Amsterdam, `RDSA.L` for London)
- Cryptocurrency vs fiat: `BTC-EUR`, `ETH-USD`, `MIOTA-EUR`
- Cryptocurrency vs cryptocurrency pairs: not generally supported by Yahoo; convert via fiat instead

**Quirks:**
- Yahoo returns **split-adjusted** prices for stocks. Pre-split historical prices are retroactively scaled. If you bought 4 TSLA pre-2020-split for ~$900 each, Yahoo shows that as buying 60 TSLA at ~$60 — the split-adjusted view. Your import quantities and prices need to match Yahoo's view, not your broker's original confirmation.
- Yahoo's anti-scraping mechanism (auth cookies and "crumbs") changes periodically. Ghostfolio's Yahoo adapter then breaks until a new release patches it. Symptoms: "Failed to get crumb", "Invalid Crumb", "Invalid Cookie" in the server logs. There's nothing you can do except wait for the upstream fix.
- Delisted tickers (e.g. acquisition targets like SCTY) eventually disappear from Yahoo. Imports referencing them fail with `symbol is not valid for the specified data source`. Workaround: switch to `MANUAL` for those symbols.

## COINGECKO

Used for cryptocurrencies, especially obscure ones Yahoo doesn't carry. Free tier or API key.

**Symbol conventions:** CoinGecko uses lowercase slug-like IDs (`bitcoin`, `ethereum`, `dogecoin`). Different from Yahoo's `BTC-USD` style. Ghostfolio normalizes some common ones, but for less popular coins you'll be using the slug.

**Quirks:**
- Free tier: only 365 days of historical data on the demo API. For older data, switch to Yahoo (works for top crypto) or pay for a CoinGecko API key.
- Rate limits on the free tier are tight. A bulk import of many coins with long histories will hit them. Either space out the imports, or expect some symbols to land with partial market data initially.
- CoinGecko occasionally renames coin IDs (rebrandings, forks). If your import worked last year and now fails, check whether the slug changed.

## MANUAL

For assets Ghostfolio cannot resolve via any provider — physical goods, private equity, custom indices, delisted tokens. You supply everything yourself.

**Rules:**
- `symbol` must not contain hyphens. Use `GOLD-1KG` → `GOLD1KG` or just `GOLD`. The validator rejects hyphens specifically for MANUAL.
- For `BUY` activities, the AssetProfile auto-creates from the activity. You don't need to send an AssetProfile entry.
- For `SELL` and other types, the AssetProfile must already exist or be sent in the same import via the `assetProfiles` array.
- AssetProfile must include `marketData: []` (or a real series). Omitting the field crashes the import.
- You provide `marketData` as `[{ "date": "...", "marketPrice": ... }, ...]`. Ghostfolio uses these for historical valuation; gaps are interpolated linearly.

**Use cases:**
- Physical gold, silver, art
- Real estate
- Private companies (your startup equity, etc.)
- Delisted or rare crypto

## GHOSTFOLIO

A meta-provider that proxies through Ghostfolio's hosted infrastructure. Used for assets that aren't reliably available elsewhere. Requires a Ghostfolio Premium subscription or a server API key.

Most self-hosters don't need this; it's primarily for the SaaS users.

## Picking a provider

| Asset | Provider | Symbol example |
|-------|----------|----------------|
| US stock | YAHOO | `MSFT` |
| European stock | YAHOO | `SHELL.AS` |
| ETF | YAHOO | `VWCE.DE` |
| Major crypto | YAHOO or COINGECKO | `BTC-EUR`, `ETH-USD`, `bitcoin` |
| Obscure crypto | COINGECKO | `kaspa` |
| Delisted ticker | MANUAL | `SCTY` |
| Physical asset | MANUAL | `GOLD1KG` |
| Private equity | MANUAL | `MYSTARTUP` |

**General principle:** pick the highest-quality automatic provider that supports your symbol. Fall back to MANUAL only when no automatic option works, because MANUAL means you are now responsible for keeping prices up to date.
