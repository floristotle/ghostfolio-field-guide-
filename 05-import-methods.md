# 5. Import methods

Three ways to get data into Ghostfolio. Pick based on data volume and how often you'll re-run the import.

## UI: Activities → Import

The graphical path. From the Activities page, click the import icon and pick a JSON file. Suitable for one-shot manual imports.

**Quirks:**
- The UI rejects JSON without an `activities` array, even if you only meant to update accounts. Error message: "Unexpected format". To update only account balances, use the REST API or edit the account in the UI directly.
- Errors are shown as a toast (sometimes truncated). Check the server logs for the full stack trace.
- There's no preview / dry-run mode in the UI. You commit when you upload.

## CSV import

Some Ghostfolio versions support direct CSV upload for limited brokers. The CSV importer maps a fixed set of column names to activity fields. In practice, building JSON yourself is more reliable than relying on Ghostfolio's CSV interpreter — you control every field.

The community-recommended workflow for non-trivial imports is: read your broker's CSV with a script, transform to Ghostfolio's JSON shape, validate, then upload.

## REST API: `POST /api/v1/import`

The programmable path. Same JSON format as the UI import. Useful for automation, scheduled imports, or scripted pipelines.

```bash
curl -X POST "$GHOSTFOLIO_URL/api/v1/import" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @your-import.json
```

The bearer token is found in your Ghostfolio user menu → "My Ghostfolio" → Security tab → Bearer Token.

## REST API: account updates

To update only account balances (without going through the activities import), use:

```bash
curl -X PUT "$GHOSTFOLIO_URL/api/v1/account/$ACCOUNT_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Savings",
    "currency": "EUR",
    "balance": 5000,
    "isExcluded": false
  }'
```

This is the cleanest way to set cash positions without faking them as activities.

## Direct database writes

Strongly discouraged, but technically possible since you self-host. Ghostfolio uses Postgres via Prisma; the schema is in [`prisma/schema.prisma`](https://github.com/ghostfolio/ghostfolio/blob/main/prisma/schema.prisma) of the source repo.

Reasons not to do this:
- You bypass all validation logic
- Foreign-key integrity is your problem
- A schema migration in the next version may break your direct writes
- The Redis cache will lie until manually invalidated

Reasons to do this anyway:
- Bulk-deleting many activities (the API requires per-activity DELETE calls)
- Recovering from a corrupted import

If you do touch the database, take a `pg_dump` first.

## Choosing a method

| Scenario | Recommended method |
|----------|-------------------|
| One-time historical import from CSV exports | Build JSON, upload via UI |
| Periodic sync from a broker | REST API on a cron |
| Adding a single trade right now | UI activity creation form |
| Updating a cash balance | UI edit account, or REST API PUT |
| Bulk-deleting hundreds of duplicates | REST API or, in extremis, direct SQL |
