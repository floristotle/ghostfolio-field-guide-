# 11. Field notes from a real import

This guide came out of a multi-week project: importing roughly a decade of crypto and stock trading history from many sources (multiple exchanges, several wallets, a brokerage, a physical asset, two cash accounts) into a self-hosted Ghostfolio.

These are the things that surprised the people doing the import, written as field notes rather than reference material.

## You will discover that some sources are missing

Not every exchange exports clean CSVs. Some give you partial data, some have changed their export formats over the years and the old format isn't documented, some have shut down. Plan for some imports being approximate.

The first thing to do with any new source: read every column of the CSV header. There will be columns you didn't expect (staking, affiliate, rebate, internal transfer fees) that contain real value but are easy to skip.

## The validator surfaces problems one at a time

Ghostfolio's import validator stops at the first failed activity. It doesn't return a list of problems — you fix one, re-upload, fix the next. Plan for many iterations on a large import.

This makes pre-validation worth it. A tiny Python check that reads your import JSON and complains about hyphens-in-MANUAL-symbols, missing `marketData`, or symbols Yahoo doesn't recognize will save you a lot of round trips.

## Background jobs are a separate failure mode

Even after the import returns "success", Ghostfolio runs background jobs to gather historical market data for the new symbols. On modest hardware these can OOM-crash the entire app, which then restarts and tries again, and again.

Symptoms include the app being unreachable for tens of seconds at a time, Prisma transaction rollback errors flooding the logs, and the dashboard occasionally showing nonsensical numbers because cached values were partial when the crash happened.

If you're hitting this: pause the data-gathering queue while you finalize imports, and resume once everything is settled.

## The "no per-account balances" failure mode is sneaky

It's possible to import all your activities successfully and have everything count toward your portfolio total, while every single account on the Accounts page shows zero activities. Cause: you forgot to set `accountId` on the activities, or you used UUIDs that don't match any account in your database.

The portfolio total looking right (and the chart looking like a real chart) makes this hard to spot. If individual accounts all show zero, check the activities' `accountId` values, not the account UUIDs.

## Cost basis after transfers is a deep rabbit hole

Once you start moving crypto between exchanges and wallets, your cost basis becomes unreliable unless you actively manage it. This isn't a Ghostfolio bug — it's an inherent consequence of not having a TRANSFER activity type. See chapter 9 for the mathematics.

The pragmatic call we ended up making: accept that the per-account performance numbers are slightly distorted, and treat the *total portfolio* performance as the only number worth trusting. If you need accurate per-asset cost basis for tax purposes, use a tool that does FIFO tracking (Koinly) instead of trying to retrofit it into Ghostfolio.

## The Yahoo adapter will break, eventually

Don't be alarmed when, six months from now, your historical data stops updating and your logs are full of "Failed to get crumb" errors. Yahoo changes its anti-scraping measures every so often and Ghostfolio releases a patch within days. Just upgrade.

## Reconciliation finds ghosts

When you check your imports against known balances, you'll find dust positions you'd forgotten existed. A few BNT on a defunct exchange, 0.02 EMC from a 2017 trade, a fork-token you didn't claim. These are real but irrelevant.

Decide on a noise threshold (e.g. €50 in current value) and accept everything below it. For positions above the threshold that don't reconcile, dig until you find the source. Often it's a withdrawal you forgot, or a deposit from an unrecorded source.

## The Home Assistant addon hides the iframe

If you're running the HA addon, Ghostfolio is served through Home Assistant's ingress proxy as a nested iframe. This means:

- Browser automation tools (Selenium, Playwright, LLM browser agents) struggle to inspect Ghostfolio's DOM because of cross-origin restrictions.
- Direct REST API calls bypass the iframe and work fine, given the right authentication.
- For LLM agents specifically: assume the browser route is expensive (lots of screenshots) and prefer JSON file generation + manual upload by the human.

## What's worth automating

After doing a large import once, here are the steps worth scripting for next time:

1. **CSV → Ghostfolio JSON converters per source.** One per exchange you use. They get reusable.
2. **Pre-flight validator.** Checks for known import-blockers: MANUAL hyphens, missing marketData, unknown Yahoo symbols.
3. **Reconciliation script.** Sums BUY-SELL per asset across all import files. Diffs against your target balances.
4. **Round-trip test.** After import, query the Ghostfolio API for each account's holdings and compare to your target.

Your first time through, you'll do all of this manually. The second time it should be a single command.

## Final reflection

Ghostfolio is excellent for what it does. It's a data display layer on top of a transaction ledger. The quality of the display is bounded by the quality of the ledger you give it. For a clean ongoing portfolio (start using it today, log every trade going forward) it's nearly ideal. For backfilling years of messy crypto history, expect a lot of cleanup work, and don't be discouraged by the rough edges — they're solvable, just not always documented.
