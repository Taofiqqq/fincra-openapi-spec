---
title: DRAFT – Virtual Account Webhook
hidden: true
metadata:
  robots: noindex
---
<Callout icon="🚧" theme="warn">
  ### DRAFT for review

  Not live. Proposed update to the "Virtual Account Webhook" page for KYC on NGN, GHS, KES and TZS virtual accounts.
</Callout>

These events tell you when a virtual account is approved, held for review, declined or closed. They are sent to the webhook URL on your dashboard.

For NGN, GHS, KES and TZS accounts requested through the API:

- No webhook is sent when a request is held. Read `status: pending` from the API response.
- `merchantReference` and `metadata` are only included on `virtualaccount.approved`. Match the other events on `data.id`, the `_id` from the API response.
- `virtualaccount.issued` is not sent for these currencies. `virtualaccount.approved` already carries the account number.

## virtualaccount.approved

This event is dispatched when an individual virtual account is approved

```json
{
  "event": "virtualaccount.approved",
  "data": {
    "id": "63fc01cfa2b2f80bd25f74cf",
    "business": "60c1d7e39d9fc6b87dedb04e",
    "isSubAccount": false,
    "currency": "USD",
    "currencyType": "fiat",
    "status": "approved",
    "accountType": "individual",
    "accountInformation": {
      "accountNumber": "GB88BLFN04270670217485",
      "isInstant": true,
      "bankName": "Blacktorn Finance",
      "bankCode": "BLFN",
      "countryCode": "GB",
      "email": "devola@gmail.com",
      "otherInfo": {
        "iban": "GB88BLFN04270670217485",
        "accountNumber": "70217485",
        "address": "The Business Complex, 100  Church Ln, London E1 1LX, UK",
        "checkNumber": "88",
        "sortCode": "042706",
        "bankSwiftCode": "BLFNGB21XXX"
      }
    },
    "accountOpeningFee": 0,
    "isPermanent": true,
    "virtualAccountType": "additional",
    "createdAt": "2023-02-27T01:05:19.268Z",
    "updatedAt": "2023-02-27T01:13:24.867Z"
  }
}
```

## account.approved (Corporate)

This event is dispatched when a corporate virtual account is approved

```json
{
  "event": "virtualaccount.approved",
  "data": {
    "id": "62135abbcb0e3e0535fdc2ac",
    "business": "61aa4e72cc67b6f04d97f874",
    "isSubAccount": false,
    "currency": "USD",
    "currencyType": "fiat",
    "status": "approved",
    "accountType": "corporate",
    "accountInformation": {
      "accountNumber": "GB88BLFN04270670217485",
      "email": "devbola@gmail.com", 
      "bankName": "Blacktorn Finance",
      "bankAddress": "The Business Complex, 100  Church Ln, London E1 1LX, UK",
      "accountName": " Ventures",
      "swiftCode": "BLFNGB21XXX"
    },
    "accountOpeningFee": 0,
    "isPermanent": true,
    "virtualAccountType": "additional",
    "createdAt": "2022-02-21T09:26:19.167Z",
    "updatedAt": "2022-02-21T09:28:35.808Z"
  }
}
```

## virtualaccount.inReview

This event is dispatched when a held account's verification moves to manual review. Wait for `virtualaccount.approved` or `virtualaccount.declined`.

```json
{
  "event": "virtualaccount.inReview",
  "data": {
    "id": "6ac5997ffc24a19cef57cecd",
    "business": "64b7f1d2e1a4c30012345678",
    "isSubAccount": false,
    "currency": "GHS",
    "currencyType": "fiat",
    "status": "inReview",
    "accountType": "individual",
    "reason": "Virtual Account is currently in review",
    "accountOpeningFee": 0,
    "virtualAccountType": "additional",
    "createdAt": "2026-11-17T10:00:00.000Z",
    "updatedAt": "2026-11-17T10:09:00.000Z"
  }
}
```

## virtualaccount.issued

This event is dispatched when an individual virtual account is issued.

```json
{
   "event":"virtualaccount.issued",
   "data":{
      "id":"661e83489349bwe342c6a70",
      "business":"62787427843dfn3848ws",
      "isSubAccount":false,
      "currency":"USD",
      "currencyType":"fiat",
      "status":"approved",
      "email":"customer@theiremail.com",
      "accountType":"individual",
      "accountInformation":{
         "accountNumber":"8373878380",
         "bankName":"Community Federal Savings Bank",
         "bankCode":null,
         "countryCode":"",
         "reference":"n87z37-bd26-4b5b-a147-e6hd8j",
         "otherInfo":{
            "iban":"",
            "accountNumber":"8373878380",
            "checkNumber":"",
            "sortCode":"",
            "bankSwiftCode":"",
            "addressableIn": "ACH",
            "memo": ""
         }
      },
      "accountOpeningFee":0,
      "isPermanent":true,
      "virtualAccountType":"additional",
      "createdAt":"2024-04-17T13:41:38.658Z",
      "updatedAt":"2024-04-17T13:46:01.528Z"
   }
}
```

## virtualaccount.changed

This event is dispatched when a virtual account details is changed.

```json
{
   "event":"virtualaccount.changed",
   "data":{
      "id":"661e83489349bwe342c6a70",
      "business":"62787427843dfn3848ws",
      "isSubAccount":false,
      "currency":"EUR",
      "currencyType":"fiat",
      "status":"approved",
      "email":"customer@theiremail.com",
      "accountType":"individual",
      "accountInformation":{
         "accountNumber":"8373878380",
         "bankName":"Community Federal Savings Bank",
         "bankCode":null,
         "countryCode":"",
         "reference":"n87z37-bd26-4b5b-a147-e6hd8j",
         "otherInfo":{
            "iban":"",
            "accountNumber":"8373878380",
            "checkNumber":"",
            "sortCode":"",
            "bankSwiftCode":"",
            "addressableIn": "ACH",
            "memo": ""
         }
      },
      "accountOpeningFee":0,
      "isPermanent":true,
      "virtualAccountType":"additional",
      "createdAt":"2024-04-17T13:41:38.658Z",
      "updatedAt":"2024-04-17T13:46:01.528Z"
   }
}
```

<br />

## account.declined

This event is dispatched when any virtual account is declined. `data.reason` explains why. For document verification failures, see [Virtual Account Errors](https://docs.fincra.com/docs/virtual-error-codes)

```json
{
 "event": "virtualaccount.declined",
 "data": {
   "id": "62135156cb0e3e0117fdc287",
   "business": "62126841cb0e3efe8efdbb6a",
   "isSubAccount": true,
   "currency": "USD",
   "currencyType": "fiat",
   "status": "declined",
   "accountType": "individual",
   "reason": "Ineligible Account Type. A virtual account cannot be created for this entity, as a license is required for the nature of business you carry out, without which we can’t complete the creation of your account.",
   "accountOpeningFee": 0,
   "virtualAccountType": "additional",
   "createdAt": "2022-02-21T08:46:14.177Z",
   "updatedAt": "2022-02-21T08:47:17.755Z"
 }
}
```

## account.closed

This event is dispatched when a virtual account is closed, including an NGN or GHS business account closed after a failed Compliance review. `data.reason` explains why.

```json
{
  "event": "virtualaccount.closed",
  "data": {
    "id": "62135abbcb0e3e0535fdc2ac",
    "business": "61aa4e72cc67b6f04d97f874",
    "isSubAccount": false,
    "currency": "USD",
    "currencyType": "fiat",
    "status": "closed",
    "accountType": "corporate",
    "reason":"reason for account closure",
    "accountInformation": {
      "accountNumber": "GB88BLFN04270670217485",
      "email": "devbola@gmail.com", 
      "bankName": "Blacktorn Finance",
      "bankAddress": "The Business Complex, 100  Church Ln, London E1 1LX, UK",
      "accountName": " Ventures",
      "swiftCode": "BLFNGB21XXX"
    },
    "accountOpeningFee": 0,
    "virtualAccountType": "additional",
    "createdAt": "2022-02-21T09:26:19.167Z",
    "updatedAt": "2022-02-21T09:28:35.808Z"
  }
}
```

<br />

### Webhook Parameters And Description

| Data                                            | Description                                                                                                                                                |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| data.id                                         | The unique ID generated for the virtual account                                                                                                            |
| data.business                                   | The ID of the parent business or subaccount that requested for the virtual account                                                                         |
| data.isSubAccount                               | The boolean value that discloses if the request was made by a sub-account or parent business                                                               |
| data.currency                                   | The virtual account currency                                                                                                                               |
| data.currencyType                               | The  type of currency                                                                                                                                      |
| data.status                                     | The  virtual account status                                                                                                                                |
| data.reason | Why the account is in review, declined or closed. Not sent on approved |
| data.accountType                                | The  virtual account type                                                                                                                                  |
| data.accountInformation.accountNumber           | The  virtual account account number                                                                                                                        |
| data.accountInformation.bankName                | The  name of the bank in which the virtual account was created                                                                                             |
| data.accountInformation.bankCode                | The  code assigned to the bank                                                                                                                             |
| data.accountInformation.countryCode             | The  code assigned to the country                                                                                                                          |
| data.accountInformation.otherInfo.iban          | The  virtual account IBAN                                                                                                                                  |
| data.accountInformation.otherInfo.accountNumber | The  virtual account number                                                                                                                                |
| data.accountInformation.otherInfo.checkNumber   | The  virtual account check number                                                                                                                          |
| data.accountInformation.otherInfo.sortCode      | The virtual account  sort code   identifies both the bank and the branch where the virtual account was created and its used by banks in the United Kingdom |
| data.accountInformation.otherInfo.bankSwiftCode | The virtual account swift code identifies both the bank and the branch where the virtual account was created and it's recognized internationally           |
| data.accountInformation.swiftCode               | The virtual account swift code identifies both the bank and the branch where the virtual account was created and it's recognized internationally           |
| data.accountOpeningFee                          | The fee charged for opening a virtual account                                                                                                              |
| data.isPermanent                                | The  boolean value that discloses if the virtual account is a permanent or temporary virtual account                                                       |
| data.virtualAccountType                         | The  type of virtual account                                                                                                                               |
| data.createdAt                                  | The  timestamp the virtual account was requested                                                                                                           |
| data.updatedAt                                  | The  timestamp the virtual account was updated                                                                                                             |