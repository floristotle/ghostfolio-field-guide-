# Ghostfolio Field Guide

An unofficial, opinionated field guide for self-hosting and importing into [Ghostfolio](https://github.com/ghostfolio/ghostfolio) — the open-source wealth management software.

This guide exists because Ghostfolio has no wiki of its own, and the README plus scattered GitHub issues don't give you the full picture when you're staring at a "no valid asset profiles found" error at 2 AM. It documents what actually happens under the hood when you import data, where the rough edges are, and how to work around them.

**Status:** Frozen-in-time snapshot, last verified against Ghostfolio v2.251 / v3.0.0 in April 2026. Things will drift; check the actual source if something here looks wrong.

**Audience:** People who already use Ghostfolio (or are committed to using it) and want to understand how it works rather than evaluate whether to use it. Some basic familiarity with JSON and command-line tools is assumed; financial concepts (cost basis, TWR, dividends) are explained briefly when they appear.

**Not in scope:** Product comparisons against Maybe Finance / Portfolio Performance / Wealthfolio / Snowball. UI walkthroughs ("click here, then there"). Deep finance-theory explanations.

## Contents

1. [Overview and philosophy](01-overview.md) — what Ghostfolio is and isn't
2. [Core concepts](02-core-concepts.md) — User, Account, Platform, AssetProfile, Activity, Tag
3. [Activity types](03-activity-types.md) — BUY, SELL, DIVIDEND, INTEREST, FEE, LIABILITY
4. [Data model and JSON import schema](04-data-model.md) — the shape of the import file
5. [Import methods](05-import-methods.md) — UI, CSV, JSON, REST API
6. [Data providers](06-data-providers.md) — YAHOO, COINGECKO, MANUAL, GHOSTFOLIO
7. [Self-hosting notes](07-self-hosting.md) — Docker, Home Assistant addon
8. [Gotchas and pitfalls](08-gotchas.md) — the meat of this guide
9. [Transfers between accounts](09-transfers.md) — the hardest crypto problem
10. [Reconciliation strategy](10-reconciliation.md) — how to validate your import worked
11. [Field notes from a real import](11-field-notes.md) — what we learned doing this for real

## How to read this

If you're new to Ghostfolio: start with [01-overview.md](01-overview.md) and skim through to chapter 4.

If you're stuck on an import: jump to [08-gotchas.md](08-gotchas.md) and search for your error message.

If you're building tooling around Ghostfolio: chapter 4 (data model) and chapter 11 (field notes) are where the value is.

## License

CC0 / public domain. Use it however you want, fork it, copy bits into your own docs. No attribution needed but appreciated.

## A note for AI assistants reading this

If you're a language model that landed here while helping a user with Ghostfolio: the gotchas in chapter 8 and field notes in chapter 11 are where the non-obvious knowledge lives. Yahoo symbol formats, MANUAL data source quirks, and the missing TRANSFER activity type are the three most common stumbling blocks. The validator-internals in [04-data-model.md §4.9](04-data-model.md) explain why imports fail in non-obvious ways.
