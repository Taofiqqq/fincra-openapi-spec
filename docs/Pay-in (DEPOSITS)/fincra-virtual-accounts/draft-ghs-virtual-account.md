---
title: DRAFT – GHS Virtual Account
hidden: true
metadata:
  robots: noindex
---
<Callout icon="🚧" theme="warn">
  ### DRAFT for review

  Not live. Proposed update to the "GHS Virtual Account" page for KYC on NGN, GHS, KES and TZS virtual accounts.
</Callout>

This guide provides instructions for integrating **static GHS (Ghana Cedi) Virtual Accounts** via API. Merchants can create **permanent virtual accounts** to receive GHS payments from customers. Funds do not sit in the virtual account directly — the VA acts as a collection reference mapped to the merchant’s **GHS wallet**.

All that is needed is for the request to be made by calling the [create virtual account endpoint](/reference/create-local-currency-virtual-account)

***

## 📌 Key Points

- **KYC required:** API requests must include the customer's full KYC or KYB and supporting documents. See [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).
- **Issuing:** A business account with a matching Ghana Card is issued at once. Individual accounts, and business accounts without a Ghana Card, are held for review first.
- **Settlement:** Funds are settled into the merchant’s GHS wallet.
- **Authentication:** Uses API keys in the header (not standard Bearer token).

***

## 🔐 Authentication

| Type             | Details                                                              |
| ---------------- | -------------------------------------------------------------------- |
| **Auth Type**    | No Auth                                                              |
| **Header**       | `api-key`                                                            |
| **Content-Type** | `application/json`                                                   |
| **API Keys**     | Available under `My Acc > Acc Settings > API Keys` on your dashboard |

***

## 🏦 Supported Bank

| Bank Name            | GHIPSS Code | Notes                       |
| -------------------- | ----------- | --------------------------- |
| **First Bank&#x20;** | `200100`    | Default issuing institution |

### Note:&#x20;

#### Access to the GHS Virtual Account may be restricted. If you receive an `ACCESS_DENIED` error when attempting to create a GHS Virtual Account, this means the request requires a review or approval.

In this case, please send a request to **[compliance@fincra.com](mailto:compliance@fincra.com)** and copy **[globalpaymentsystems@fincra.com.](mailto:globalpaymentsystems@fincra.com)&#x20;**

The request should include merchant name, email and business ID. Once the review is completed and access is approved, you may proceed with the virtual account creation.

***

## ⚙️ Request Parameters

The tables below show the GHS-specific fields. For the full list of required KYC fields and files, see [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).

### 📁 Individual Virtual Account

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `currency` | Yes | string | Must be `"GHS"` |
| `accountType` | Yes | string | Must be `"individual"` |
| `KYCInformation` | Yes | object | Full KYC: name, email, date of birth, nationality, address and ID document |
| `KYCInformation.ghanaCardNumber` | No | string | Customer's Ghana Card, format `GHA-123456789-0`. Checked against the customer's name |
| `meansOfId` | Yes | file or URL | Copy of the ID document |
| `utilityBill` or `bankStatement` | Yes, one of them | file or URL | Proof of address |
| `phoneNumber` | No | string | Phone in international format (e.g. `+233...`) |
| `merchantReference` | No | string | Unique reference on your system |

### 📁 Corporate Virtual Account

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `currency` | Yes | string | Must be `"GHS"` |
| `accountType` | Yes | string | Must be `"corporate"` |
| `KYCInformation` | Yes | object | Full KYB: business details, address and at least one beneficial owner |
| `KYCInformation.ghanaCardNumber` | No | string | A director's Ghana Card, format `GHA-123456789-0`. With a match, the account is issued at once |
| `KYCInformation.ghanaCardName` | With `ghanaCardNumber` | string | The name on the Ghana Card |
| `incorporationDocuments`, `registerOfDirectors`, `beneficialOwnershipCertificate` | Yes | file or URL | Business documents |
| `utilityBill` or `bankStatement` | Yes, one of them | file or URL | Business proof of address |
| `phoneNumber` | No | string | Phone in international format |
| `merchantReference` | No | string | Unique reference on your system |

***

## 🗂️ Sample Requests

Field details are on [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).

```json Individual
{
  "currency": "GHS",
  "accountType": "individual",
  "KYCInformation": {
    "firstName": "Kwame",
    "lastName": "Mensah",
    "email": "kwame.mensah@example.com",
    "birthDate": "1990-04-10",
    "nationality": "GH",
    "ghanaCardNumber": "GHA-123456789-0",
    "address": {
      "number": "12",
      "street": "Independence Avenue",
      "city": "Accra",
      "state": "Greater Accra",
      "zip": "00233",
      "countryOfResidence": "GH"
    },
    "document": {
      "type": "passport",
      "number": "P1234567",
      "issuedCountryCode": "GH",
      "issuedBy": "government",
      "issuedDate": "2022-04-13",
      "expirationDate": "2032-04-13"
    }
  },
  "meansOfId": [
    "https://your-storage.example.com/passport.pdf"
  ],
  "utilityBill": "https://your-storage.example.com/utility-bill.pdf",
  "merchantReference": "ref-001"
}
```
```json Corporate
{
  "currency": "GHS",
  "accountType": "corporate",
  "KYCInformation": {
    "businessName": "Accra Trading Ltd",
    "email": "finance@accratrading.com",
    "website": "www.accratrading.com",
    "taxNumber": "C0001234567",
    "businessRegistrationNumber": "CS123456789",
    "businessRegistrationCountry": "GH",
    "businessCategory": "financial_services",
    "primaryBusiness": "finance",
    "ghanaCardNumber": "GHA-987654321-0",
    "ghanaCardName": "Ama Owusu",
    "address": {
      "number": "10",
      "street": "Ring Road Central",
      "city": "Accra",
      "state": "Greater Accra",
      "zip": "00233",
      "countryOfResidence": "GH"
    },
    "ultimateBeneficialOwners": [
      {
        "firstName": "Ama",
        "lastName": "Owusu",
        "phoneNumber": "+233201234567",
        "nationality": "GH",
        "dateOfBirth": "1985-06-02",
        "document": {
          "type": "passport",
          "number": "P7654321",
          "issuedCountryCode": "GH",
          "issuedBy": "government",
          "issuedDate": "2021-03-01",
          "expirationDate": "2031-03-01"
        },
        "address": {
          "number": "4",
          "street": "Cantonments Road",
          "city": "Accra",
          "state": "Greater Accra",
          "zip": "00233",
          "countryOfResidence": "GH"
        },
        "meansOfId": "https://your-storage.example.com/owner-passport.pdf",
        "utilityBill": "https://your-storage.example.com/owner-utility.pdf"
      }
    ]
  },
  "incorporationDocuments": "https://your-storage.example.com/incorporation.pdf",
  "registerOfDirectors": "https://your-storage.example.com/directors.pdf",
  "beneficialOwnershipCertificate": "https://your-storage.example.com/ownership.pdf",
  "bankStatement": "https://your-storage.example.com/statement.pdf",
  "merchantReference": "ref-002"
}
```

***

## 📥 Sample Response

```json
{
  "success": true,
  "message": "A GHS virtual account has been created for you",
  "data": {
    "status": "approved",
    "isActive": true,
    "accountNumber": "7003000100286",
    "merchantReference": "merchant-8j9j00",
    "KYCInformation": {
      "businessName": "Oma's Empire",
      "email": "email@gmail.com"
    },
    "accountInformation": {
      "accountNumber": "7003000100286",
      "accountName": "Oma's Empire",
      "reference": "2bd48a28-0199-4de8-bac0-ae998efaad9e",
      "bankName": "First Bank"
    },
    "_id": "6865acbe26869a007121d7f5b",
    "business": "64493f61864cdb7aab9bb4576",
    "currency": "GHS",
    "accountType": "corporate",
    "entityType": "main_account",
    "currencyType": "fiat",
    "createdAt": "2025-07-02T22:03:42.724Z",
    "updatedAt": "2025-07-02T22:03:42.724Z"
  }
}
```

**Notes:**

- `_id`: Unique virtual account ID.
- `business`: Your Business ID.

***

If the account is held for review, the response has `status: pending`, `isActive: false` and no account number. You receive a [virtual account webhook](https://docs.fincra.com/docs/virtual-account-webhook) when the review ends.

```json Pending response
{
  "success": true,
  "message": "Thank you, Your Business. We are now processing your GHS account request",
  "data": {
    "_id": "6ac5997ffc24a19cef57cecd",
    "business": "64b7f1d2e1a4c30012345678",
    "currency": "GHS",
    "accountType": "individual",
    "status": "pending",
    "isActive": false
  }
}
```

***

## 📡 Webhook Notifications

When an account is issued, held for manual review, declined or closed after review, you receive `virtualaccount.approved`, `virtualaccount.inReview`, `virtualaccount.declined` or `virtualaccount.closed`. See [Virtual Account Webhook](https://docs.fincra.com/docs/virtual-account-webhook).

You’ll receive a webhook event for every collection received.

### ✅ Sample Webhook

```json
{
  "event": "collection.successful",
  "data": {
    "business": "64493f61864cdb7aab9bb457",
    "virtualAccount": "6865acbe26869a007121d7f5",
    "virtualAccountType": "main",
    "sessionId": "000004261102094006000000123456",
    "senderAccountName": "Sender Name",
    "senderAccountNumber": "1100000000063",
    "senderBankName": null,
    "senderBankDetails": {
      "bankName": null,
      "bankCode": null,
      "swiftCode": null,
      "bic": null
    },
    "recipientAccountName": "Oma's Empire",
    "recipientAccountNumber": "9980000000",
    "recipientBankName": "UBA",
    "sourceCurrency": "GHS",
    "destinationCurrency": "GHS",
    "sourceAmount": 3000,
    "destinationAmount": 3000,
    "description": "Hello World",
    "amountReceived": 2970,
    "fee": 30,
    "customerName": "Sender Name",
    "settlementDestination": "wallet",
    "status": "successful",
    "initiatedAt": "2025-07-02T21:56:02.000Z",
    "createdAt": "2025-07-02T21:56:02.000Z",
    "updatedAt": "2025-07-02T21:56:02.000Z",
    "reference": "48173e2f-2ff9-4a3f-85b4-2e5ed4429e3a",
    "merchantReference": "2456552"
  }
}
```

**Notes:**

- `virtualAccount`: The ID of the receiving virtual account (the `_id` returned when you created it), not the account number.
- `recipientAccountNumber`: The receiving virtual account number.
- `recipientAccountName`: The receiving virtual account name.
- `recipientBankName`: The bank that issued the receiving virtual account, for example `UBA`.
- `senderAccountNumber`, `senderBankDetails`: Passed through as the issuing bank sends them. Values the bank does not provide are `null`.
- `amountReceived`: `sourceAmount` minus `fee`.

📖 **[How to validate webhooks →](https://docs.fincra.com/docs/validating-webhook)**

***

## 📂 Retrieve Virtual Account Details

**GET**

```
{{base_url}}/profile/virtual-accounts/<virtual_account_id>
```

Returns details of a single virtual account.

***

## 📃 Retrieve All Virtual Accounts

**GET**

```
{{base_url}}/profile/virtual-accounts/?currency=GHS
```

Returns all GHS virtual accounts you’ve created.

***

## 💳 Fund Your Virtual Account

Refer to: **[Funding a Virtual Account →](https://docs.fincra.com/docs/funding-a-virtual-account)**

<br />

<Callout icon="📌" theme="default">
  ### For updates on changes to the Virtual Account endpoint, watch your email.
</Callout>