---
title: KYC for Local Currency Virtual Accounts
hidden: true
metadata:
  robots: noindex
---
When you request a permanent **NGN, GHS, KES or TZS** virtual account through the API, you must send your customer's full KYC (for an individual) or KYB (for a business), with supporting documents.

This page lists what to send, what happens after you send it, and the webhooks you will receive. Each currency page links here for the full field list.

<Callout icon="📘" theme="info">
  ### Who this applies to

  - Requests made with your API key to `POST /profile/virtual-accounts/requests`.
  - Permanent accounts in NGN, GHS, KES and TZS only.
  - Requests made from the Merchant Portal do not change.
  - Temporary virtual accounts, checkout accounts and other currencies (USD, EUR, GBP, CAD and others) do not change.
</Callout>

***

## What happens after you send a request

Your request is checked first. If a required field or file is missing, you get a validation error and nothing is created.

If the request is valid, the account is either **issued at once** or **held for review**.

| Customer | Issued at once when | Otherwise |
| --- | --- | --- |
| Individual | This customer's documents have already passed verification with Fincra, with the same ID document, and it has not expired | Held while we verify the documents |
| Business | A BVN (NGN) or Ghana Card number (GHS) is sent and matches the business, or this business has already passed review with Fincra | Held for manual review by our Compliance team |

- **Issued at once:** the response has `status: approved`, an account number, and you receive a `virtualaccount.approved` webhook.
- **Held:** the response has `status: pending`, `isActive: false` and no account number. No webhook is sent at this point. You receive a webhook when the review ends.
- A business account issued at once is still reviewed by Compliance afterwards. If the review fails, the account is closed and you receive `virtualaccount.closed`.
- TZS and KES have no ID-number check, so a new business is always held for review.
- An individual is always held for document verification on their first request, even when a BVN or Ghana Card number is sent. The BVN or Ghana Card is still checked, and a name mismatch is rejected.

### Sample response (held)

```json
{
  "success": true,
  "message": "Thank you, Your Business. We are now processing your GHS account request",
  "data": {
    "_id": "6ac5997ffc24a19cef57cecd",
    "business": "64b7f1d2e1a4c30012345678",
    "currency": "GHS",
    "accountType": "individual",
    "status": "pending",
    "isActive": false,
    "merchantReference": "ref-001"
  }
}
```

Save the `_id`. Webhooks for a held account carry it as `data.id`, and `merchantReference` is only included on `virtualaccount.approved`.

### How a held account ends

| Outcome | Webhook | What it means |
| --- | --- | --- |
| Verified | `virtualaccount.approved` | The account is issued. The webhook carries the account number |
| Needs a closer look | `virtualaccount.inReview` | Verification moved to manual review. Wait for the final result |
| Not verified | `virtualaccount.declined` | `reason` explains why. See [Virtual Account Errors](https://docs.fincra.com/docs/virtual-error-codes) |

If you request more accounts for the same customer while their verification is still running, those accounts wait for the same result and are approved or declined together.

***

## Individual

### KYCInformation

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `firstName` | Yes | string | Customer's first name |
| `lastName` | Yes | string | Customer's last name |
| `email` | Yes | string | Customer's email |
| `birthDate` | Yes | string | `YYYY-MM-DD`. The customer must be 18 or older |
| `nationality` | Yes | string | 2-letter country code (ISO 3166-1 alpha-2), e.g. `NG` |
| `address` | Yes | object | See [Address](#address) |
| `document` | Yes | object | See [ID document](#id-document) |
| `bvn` | NGN only | string | 11 digits. Required for NGN unless your business is on BVN bypass |
| `ghanaCardNumber` | No (GHS) | string | Format `GHA-123456789-0` |

### Files

| Field | Required | Description |
| --- | --- | --- |
| `meansOfId` | Yes | A copy of the ID in `document`. One file for a passport. Two files (front and back) for any other ID type |
| `utilityBill` | One of these two | Proof of address |
| `bankStatement` | One of these two | Proof of address |

### Sample request (individual)

```json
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
      "number": "G1234567",
      "issuedCountryCode": "GH",
      "issuedBy": "government",
      "issuedDate": "2022-04-13",
      "expirationDate": "2032-04-13"
    }
  },
  "meansOfId": ["https://your-storage.example.com/passport.pdf"],
  "utilityBill": "https://your-storage.example.com/utility-bill.pdf",
  "merchantReference": "ref-001"
}
```

***

## Business

### KYCInformation

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `businessName` | Yes | string | Registered business name |
| `email` | Yes | string | Business email |
| `website` | Yes | string | Business website, e.g. `www.example.com` |
| `taxNumber` | Yes | string | Tax identification number |
| `businessRegistrationNumber` | Yes | string | Registration number, e.g. RC number |
| `businessRegistrationCountry` | Yes | string | 2-letter country code |
| `businessCategory` | Yes | string | See [Enum Values](https://docs.fincra.com/docs/enum-values-for-fcy-virtual-account) |
| `primaryBusiness` | Yes | string | See [Enum Values](https://docs.fincra.com/docs/enum-values-for-fcy-virtual-account) |
| `address` | Yes | object | Business address. See [Address](#address) |
| `ultimateBeneficialOwners` | Yes | array | At least one owner. See [Beneficial owners](#beneficial-owners) |
| `incorporationCountryCode` | KES only | string | 2-letter country code |
| `bvn` | NGN only | string | A director's or shareholder's BVN. Required for NGN unless your business is on BVN bypass |
| `bvnName` | With `bvn` | string | The name on the BVN |
| `ghanaCardNumber` | No (GHS) | string | A director's Ghana Card, format `GHA-123456789-0` |
| `ghanaCardName` | With `ghanaCardNumber` | string | The name on the Ghana Card |

### Beneficial owners

Each item in `ultimateBeneficialOwners`:

| Field | Required | Description |
| --- | --- | --- |
| `firstName`, `lastName` | Yes | Owner's name. `middleName` is optional |
| `phoneNumber` | Yes | Valid for the owner's country of residence |
| `nationality` | Yes | 2-letter country code |
| `dateOfBirth` | Yes | `YYYY-MM-DD`. The owner must be 18 or older |
| `document` | Yes | Passport only. See [ID document](#id-document) |
| `address` | Yes | See [Address](#address) |
| `meansOfId` | Yes | A copy of the passport |
| `utilityBill` or `bankStatement` | One of these two | Owner's proof of address |

### Files

| Field | Required | Description |
| --- | --- | --- |
| `incorporationDocuments` | Yes | One file, or an array of files |
| `registerOfDirectors` | Yes | Register or list of directors |
| `beneficialOwnershipCertificate` | Yes | Proof of who owns the business |
| `utilityBill` or `bankStatement` | One of these two | Business proof of address |

### Sample request (business)

```json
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
          "number": "G7654321",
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

## Shared objects

### Address

| Field | Required | Description |
| --- | --- | --- |
| `number` | Yes | House or building number |
| `street` | Yes | Street |
| `city` | Yes | City |
| `state` | Yes | State or region |
| `zip` | Yes | Postal code |
| `countryOfResidence` | Yes | 2-letter country code |

### ID document

| Field | Required | Description |
| --- | --- | --- |
| `type` | Yes | `passport`, `driverLicense`, `idCard` or `nationalId`. Beneficial owners: `passport` only |
| `number` | Yes | Document number |
| `issuedCountryCode` | Yes | 2-letter country code |
| `issuedBy` | Yes | Issuing body, e.g. `government` |
| `issuedDate` | Passport and driver's licence | `YYYY-MM-DD`, not in the future |
| `expirationDate` | Passport and driver's licence | `YYYY-MM-DD`, not in the past |

***

## Sending files

Every file field accepts either:

- **A URL** ending in `.pdf`, `.jpg`, `.jpeg` or `.png`. We copy the file from the URL.
- **A file upload** in a `multipart/form-data` request. PDF, JPEG or PNG, up to 5 MB.

You can also upload files first, then pass the returned `fileUrl` values in your request.

```coffeescript POST
{{base_url}}/profile/virtual-accounts/documents/upload
```

- Send 1 to 15 files per call, each base64-encoded.
- PDF, JPEG or PNG, up to 2 MB each.
- `id` is your own label for the file, returned unchanged so you can match results.

```json Request
{
  "files": [
    {
      "id": "passport-front",
      "name": "passport.pdf",
      "source": { "type": "base64", "value": "<base64 file content>" }
    }
  ]
}
```
```json Response
{
  "success": true,
  "message": "Virtual account documents uploaded successfully",
  "data": {
    "results": [
      {
        "id": "passport-front",
        "name": "passport.pdf",
        "fileUrl": "https://..."
      }
    ]
  }
}
```

***

## Related

- [Virtual Account Webhook](https://docs.fincra.com/docs/virtual-account-webhook)
- [Virtual Account Errors](https://docs.fincra.com/docs/virtual-error-codes)
- [Request a permanent virtual account (API reference)](https://docs.fincra.com/reference/request-permanent-virtual-account)
