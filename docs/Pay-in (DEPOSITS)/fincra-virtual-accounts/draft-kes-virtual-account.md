---
title: DRAFT – KES Virtual Account
hidden: true
metadata:
  robots: noindex
---
<Callout icon="🚧" theme="warn">
  ### DRAFT for review

  Not live. Proposed update to the "KES Virtual Account" page for KYC on NGN, GHS, KES and TZS virtual accounts.
</Callout>

This guide explains how to integrate static **KES (Kenyan Shilling) Virtual Accounts** via API. These allow businesses to receive KES payments, settled automatically into the merchant's wallet.

***

## ⚠️ Important Setup Notice

- KES VA setup requires **manual onboarding** of your main account by Fincra.
- Once approved, you can create **sub-accounts** via the API.
- Sub-account requests via the API must include the customer's full KYC or KYB and supporting documents, and are held for review before they are issued. See [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).
- Onboarding typically takes up to **120 hours** (based on document completeness).
- Collections above KES 999,999 may trigger Request For Information (RFI).  An invoice issued on the business's official letterhead validating the underlying transaction.

***

## 🔐 Authentication

| Field        | Value              |
| ------------ | ------------------ |
| Auth Type    | No Auth            |
| Header       | `api-key`          |
| Content-Type | `application/json` |

Your API keys are available on the dashboard under `My Acc > Acc Settings > API Keys`.

***

## 🏦 Supported Bank

| Bank Name   | Notes                   |
| ----------- | ----------------------- |
| Choice Bank | Default issuing partner |

> As more banks are supported, this guide will be updated.

***

## 🔤 Basic Information Required

### For Sole Proprietorship:

- Business Name
- Full Name (Proprietor)
- Date of Birth (DD/MM/YYYY)
- Gender
- Business Industry
- Business Address
- Next of Kin Full Name & Phone (with country code)
- Relationship to Next of Kin

### For LLCs or Partnerships:

- Business Name
- Operating Mode (e.g. any two to sign)
- Business Industry
- Business Address

***

## 📄 Required KYB Documents

<Callout icon="⚠️" theme="warn">
  ### Submit documents in **PDF or JPEG** format.  All documents submitted by foreign entities must be notarized
</Callout>

### Limited Liability Company

| Document                           | Required    |
| ---------------------------------- | ----------- |
| Certificate of Incorporation       | ✅           |
| Ownership Document (CR12)          | ✅           |
| Memorandum of Association          | ✅           |
| Company Application (CR1)          | ✅           |
| Director Address Declaration (CR8) | ✅           |
| Company/Director Tax ID (KRA PIN)  | ✅           |
| Director ID/Passport               | ✅           |
| Signed Board Resolution            | ✅           |
| UBO Declaration (if applicable)    | ✅           |
| Business Permit                    | 🟡 Optional |
| Other Compliance Docs              | 🟡 Optional |

### Sole Proprietorship

| Document                   | Required    |
| -------------------------- | ----------- |
| ID Document (Front & Back) | ✅           |
| Selfie                     | ✅           |
| KRA PIN/Tax ID             | ✅           |
| Business Certificate       | ✅           |
| Supporting Docs            | 🟡 Optional |

***

## 📝 Submit Onboarding Request

Send your onboarding request to: `kes.varequests@fincra.com`

Include:

- **Subject:** `<Your Business Name> - Request for KES VA`
- **Body:** Basic information listed above
- **Attachments:** Required KYB documents

***

## 🧾 Naming Convention

- Your **main VA name** is your business name.
- **Sub-accounts** are labeled as: `BusinessName_SubAccountName`

***

## 🔄 Creating Sub Virtual Accounts via API

```coffeescript POST
{{base_url}}/profile/virtual-accounts/requests
```
```coffeescript cURL
curl --location 'https://api.fincra.com/profile/virtual-accounts/requests' \
--header 'api-key: <Your API secret key>' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
```

### Request Parameters

KES has no ID-number field. For the full list of required KYC fields and files, see [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).

#### Individual Account

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| currency | Yes | string | Must be `"KES"` |
| accountType | Yes | string | Must be `"individual"` |
| KYCInformation | Yes | object | Full KYC: name, email, date of birth, nationality, address and ID document |
| meansOfId | Yes | file or URL | Copy of the ID document |
| utilityBill or bankStatement | Yes, one of them | file or URL | Proof of address |
| phoneNumber | No | string | In international format |
| merchantReference | No | string | Your internal reference |
| metadata | No | object | Your own data, returned on `virtualaccount.approved` |

#### Corporate Account

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| currency | Yes | string | Must be `"KES"` |
| accountType | Yes | string | Must be `"corporate"` |
| KYCInformation | Yes | object | Full KYB: business details, address and at least one beneficial owner |
| KYCInformation.primaryBusiness | Yes | string | The business's main activity. See [enum values](https://docs.fincra.com/docs/enum-values-for-fcy-virtual-account#virtualaccountprimarybusiness) |
| KYCInformation.businessRegistrationCountry | Yes | string | Country of registration (ISO 3166-1 alpha-2) |
| KYCInformation.incorporationCountryCode | Yes | string | Country of incorporation (ISO 3166-1 alpha-2). KES only |
| incorporationDocuments, registerOfDirectors, beneficialOwnershipCertificate | Yes | file or URL | Business documents |
| utilityBill or bankStatement | Yes, one of them | file or URL | Business proof of address |
| phoneNumber | No | string | In international format |
| merchantReference | No | string | Your internal reference |

### Sample Requests

```json Individual
{
  "currency": "KES",
  "accountType": "individual",
  "KYCInformation": {
    "firstName": "Wanjiku",
    "lastName": "Kamau",
    "email": "wanjiku.kamau@example.com",
    "birthDate": "1990-04-10",
    "nationality": "KE",
    "address": {
      "number": "15",
      "street": "Moi Avenue",
      "city": "Nairobi",
      "state": "Nairobi",
      "zip": "00100",
      "countryOfResidence": "KE"
    },
    "document": {
      "type": "passport",
      "number": "P1234567",
      "issuedCountryCode": "KE",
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
  "currency": "KES",
  "accountType": "corporate",
  "KYCInformation": {
    "businessName": "Nairobi Traders Ltd",
    "email": "finance@nairobitraders.co.ke",
    "website": "www.nairobitraders.co.ke",
    "taxNumber": "P051234567A",
    "businessRegistrationNumber": "PVT-AB1234CD",
    "businessRegistrationCountry": "KE",
    "businessCategory": "retail",
    "primaryBusiness": "ecommerce",
    "incorporationCountryCode": "KE",
    "address": {
      "number": "8",
      "street": "Kenyatta Avenue",
      "city": "Nairobi",
      "state": "Nairobi",
      "zip": "00100",
      "countryOfResidence": "KE"
    },
    "ultimateBeneficialOwners": [
      {
        "firstName": "Otieno",
        "lastName": "Ouma",
        "phoneNumber": "+254712345678",
        "nationality": "KE",
        "dateOfBirth": "1985-06-02",
        "document": {
          "type": "passport",
          "number": "P7654321",
          "issuedCountryCode": "KE",
          "issuedBy": "government",
          "issuedDate": "2021-03-01",
          "expirationDate": "2031-03-01"
        },
        "address": {
          "number": "3",
          "street": "Ngong Road",
          "city": "Nairobi",
          "state": "Nairobi",
          "zip": "00100",
          "countryOfResidence": "KE"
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

### Sample Response

```json
{
    "success": true,
    "message": "A KES virtual account has been created for you",
    "data": {
        "status": "approved",
        "isActive": true,
        "accountNumber": "46****00029**0",
        "alternateAccountNumbers": [],
        "merchantReference": "merchant-6d7jj0djdf0",
        "KYCInformation": {
            "businessName": "Testoma",
            "primaryBusiness": "accounting",
            "businessRegistrationCountry": "NG",
            "incorporationCountryCode": "NG"
        },
        "accountInformation": {
            "accountNumber": "46****00029**0",
            "accountName": "Sample Business Ltd_Testoma",
            "reference": "AAI15567876545612",
            "bankName": "choice"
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
        "virtualAccountType": "additional",
        "riskRating": null,
        "checklist": null,
        "riskScreening": null,
        "channelKycUpdateStatus": null,
        "channelKycUpdateResponse": null,
        "metadata": null,
        "isWatchlisted": false,
        "sourceOfFunds": [],
        "leaseAgreement": [],
        "beneficialOwnershipCertificate": [],
        "articleOfIncorporation": [],
        "incorporationDocuments": [],
        "_id": "68a78******124ef4b1",
        "business": "644******4576",
        "currency": "KES",
        "accountType": "corporate",
        "entityType": "main_account",
        "currencyType": "fiat",
        "createdAt": "2025-08-11T21:05:41.430Z",
        "updatedAt": "2025-08-11T21:05:41.430Z"
    }
}
```

<Callout icon="ℹ️" theme="info">
  ### Any `businessName` in your request is appended to your onboarded name.

  - Main: `Fincra Technologies Limited`
  - Sub: `Merchant 1`
  - Final: `Fincra Technologies Limited_Merchant 1`
</Callout>

***

New sub-account requests are held for review first: the response has `status: pending`, `isActive: false` and no account number. You receive `virtualaccount.approved` or `virtualaccount.declined` when the review ends. A request is rejected if your KES main account has not been set up yet.

```json Pending response
{
  "success": true,
  "message": "Thank you, Your Business. We are now processing your KES account request",
  "data": {
    "_id": "6ac5997ffc24a19cef57cecd",
    "business": "64b7f1d2e1a4c30012345678",
    "currency": "KES",
    "accountType": "individual",
    "status": "pending",
    "isActive": false
  }
}
```

***

## 📡 Webhook Notification (Sample)

```json
{
  "event": "collection.successful",
  "data": {
    "virtualAccountType": "additional",
    "senderAccountName": "Sender Name",
    "amountReceived": 5580,
    "amountExpected": 6000,
    "varianceType": "underpayment",
    "fee": 420,
    "message": "INCORRECT_AMOUNT",
    "status": "successful",
    "reference": "48173-2ff9-4ref-85b4-2e5ed4429e3"
  }
}
```

🔗 [How to Validate Webhooks](https://docs.fincra.com/docs/validating-webhook)

***

## 📥 Retrieve Account Info

**GET** `{{base_url}}/profile/virtual-accounts/<virtual_account_id>`

Returns full account details for a specific virtual account.

***

## 📃 List All Virtual Accounts

**GET** `{{base_url}}/profile/virtual-accounts/?currency=KES`

Returns a list of all your created KES virtual accounts.

***

## 💳 Funding Virtual Accounts

Refer to: [Funding a Virtual Account →](https://docs.fincra.com/docs/funding-a-virtual-account)