---
title: Delegated Transaction Reporting
deprecated: false
hidden: true
metadata:
  robots: index
---
This API lets your business read the collections and payouts of another business that has agreed to share them with you. Fincra sets up the access. You call with your own API key and never handle the other business's credentials.

## Before you start

- **Access.** Fincra enables it for your business. The access names each business you may read, one currency, the record types (collections, payouts, or both) and, optionally, a start date. Records created before the start date are never returned.
- **Authentication.** Send your secret API key in the `api-key` header, as on every other Fincra endpoint.
- **Base URLs.** Live: `https://api.fincra.com`. Sandbox: `https://sandboxapi.fincra.com`.
- **Rate limit.** 60 requests a minute. Request 61 inside the same minute returns `429`.

## 1. List the businesses you can read

`GET /wallets/delegated-transactions/businesses`

Returns one entry for each business you have access to. Use `businessId` from this list as the `business` filter when you fetch transactions.

<br />

## 2. Fetch transactions

`GET /wallets/delegated-transactions`

Returns collections and payouts, oldest first. Choose one of two modes on the first call:

- **Date range**, to pull history: send `dateFrom` and, optionally, `dateTo`. A window covers 31 days at most.
- **Polling**, to stay up to date: send `updatedSince`. It may be at most 24 hours old.

### Query parameters

### Example: a date range

<br />

### Response fields

No payer or beneficiary details are returned.

### Status values

The `status` filter and the `settlementStatus` field describe the same three states with one difference in wording:

## Paging

Each response carries `hasMore` and `nextCursor`. While `hasMore` is `true`, call again with only the cursor:

The cursor remembers your filters and page size. Sending different filters with it returns `422`. In a date range, `nextCursor` is `null` on the last page and every record appears exactly once.

## Polling for changes

Polling returns records created or changed since your last call: a new transaction, a payout that completes or fails, a collection that settles, fails or is reversed.

1. First call: `updatedSince` set to a time in the last 24 hours.
2. Save the records. A record you already hold can come back with a new status, so insert or update by `referenceId`.
3. While `hasMore` is `true`, call again with `cursor` straight away.
4. When `hasMore` is `false`, store `nextCursor`. In polling it is always returned, even with an empty list: it is your bookmark.
5. On your next interval, call with that `cursor` in place of `updatedSince`.

Good to know:

- Poll every few minutes. A bookmark older than 24 hours is refused; if that happens, catch up with a date range and start polling again.
- Results trail real time by about 10 seconds, so a record written in the same second as your call is not skipped.
- A change to a collection more than 3 days after it was created is not picked up by polling. Run a date-range pull once a day for the previous few days to reconcile.

## Errors

Errors use Fincra's standard shape:
