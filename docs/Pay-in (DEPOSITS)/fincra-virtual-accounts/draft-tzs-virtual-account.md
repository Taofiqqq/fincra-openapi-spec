---
title: DRAFT – TZS Virtual Account
hidden: true
metadata:
  robots: noindex
---
<Callout icon="🚧" theme="warn">
  ### DRAFT for review

  Not live. Proposed update to the "TZS Virtual Account" page for KYC on NGN, GHS, KES and TZS virtual accounts.
</Callout>

This guide provides instructions for integrating **static TZS Virtual Accounts** via API. Merchants can create **permanent virtual accounts** to receive TZS payments from customers.

Endpoint: (Allows merchants to create permanent virtual accounts denominated in TZS)

```coffeescript POST
{{base_url}}/profile/virtual-accounts/requests
```
```coffeescript cURL
curl --location 'https://api.fincra.com/profile/virtual-accounts/requests' \
--header 'api-key: <Your API secret key>' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
```
```
```

These Virtual Accounts can receive TZS payments from customers, which are automatically reflected in the merchant’s TZS wallet.

> 📘 Important
>
> * API requests must include the customer's full KYC or KYB and supporting documents. See [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).
> * New individual and business accounts are held for review before they are issued. A customer already verified with Fincra is issued at once.
> * Funds received by a virtual account are settled into the merchant’s TZS wallet.

## 🔐 Authentication

| Type             | Details                                                              |
| ---------------- | -------------------------------------------------------------------- |
| **Header**       | `api-key`                                                            |
| **Content-Type** | `application/json`                                                   |
| **API Keys**     | Available under `My Acc > Acc Settings > API Keys` on your dashboard |

<br />

## 🏦 Supported Bank

| Bank Name     | Bank Code | Notes |
| ------------- | --------- | ----- |
| Ecobank       | ECOCTZTZ  |       |
| Mwanga Hakika | MWCBTZTZ  |       |

Note: The account is issued by one of the banks above once it passes review. As additional bank options become available, the API specification will be updated.

<br />

## Settlement Reference 🕒

| Payment Type | Cut off Time                     | Settlement Time |
| ------------ | -------------------------------- | --------------- |
| TIPS         | N/A                              | Instant         |
| TISS         | 5pm (Subject to initiating bank) | Same day        |
| Mobile Money | N/A                              | Instant         |
|              |                                  |                 |

## Fields for Virtual Account Creation (Corporate & Individual)

TZS has no ID-number field. For the full list of required KYC fields and files, see [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).

### 📁 Individual Virtual Account

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `currency` | Yes | string | Must be `"TZS"` |
| `accountType` | Yes | string | Must be `"individual"` |
| `KYCInformation` | Yes | object | Full KYC: name, email, date of birth, nationality, address and ID document |
| `meansOfId` | Yes | file or URL | Copy of the ID document |
| `utilityBill` or `bankStatement` | Yes, one of them | file or URL | Proof of address |
| `merchantReference` | No | string | Unique reference on your system |

### 📁 Corporate Virtual Account

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `currency` | Yes | string | Must be `"TZS"` |
| `accountType` | Yes | string | Must be `"corporate"` |
| `KYCInformation` | Yes | object | Full KYB: business details, address and at least one beneficial owner |
| `incorporationDocuments`, `registerOfDirectors`, `beneficialOwnershipCertificate` | Yes | file or URL | Business documents |
| `utilityBill` or `bankStatement` | Yes, one of them | file or URL | Business proof of address |
| `merchantReference` | No | string | Unique reference on your system |

<br />

### Request a Virtual Account

```json Individual
{
  "currency": "TZS",
  "accountType": "individual",
  "KYCInformation": {
    "firstName": "Neema",
    "lastName": "Mwakyusa",
    "email": "neema.mwakyusa@example.com",
    "birthDate": "1990-04-10",
    "nationality": "TZ",
    "address": {
      "number": "21",
      "street": "Samora Avenue",
      "city": "Dar es Salaam",
      "state": "Dar es Salaam",
      "zip": "11101",
      "countryOfResidence": "TZ"
    },
    "document": {
      "type": "passport",
      "number": "P1234567",
      "issuedCountryCode": "TZ",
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
  "currency": "TZS",
  "accountType": "corporate",
  "KYCInformation": {
    "businessName": "Dar Logistics Ltd",
    "email": "finance@darlogistics.co.tz",
    "website": "www.darlogistics.co.tz",
    "taxNumber": "123-456-789",
    "businessRegistrationNumber": "154321",
    "businessRegistrationCountry": "TZ",
    "businessCategory": "retail",
    "primaryBusiness": "ecommerce",
    "address": {
      "number": "5",
      "street": "Ohio Street",
      "city": "Dar es Salaam",
      "state": "Dar es Salaam",
      "zip": "11101",
      "countryOfResidence": "TZ"
    },
    "ultimateBeneficialOwners": [
      {
        "firstName": "Juma",
        "lastName": "Mrisho",
        "phoneNumber": "+255712345678",
        "nationality": "TZ",
        "dateOfBirth": "1985-06-02",
        "document": {
          "type": "passport",
          "number": "P7654321",
          "issuedCountryCode": "TZ",
          "issuedBy": "government",
          "issuedDate": "2021-03-01",
          "expirationDate": "2031-03-01"
        },
        "address": {
          "number": "9",
          "street": "Ali Hassan Mwinyi Road",
          "city": "Dar es Salaam",
          "state": "Dar es Salaam",
          "zip": "11101",
          "countryOfResidence": "TZ"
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

If successful, you will receive a JSON snippet with the details of the newly created virtual account

### Sample Response

```json Response
{
    "success": true,
    "message": "A TZS virtual account has been created for you", // we use this communicate info with you 
    "data": {
        "status": "approved",
        "isActive": true,
        "accountNumber": "7*******8",
        "alternateAccountNumbers": [],
        "merchantReference": "merchant-6d78fFj0djhj45678dkkjj0djd0",
        "KYCInformation": {
            "businessName": "OmaTZS"
        },
        "accountInformation": {
            "accountNumber": "0*****8***8",
            "accountName": "OmaTZS",
            "bankName": "Eco BANK"
            "bankCode": "",
            "reference": ""
        },
        "verifiedKYCData": null,
        "note": null,
        "accountOpeningFee": 0,
        "pendingAdditionalInfoCount": 0,
        "isPermanent": true,
        "expiresAt": null,
        "isCheckoutVa": false,
        "isBankTransferVa": false,
        "isSuspended": false,
        "isPoolAccount": false,
        "reason": null,
        "monthlyVolume": null,
        "entityName": null,
        "paymentFlowDescription": null,
        "attachments": [],
        "meansOfId": [],
        "bankStatement": [],
        "utilityBill": [],
        "virtualAccountType": "main",
        "riskRating": null,
        "checklist": null,
        "riskScreening": null,
        "channelKycUpdateStatus": null,
        "channelKycUpdateResponse": null,
        "metadata": null,
      "sourceOfFunds": [],
      "leaseAgreement": [],
        "beneficialOwnershipCertificate": [],
        "articleOfIncorporation": [],
        "incorporationDocuments": [],
        "_id": "6892038f********f0012f403e9",
        "business": "64fef*******3e******83",
        "currency": "TZS",
        "accountType": "corporate",
        "entityType": "main_account",
        "currencyType": "fiat",
        "createdAt": "2025-08-05T13:13:51.728Z",
        "updatedAt": "2025-08-05T13:13:51.728Z"
    }
}




```

Important Notes:\
\_id : This is the unique Identifier for the virtual account that was just created (accountId)\
business : This is your business ID.

If the account is held for review, the response has `status: pending`, `isActive: false` and no account number. You receive `virtualaccount.approved` or `virtualaccount.declined` when the review ends.

```json Pending response
{
  "success": true,
  "message": "Thank you, Your Business. We are now processing your TZS account request",
  "data": {
    "_id": "6ac5997ffc24a19cef57cecd",
    "business": "64b7f1d2e1a4c30012345678",
    "currency": "TZS",
    "accountType": "corporate",
    "status": "pending",
    "isActive": false
  }
}
```

### Receive and validate webhook notification

Listen for webhook events. We will send a notification to your webhook URL that indicates the status of the virtual account creation.

<br />

## Sample Webhook

Account Creation

```json Response
{
"event":"virtualaccount.approved",
"data":{
"id":"68a5a7345*****011dd634568",
"business":"64f**8******f3eca573e83",
"isSubAccount":false,
"currency":"TZS",
"currencyType":"fiat",
"status":"approved",
"accountType":"corporate",
"accountInformation":{
"accountNumber":"0027**1**31",
"accountName":"Testoma Account",
"bankName":"Eco BANK",
"bankCode":""
},
"accountOpeningFee":0,
"isPermanent":true,
"virtualAccountType":"additional",
"createdAt":"2025-08-20T10:48:30.566Z",
"updatedAt":"2025-08-20T10:48:30.566Z"
}

```

Collection Successful

```json Response

{
  "event": "collection.successful",
  "data": {
    "business": "6***********3",
    "virtualAccount": "6******8*****4",
    "virtualAccountType": "main",
    "sessionId": "I34500",
    "senderAccountName": "Sender Name",
    "senderAccountNumber": "110*******63",
    "senderBankDetails": {
      "bankName": "Eco BANK",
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
    "reference": "48173-2ff9-4ref-85b4-2e5ed4429e3",
    "merchantReference": "2456552"
  }
}

```

[Validate Webhooks](https://docs.fincra.com/docs/validating-webhook)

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