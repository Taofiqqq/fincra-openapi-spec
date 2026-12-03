---
title: Delegated Transaction Reporting
excerpt: >-
  Read the collections and payouts of a business that has given your business
  access.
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

```bash
curl --request GET \
  --url https://api.fincra.com/wallets/delegated-transactions/businesses \
  --header 'accept: application/json' \
  --header 'api-key: <YOUR_SECRET_KEY>'
```

```json
{
  "success": true,
  "message": "Delegated businesses fetched successfully",
  "data": [
    {
      "businessId": "64f0c2a1b7e4d9a3c5f81e20",
      "businessName": "Acme Exchange Limited",
      "currency": "GHS",
      "eventTypes": ["COLLECTION", "PAYOUT"],
      "startDate": "2026-12-07T00:00:00.000Z"
    }
  ]
}
```

| Field          | Meaning                                                     |
| -------------- | ----------------------------------------------------------- |
| `businessId`   | ID of the business you may read                             |
| `businessName` | Its registered name                                         |
| `currency`     | The only currency you may read for this business            |
| `eventTypes`   | `COLLECTION`, `PAYOUT` or both                              |
| `startDate`    | Earliest record you may read. `null` means the full history |

## 2. Fetch transactions

`GET /wallets/delegated-transactions`

Returns collections and payouts, oldest first. Choose one of two modes on the first call:

- **Date range**, to pull history: send `dateFrom` and, optionally, `dateTo`. A window covers 31 days at most.
- **Polling**, to stay up to date: send `updatedSince`. It may be at most 24 hours old.

### Query parameters

| Parameter      | Required                            | Description                                                                                            |
| -------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `dateFrom`     | One of `dateFrom` or `updatedSince` | ISO 8601 date or timestamp (UTC). Start of the window, by creation time                                |
| `dateTo`       | No                                  | ISO 8601 date or timestamp (UTC). End of the window. Defaults to now. A bare date covers the whole day |
| `updatedSince` | One of `dateFrom` or `updatedSince` | ISO 8601 timestamp (UTC), at most 24 hours old. Returns records created or changed since then          |
| `business`     | No                                  | A `businessId` from the businesses list. Left out: every business you may read                         |
| `currency`     | No                                  | Three-letter code, for example `GHS`. Left out: the currency of your access                            |
| `eventType`    | No                                  | `COLLECTION` or `PAYOUT`. Left out: both                                                               |
| `status`       | No                                  | `successful`, `pending` or `failed`                                                                    |
| `perPage`      | No                                  | Records per page. Default 100, maximum 500                                                             |
| `cursor`       | No                                  | `nextCursor` from the previous response. Send it alone to get the next page                            |

### Example: a date range

```bash
curl --request GET \
  --url 'https://api.fincra.com/wallets/delegated-transactions?business=64f0c2a1b7e4d9a3c5f81e20&dateFrom=2026-12-07&dateTo=2026-12-31&perPage=100' \
  --header 'accept: application/json' \
  --header 'api-key: <YOUR_SECRET_KEY>'
```

```json
{
  "success": true,
  "message": "Delegated transactions fetched successfully",
  "data": {
    "results": [
      {
        "businessId": "64f0c2a1b7e4d9a3c5f81e20",
        "businessName": "Acme Exchange Limited",
        "eventType": "PAYOUT",
        "transactionId": "U4ERN1NBOVXZ",
        "executionTimestamp": "2026-12-08T10:12:37Z",
        "referenceId": "eff77dd096d34e70",
        "purpose": "Withdrawal",
        "netAmount": "100.00",
        "netAmountCurrency": "GHS",
        "exchangeRate": null,
        "reportingCurrency": "GHS",
        "fee": { "asset": "GHS", "amount": "2.00" },
        "fundingSource": { "name": "Fincra", "type": "OTHER" },
        "settlementStatus": "completed",
        "settlementTimestamp": "2026-12-08T10:14:35Z",
        "settlementReference": "eff77dd096d34e70"
      },
      {
        "businessId": "64f0c2a1b7e4d9a3c5f81e20",
        "businessName": "Acme Exchange Limited",
        "eventType": "COLLECTION",
        "transactionId": "c622387b-5bb6-4477-a600-9edaf3517286",
        "executionTimestamp": "2026-12-09T12:01:54Z",
        "referenceId": "fcr-mm-9fd08689407d3c009afcb",
        "purpose": null,
        "netAmount": "5.50",
        "netAmountCurrency": "GHS",
        "exchangeRate": null,
        "reportingCurrency": "GHS",
        "fee": { "asset": "GHS", "amount": "4.50" },
        "fundingSource": { "name": "MTN", "type": "MOBILE_MONEY" },
        "settlementStatus": "completed",
        "settlementTimestamp": "2026-12-09T12:15:10Z",
        "settlementReference": "fcr-mm-9fd08689407d3c009afcb"
      }
    ],
    "nextCursor": "b3BhcXVlIGN1cnNvciB2YWx1ZQ",
    "hasMore": true
  }
}
```

### Response fields

| Field                            | Description                                                                                             |
| -------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `businessId`, `businessName`     | The business the record belongs to                                                                      |
| `eventType`                      | `COLLECTION` (money received) or `PAYOUT` (money sent)                                                  |
| `transactionId`                  | The business's own reference for the transaction                                                        |
| `referenceId`                    | Fincra's reference. Unique per record; use it as your key                                               |
| `executionTimestamp`             | When the transaction was created, UTC                                                                   |
| `purpose`                        | Payout description. `null` on collections                                                               |
| `netAmount`, `netAmountCurrency` | Amount received after fees, as a decimal string, and its currency                                       |
| `exchangeRate`                   | Rate applied when a payout was funded from another currency. `null` when no conversion took place       |
| `reportingCurrency`              | The currency of your access                                                                             |
| `fee.amount`, `fee.asset`        | Fee charged, as a decimal string, and its currency                                                      |
| `fundingSource.name`             | Collections: the payer's network or bank, for example `MTN`, `Telecel`, `AirtelTigo`. Payouts: `Fincra` |
| `fundingSource.type`             | `MOBILE_MONEY`, `BANK` or `OTHER`                                                                       |
| `settlementStatus`               | `completed`, `pending` or `failed`                                                                      |
| `settlementTimestamp`            | When it settled, UTC. `null` unless `completed`                                                         |
| `settlementReference`            | Same value as `referenceId`                                                                             |

No payer or beneficiary details are returned.

### Status values

The `status` filter and the `settlementStatus` field describe the same three states with one difference in wording:

| `status` filter | `settlementStatus` in the response |
| --------------- | ---------------------------------- |
| `successful`    | `completed`                        |
| `pending`       | `pending`                          |
| `failed`        | `failed`                           |

## Paging

Each response carries `hasMore` and `nextCursor`. While `hasMore` is `true`, call again with only the cursor:

```bash
curl --request GET \
  --url 'https://api.fincra.com/wallets/delegated-transactions?cursor=<nextCursor>' \
  --header 'api-key: <YOUR_SECRET_KEY>'
```

The cursor remembers your filters and page size. Sending different filters with it returns `422`. In a date range, `nextCursor` is `null` on the last page and every record appears exactly once.

## Polling for changes

Polling returns records created or changed since your last call: a new transaction, a payout that completes or fails, a collection that settles, fails or is reversed.

1. First call: `updatedSince` set to a time in the last 24 hours.
2. Save the records. A record you already hold can come back with a new status, so insert or update by `referenceId`.
3. While `hasMore` is `true`, call again with `cursor` straight away.
4. When `hasMore` is `false`, store `nextCursor`. In polling it is always returned, even with an empty list: it is your bookmark.
5. On your next interval, call with that `cursor` in place of `updatedSince`.

```bash
curl --request GET \
  --url 'https://api.fincra.com/wallets/delegated-transactions?updatedSince=2026-12-08T09:00:00Z' \
  --header 'api-key: <YOUR_SECRET_KEY>'
```

Good to know:

- Poll every few minutes. A bookmark older than 24 hours is refused; if that happens, catch up with a date range and start polling again.
- Results trail real time by about 10 seconds, so a record written in the same second as your call is not skipped.
- A change to a collection more than 3 days after it was created is not picked up by polling. Run a date-range pull once a day for the previous few days to reconcile.

## Errors

Errors use Fincra's standard shape:

```json
{
  "success": false,
  "error": "You do not have access to this resource",
  "errorType": "OPERATION_FORBIDDEN"
}
```

| HTTP status              | When                                                                                                                                                                                    | What to do                                                 |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `403`                    | Your business has no delegated access, or the API key is not valid                                                                                                                      | Check the key. If it is right, ask Fincra to enable access |
| `404` Business not found | `business` is not one you may read                                                                                                                                                      | Use a `businessId` from the businesses list                |
| `404` Currency not found | `currency` is outside your access                                                                                                                                                       | Leave it out, or use the currency from the businesses list |
| `422`                    | A parameter is missing, unknown or out of range: no `dateFrom` or `updatedSince`, a window over 31 days, an `updatedSince` older than 24 hours, or a cursor sent with different filters | Read the `error` message and correct the request           |
| `429`                    | More than 60 requests in a minute                                                                                                                                                       | Wait a minute and retry                                    |