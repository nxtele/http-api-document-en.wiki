# Flash Call Verification Request API

## Overview

Send a Flash Call verification request.

## Request URL

`http://api2.nxcloud.com/otp/call/`

The trailing `/` is required.

## Request Method

- POST `http://api2.nxcloud.com/otp/call/`
- Content-Type: `application/x-www-form-urlencoded`

```
appkey=aaa&appsecret=bbb&msisdn=62xxxxxxxxx
```

## Request Parameters

| Parameter | Type   | Required | Description                                                                                           |
| :-------- | :----- | :------- | :---------------------------------------------------------------------------------------------------- |
| appkey    | string | Yes      | Flash Call application key on the NXCLOUD platform.                                                   |
| secretkey | string | Yes      | Flash Call application secret on the NXCLOUD platform.                                                |
| msisdn    | string | Yes      | Customer number to verify.                                                                            |
| from      | string | No       | Caller ID used to call the customer. If it does not exist or has expired, error code `8` is returned. |

## Response Parameters

| Parameter | Type   | Description                                                                    |
| :-------- | :----- | :----------------------------------------------------------------------------- |
| code      | string | Result code: `0` for success; any other value indicates failure.               |
| requestId | string | Request ID for tracking this verification call.                                |
| token     | string | Verification code: the last four digits of the number that will call `msisdn`. |

## Error Codes

| Code | Meaning                                                                                               |
| :--- | :---------------------------------------------------------------------------------------------------- |
| 0    | Success.                                                                                              |
| 1    | Incorrect `appkey` or `secretkey`.                                                                    |
| 2    | Application disabled.                                                                                 |
| 3    | Application request rate too high.                                                                    |
| 4    | Insufficient balance.                                                                                 |
| 5    | Invalid `msisdn`.                                                                                     |
| 6    | Too many requests for the same `msisdn`.                                                              |
| 7    | Invalid date-time format; use `yyyy-MM-dd HH:mm:ss`.                                                  |
| 8    | Flash Call is unavailable in this country, or the supplied `from` number cannot currently make calls. |
