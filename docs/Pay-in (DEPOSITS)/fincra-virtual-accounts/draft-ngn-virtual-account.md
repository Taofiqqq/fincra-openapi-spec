---
title: DRAFT – NGN Virtual Account
hidden: true
metadata:
  robots: noindex
---
<Callout icon="🚧" theme="warn">
  ### DRAFT for review

  Not live. Proposed update to the "NGN Virtual Account" page for KYC on NGN, GHS, KES and TZS virtual accounts.
</Callout>

In this section, we will go over the steps required to set up and maintain an NGN permanent virtual account. We would like to start by explaining how permanent virtual accounts can be created on Fincra.

- By using the merchant account: All that is needed is for the request to be made by calling the [create virtual account endpoint](/reference/create-local-currency-virtual-account)

<Callout icon="📘" theme="info">
  ### Important

  - API requests must include the customer's full KYC or KYB and supporting documents. See [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).
  - A BVN is required unless your business is on BVN bypass.
  - Individual accounts are held while we verify the documents, unless the customer has already been verified with Fincra.
  - Business accounts with a matching BVN are issued at once. Without one, they are held for manual review.
  - Funds received by a virtual account settle in the balances of the merchant.
</Callout>

## Supported Banks

Listed below are the banks that are supported in the creation of NGN permanent virtual accounts. This value is what you pass in under the "`channel`" field when making a virtual account request.

| **S/N** | **Bank**              | **Value**  | **Enabled** |
| ------- | --------------------- | ---------- | :---------- |
| 1       | Bold MFB              | bold       | no          |
| 2       | Globus Bank           | globus     | yes         |
| 3       | Wema Bank             | wema       | yes         |
| 4       | Providus Bank         | providus   | no          |
| 5       | Guaranty Trust Bank   | habari     | yes         |
| 6       | Sterling Bank         | sterling   | yes         |
| 7       | Moniepoint MFB        | moniepoint | yes         |
| 8       | United Bank of Africa | uba        | yes         |
| 9       | Opay                  | opay       | yes         |

## API Guide

### 1 - Get customer details

To create a virtual account, you'll need to pass the customer's KYC and supporting documents. The table below shows the NGN-specific fields. For the full list of required KYC fields and files, see [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts).

| Field | Mandatory | Type | Description |
| --- | --- | --- | --- |
| currency | Yes | string | `NGN` |
| accountType | Yes | string | `individual` or `corporate` |
| channel | No | string | The issuing bank. See Supported Banks above |
| KYCInformation | Yes | object | Full KYC (individual) or KYB (corporate). See [KYC for Local Currency Virtual Accounts](https://docs.fincra.com/docs/kyc-local-currency-virtual-accounts) |
| KYCInformation.bvn | Yes, unless on BVN bypass | string | Bank verification number. For a corporate account, the BVN of a director or shareholder on the CAC record |
| KYCInformation.bvnName | Corporate, with `bvn` | string | The name on the BVN |
| meansOfId, utilityBill or bankStatement | Individual | file or URL | Supporting documents |
| incorporationDocuments, registerOfDirectors, beneficialOwnershipCertificate, utilityBill or bankStatement | Corporate | file or URL | Supporting documents |
| merchantReference | No | string | A unique ID/reference of the virtual account on your system |

<br />

### 2 - Request a virtual account

Make an API request to the [create virtual account endpoint](create-permanent-ngn-virtual-account)

Endpoint:

```coffeescript POST
{{base_url}}/profile/virtual-accounts/requests
```
```coffeescript cURL
curl --location 'https://api.fincra.com/profile/virtual-accounts/requests' \
--header 'api-key: <Your API secret key>' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
```

Payload:

```json Individual
{
  "currency": "NGN",
  "accountType": "individual",
  "KYCInformation": {
    "firstName": "John",
    "lastName": "Doe",
    "email": "customer@theiremail.com",
    "birthDate": "1990-04-10",
    "nationality": "NG",
    "bvn": "12345678901",
    "address": {
      "number": "2",
      "street": "123 Financial Drive",
      "city": "Ikeja",
      "state": "Lagos",
      "zip": "100001",
      "countryOfResidence": "NG"
    },
    "document": {
      "type": "passport",
      "number": "A00123456",
      "issuedCountryCode": "NG",
      "issuedBy": "government",
      "issuedDate": "2022-04-13",
      "expirationDate": "2032-04-13"
    }
  },
  "meansOfId": [
    "https://your-storage.example.com/passport.pdf"
  ],
  "utilityBill": "https://your-storage.example.com/utility-bill.pdf",
  "channel": "globus",
  "merchantReference": "ref-001"
}
```
```json Corporate
{
  "currency": "NGN",
  "accountType": "corporate",
  "KYCInformation": {
    "businessName": "Jane Ventures Ltd",
    "email": "finance@janeventures.com",
    "website": "www.janeventures.com",
    "taxNumber": "12345678-0001",
    "businessRegistrationNumber": "RC123456",
    "businessRegistrationCountry": "NG",
    "businessCategory": "retail",
    "primaryBusiness": "ecommerce",
    "bvn": "90909090909",
    "bvnName": "Jane Foster",
    "address": {
      "number": "10",
      "street": "Adeola Odeku Street",
      "city": "Lagos",
      "state": "Lagos",
      "zip": "101241",
      "countryOfResidence": "NG"
    },
    "ultimateBeneficialOwners": [
      {
        "firstName": "Jane",
        "lastName": "Foster",
        "phoneNumber": "+2348031234567",
        "nationality": "NG",
        "dateOfBirth": "1985-06-02",
        "document": {
          "type": "passport",
          "number": "B0081800",
          "issuedCountryCode": "NG",
          "issuedBy": "government",
          "issuedDate": "2021-03-01",
          "expirationDate": "2031-03-01"
        },
        "address": {
          "number": "2",
          "street": "Ilupeju Central Court",
          "city": "Lagos",
          "state": "Lagos",
          "zip": "100252",
          "countryOfResidence": "NG"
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

**Please note that the BVN provided for a corporate account request must match the details of any of the directors or shareholders on the CAC record for the corporate entity**

<br />

If successful, you will receive a JSON snippet with the details of the newly created virtual account:

```json Response
{
    "success": true,
    "message": "We use this to communicate information to you.",
    "data": {
        "status": "approved",
        "isActive": true,
        "accountNumber": "3992219528",
        "merchantReference": null,
        "KYCInformation": {
            "firstName": "John",
            "lastName": "Doe",
            "email": "customer@theiremail.com"
        },
        "accountInformation": {
            "accountNumber": "3992219528",
            "accountName": "Customer's full name",
            "bankName": "GLOBUS BANK",
            "bankCode": "103"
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
        "_id": "************************",
        "business": "*******************",
        "currency": "NGN",
        "accountType": "individual",
        "entityType": "main_account",
        "currencyType": "fiat",
        "createdAt": "@timestamp",
        "updatedAt": "@timestamp"
    }
}
```

Important Notes:

- \_id : This is the unique Identifier for the virtual account that was just created.
- business : This is your business ID.
- entityType : This states that the virtual account belongs to you

If the account is held for review, the response has `status: pending`, `isActive: false` and no account number. You will receive `virtualaccount.approved` or `virtualaccount.declined` when the review ends.

```json Pending response
{
  "success": true,
  "message": "Thank you, Your Business. We are now processing your NGN account request",
  "data": {
    "_id": "6ac5997ffc24a19cef57cecd",
    "business": "64b7f1d2e1a4c30012345678",
    "currency": "NGN",
    "accountType": "individual",
    "status": "pending",
    "isActive": false
  }
}
```

### 3 - Receive and validate webhook notification

You receive `virtualaccount.approved` when the account is issued, `virtualaccount.inReview` if verification moves to manual review, and `virtualaccount.declined` if it fails. See [Virtual Account Webhook](https://docs.fincra.com/docs/virtual-account-webhook).

Listen for webhook events. We will send a notification to your webhook URL that indicates the status of the virtual account creation. Read our guide on securing and [validating the webhook](/docs/validating-webhook) notification on your end.

Webhook Response:

```json Response
{
  "event": "virtualaccount.approved",
  "data": {
    "id": "************************",
    "business": "******************",
    "isSubAccount": false,
    "currency": "NGN",
    "currencyType": "fiat",
    "status": "approved",
    "email": "customer@theiremail.com",
    "accountType": "individual",
    "accountInformation": {
      "accountNumber": "3992219528",
      "accountName": "Customer's full name",
      "bankName": "GLOBUS BANK",
      "bankCode": "103"
    },
    "accountOpeningFee": 0,
    "isPermanent": true,
    "virtualAccountType": "additional",
    "createdAt": "@timestamp",
    "updatedAt": "@timestamp"
  }
}
```

Important Notes:

- id : This is the unique Identifier for the virtual account that was just created.

### 4 - Retrieving the details of a virtual bank account

The details of a Virtual Bank Account can be retrieved at any time after creating the account. To do this, you will need to make an API request to the [Virtual Bank Account Query API](fetch-ngn-virtual-account-by-id).

Endpoint:

```coffeescript GET
{{base_url}}/profile/virtual-accounts/<virtual account id>
```
```coffeescript cURL
curl --location 'https://api.fincra.com/profile/virtual-accounts/{{virtual_account_id}}' \
--header 'accept: application/json' \
--header 'api-key: <Your API secret key>'
```

If successful, you will receive a JSON snippet with the details of the virtual account.

```json Response
{
    "success": true,
    "message": "Virtual account fetched successfully",
    "data": {
        "status": "approved",
        "isActive": true,
        "accountNumber": "3992219528",
        "merchantReference": null,
        "KYCInformation": {
            "firstName": "John",
            "lastName": "Doe",
            "email": "customer@theiremail.com"
        },
        "accountInformation": {
            "accountNumber": "3992219528",
            "accountName": "Customer full name",
            "bankName": "GLOBUS BANK",
            "bankCode": "103"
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
        "_id": "***********************",
        "business": {
            "name": "Fincra DevRel",
            "email": "chris@fincra.com"
        },
        "currency": "NGN",
        "accountType": "individual",
        "entityType": "main_account",
        "currencyType": "fiat",
        "createdAt": "@timestamp",
        "updatedAt": "@timestamp"
    }
}
```

### 5 - Retrieving list of virtual accounts created

A list of all virtual accounts created can be returned via an API call to the [list virtual accounts endpoint](list-dedicated-ngn-virtual-accounts).

```coffeescript GET
{{base_url}}/profile/virtual-accounts/?currency=ngn
```
```coffeescript cURL
curl --location 'https://api.fincra.com/profile/virtual-accounts/?currency=ngn' \
--header 'accept: application/json' \
--header 'api-key: <Your API secret key>'
```

If successful, you will receive a JSON snippet with the details of all virtual account requests made.

```json
{
    "success": true,
    "message": "Thank you. A NGN virtual account has been created for you",
    "data": {
        "results": [
            {
                "status": "approved",
                "isActive": true,
                "accountNumber": "1234567890",
                "merchantReference": null,
                "KYCInformation": {
                    "firstName": "John",
                    "lastName": "Doe",
                    "email": "customer@theiremail.com",
                    "bvn": "TJ44iG9KQv6LOQNfjnidaniidCis6JbruEIJaHLzpIG7sdhjjsdBNRn7BoWCU3MGYYCWYt7u/sdn10D6DUhinudtcxI+Hiwuuu2oPnEA="
                },
                "accountInformation": {
                    "accountNumber": "1234567890",
                    "accountName": "Customer full name",
                    "bankName": "GLOBUS BANK",
                    "bankCode": "103"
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
                "_id": "659wdwf72nhsdjd581480",
                "business": {
                    "name": "Customer full name",
                    "email": "customer@theiremail.com"
                },
                "currency": "NGN",
                "accountType": "individual",
                "entityType": "main_account",
                "currencyType": "fiat",
                "createdAt": "2024-01-05T10:52:34.787Z",
                "updatedAt": "2024-01-05T10:52:34.787Z"
            },
            {
                "status": "approved",
                "isActive": true,
                "accountNumber": "1234567890",
                "merchantReference": null,
                "KYCInformation": {
                    "firstName": "John",
                    "lastName": "Doe",
                    "email": "customer@theiremail.com",
                    "bvn": "TJ44ijnijwui82zpIG7CcRApq7TdxBLAda0E77oOVNBNRn7Bo342hjndwxzace1vwdl3fnxU5tE/CTv10ninsi72I+K2JkPx1eeq4kdgEEF6kQynPRa9K2QoPnEA="
                },
                "accountInformation": {
                    "accountNumber": "1234567890",
                    "accountName": "Customer full name",
                    "bankName": "GLOBUS BANK",
                    "bankCode": "103"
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
                "_id": "6564kjnaskj883be479",
                "business": {
                    "name": "Customer full name",
                    "email": "customer@theiremail.com"
                },
                "currency": "NGN",
                "accountType": "individual",
                "entityType": "main_account",
                "currencyType": "fiat",
                "createdAt": "2023-11-27T15:45:02.952Z",
                "updatedAt": "2023-11-27T15:45:02.952Z"
            }
        ],
        "total": 2
    }
}
```