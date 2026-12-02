# Flash Call Verification Result Reporting API

## Overview

- Report whether the Flash Call verification code was entered.
- We strongly recommend reporting when your customer has entered the verification code and passed verification. This improves service quality and helps us monitor service issues.

## Request URL

- `http://api2.nxcloud.com/opt/call/convertion`

## Request Method

- GET

```
GET http://api2.nxcloud.com/otp/call/convertion?requestId=xxxxx&action=1
```

## Request Parameters

| Parameter | Type   | Description                                                          |
| :-------- | :----- | :------------------------------------------------------------------- |
| requestId | string | The `requestId` returned by the Flash Call verification request API. |
| action    | int    | `0`: code not entered; `1`: code entered.                            |

## Response

`ok`, a string.
