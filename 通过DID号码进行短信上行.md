# DID Inbound SMS Callback

## Overview

Receive inbound SMS messages through a DID number.

## Request URL

- The customer provides an endpoint for inbound SMS delivery. Implement it using the format below.
- Example: `http://did.nxcloud.com/didsms/smsUpPushTest`
- This endpoint is also used for delivery receipts after outbound SMS messages.

## Request Method

- POST, submitted as an HTTP form.
- Content-Type: `application/x-www-form-urlencoded`

## Parameters

| Parameter   | Required | Type   | Description                                                    |
| :---------- | :------- | :----- | :------------------------------------------------------------- |
| messageId   | Yes      | string | SMS ID.                                                        |
| type        | Yes      | string | SMS type: `0` inbound; `1` outbound.                           |
| toPhone     | Yes      | string | Receiving number (DID number).                                 |
| fromPhone   | Yes      | string | Sending number.                                                |
| content     | Yes      | string | SMS content received.                                          |
| size        | Yes      | string | Number of billable messages.                                   |
| price       | Yes      | string | Unit price.                                                    |
| receiveTime | Yes      | string | Receipt time.                                                  |
| smsStatus   | Yes      | string | SMS status: `DELIVRD` (delivered) or `UNDELIVR` (undelivered). |

## Callback Example

```
messageId:fcf3432fd1834ccdac807a7cfb2d1fdf,toPhone:+18184505018,fromPhone:+12347200160,content:test from wang haha,size:1,price:0.0360,receiveTime:2021-02-07 14:54:00,smsStatus:DELIVRD
```

## Customer Endpoint Response

Return the string `success` on success, or `error` on failure.
