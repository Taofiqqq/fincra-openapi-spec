---
title: TZS Virtual Account
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
This guide provides instructions for integrating **static TZS Virtual Accounts** via API. Merchants can create **permanent virtual accounts** to receive TZS payments from customers.

To create an account, send a request to this endpoint:

```shell POST
{{base_url}}/profile/virtual-accounts/requests
```
```shell cURL
curl --location 'https://api.fincra.com/profile/virtual-accounts/requests' \
--header 'api-key: <Your API secret key>' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--data '{
  "accountType": "individual",
  "currency": "TZS",
  "KYCInformation": {
    "firstName": "Neema",
    "lastName": "Mwakyusa"
  }
}'
```

These Virtual Accounts can receive TZS payments from customers, which are automatically reflected in the merchant’s TZS wallet.

> 📘 Important
>
> * Requests for both Individual and corporate TZS virtual accounts are issued in real time.
> * Funds received by a virtual account are settled into the merchant’s TZS wallet.

## 🔐 Authentication

| Type             | Details                                                              |
| ---------------- | -------------------------------------------------------------------- |
| **Header**       | `api-key`                                                            |
| **Content-Type** | `application/json`                                                   |
| **API Keys**     | Available under `My Acc > Acc Settings > API Keys` on your dashboard |

<br />

## 🏦 Supported Bank

| Bank Name          | SWIFT Code | Notes                       |
| ------------------ | ---------- | --------------------------- |
| Mwanga Hakika Bank | MWCBTZTZ   | Default issuing institution |

New TZS virtual accounts are issued by Mwanga Hakika Bank. The issuing bank is returned in `accountInformation.bankName`. As additional bank options become available, this page will be updated.

<br />

## Settlement Reference 🕒

| Payment Type | Cut off Time                     | Settlement Time |
| ------------ | -------------------------------- | --------------- |
| TIPS         | N/A                              | Instant         |
| TISS         | 5pm (Subject to initiating bank) | Same day        |
| Mobile Money | N/A                              | Instant         |

## Fields for Virtual Account Creation (Corporate & Individual)

To create a virtual account, you'll need to pass information such as currency, accountType and KYCInformation. Please find below the request parameters for both corporate and individual accounts.

### 📁 Individual Virtual Account

| Field                      | Required | Type   | Description                                             |
| -------------------------- | -------- | ------ | ------------------------------------------------------- |
| `currency`                 | Yes      | string | Must be `"TZS"`                                         |
| `accountType`              | Yes      | string | Must be `"individual"`                                  |
| `KYCInformation.firstName` | Yes      | string | Customer’s first name. Plain letters only (no accents or special characters). |
| `KYCInformation.lastName`  | Yes      | string | Customer’s last name. Plain letters only.               |
| `KYCInformation.email`     | No       | string | Customer’s email                                        |
| `merchantReference`        | No       | string | Unique reference on your system                         |

### 📁 Corporate Virtual Account

| Field                         | Required | Type   | Description                            |
| ----------------------------- | -------- | ------ | -------------------------------------- |
| `currency`                    | Yes      | string | Must be `"TZS"`                        |
| `accountType`                 | Yes      | string | Must be `"corporate"`                  |
| `KYCInformation.businessName` | Yes      | string | Merchant’s business name. Plain letters only. |
| `KYCInformation.email`        | No       | string | Business email                         |
| `merchantReference`           | No       | string | Unique reference on your system        |

> 🚧 Do not send `phoneNumber`
>
> `phoneNumber` is not accepted for TZS virtual accounts. A request that includes it will be rejected.

<br />

## Request a Virtual Account

### Sample Request Payloads

```json Individual
{
  "accountType": "individual",
  "currency": "TZS",
  "KYCInformation": {
    "firstName": "Neema",
    "lastName": "Mwakyusa"
  }
}
```
```json With Reference
{
  "accountType": "individual",
  "currency": "TZS",
  "KYCInformation": {
    "firstName": "Neema",
    "lastName": "Mwakyusa"
  },
  "merchantReference": "004546763"
}
```
```json Corporate
{
  "accountType": "corporate",
  "currency": "TZS",
  "KYCInformation": {
    "businessName": "Dar Traders Limited",
    "email": "finance@dartraders.co.tz"
  }
}
```

If successful, you will receive a JSON response with the details of the newly created virtual account.

### Sample Response

```json Response
{
  "success": true,
  "message": "A TZS virtual account has been created for you",
  "data": {
    "status": "approved",
    "isActive": true,
    "accountNumber": "2150090000289",
    "merchantReference": "004546763",
    "KYCInformation": {
      "businessName": "Dar Traders Limited"
    },
    "accountInformation": {
      "accountNumber": "2150090000289",
      "accountName": "Dar Traders Limited",
      "bankName": "MWANGA HAKIKA BANK"
    },
    "isPermanent": true,
    "expiresAt": null,
    "virtualAccountType": "main",
    "_id": "6892038f2a1b4c0012f403e9",
    "business": "64fefa1382a85f3eca573e83",
    "currency": "TZS",
    "accountType": "corporate",
    "entityType": "main_account",
    "currencyType": "fiat",
    "createdAt": "2026-12-09T08:33:51.728Z",
    "updatedAt": "2026-12-09T08:33:51.728Z"
  }
}
```

**Notes:**

- `_id`: Unique virtual account ID (accountId).
- `business`: Your Business ID.

### Receive and validate webhook notifications

Listen for webhook events. We send a notification to your webhook URL when the virtual account is created, and for every collection it receives.

<br />

## Sample Webhooks

### Account Creation

```json Response
{
  "event": "virtualaccount.approved",
  "data": {
    "id": "68a5a7345b2c1d0011dd6345",
    "business": "64fefa1382a85f3eca573e83",
    "isSubAccount": false,
    "currency": "TZS",
    "currencyType": "fiat",
    "status": "approved",
    "accountType": "corporate",
    "accountInformation": {
      "accountNumber": "2150090000289",
      "accountName": "Dar Traders Limited",
      "bankName": "MWANGA HAKIKA BANK"
    },
    "accountOpeningFee": 0,
    "isPermanent": true,
    "virtualAccountType": "main",
    "createdAt": "2026-12-09T08:33:51.728Z",
    "updatedAt": "2026-12-09T08:33:51.728Z"
  }
}
```

### Collection Successful

```json Response
{
  "event": "collection.successful",
  "data": {
    "business": "64fefa1382a85f3eca573e83",
    "virtualAccount": "6892038f2a1b4c0012f403e9",
    "virtualAccountType": "main",
    "sessionId": "I34500",
    "senderAccountName": "Sender Name",
    "senderAccountNumber": "1100000000063",
    "senderBankDetails": {
      "bankName": "CRDB BANK",
      "bankCode": null,
      "swiftCode": null,
      "bic": null
    },
    "sourceCurrency": "TZS",
    "destinationCurrency": "TZS",
    "sourceAmount": 3000,
    "destinationAmount": 3000,
    "description": "Hello World",
    "amountReceived": 2982,
    "fee": 18,
    "customerName": "Customer Name",
    "settlementDestination": "wallet",
    "status": "successful",
    "initiatedAt": "2025-07-02T21:56:02.945Z",
    "createdAt": "2025-07-02T21:56:02.999Z",
    "updatedAt": "2025-07-02T21:56:02.999Z",
    "reference": "48173e2f-2ff9-4a3f-85b4-2e5ed4429e3a",
    "merchantReference": "2456552"
  }
}
```

**Notes:**

- `virtualAccount`: The ID of the receiving virtual account (the `_id` returned when you created it), not the account number.
- `senderBankDetails`: The paying customer’s bank, passed through as their bank sends it.
- `amountReceived`: `sourceAmount` minus `fee`.

📖 **[How to validate webhooks →](https://docs.fincra.com/docs/validating-webhook)**

### 📂 Retrieving the details of a virtual bank account

**GET**

```
{{base_url}}/profile/virtual-accounts/<virtual_account_id>
```

Returns details of a single virtual account.

***

### 📃 Retrieve All Virtual Accounts

**GET**

```
{{base_url}}/profile/virtual-accounts/?currency=TZS
```

Returns all TZS virtual accounts you’ve created.

***

### 💳 Fund Your Virtual Account

Refer to: **[Funding a Virtual Account →](https://docs.fincra.com/docs/funding-a-virtual-account)**