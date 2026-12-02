# Bind AXYB Model

## Overview

Caller A dials private number X. The call is transferred through private number Y to recipient B, hiding both real numbers. The X/Y roles identify the two sides. This model suits scenarios that need to distinguish callers.

## Request

- URL: `https://api.nxcloud.com/v1/pns/bind/axyb`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes; see the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

### Headers

| Parameter | Type   | Required | Description                                                                                                            | Example       |
| :-------- | :----- | :------- | :--------------------------------------------------------------------------------------------------------------------- | :------------ |
| accessKey | string | Yes      | User access key.                                                                                                       | fme2na3kdi3ki |
| action    | string | Yes      | Request action.                                                                                                        | bindAXYB      |
| bizType   | string | Yes      | Fixed business type for the privacy number service.                                                                    | 5             |
| ts        | string | Yes      | Timestamp in milliseconds; maximum clock difference is 60 seconds.                                                     | 1655710885431 |
| sign      | string | Yes      | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |               |

### Body

| Parameter        | Required | Type    | Description                                                                             |
| :--------------- | :------- | :------ | :-------------------------------------------------------------------------------------- |
| businessId       | Yes      | string  | Application key.                                                                        |
| phoneA           | Yes      | string  | A's number, including country code.                                                     |
| phoneB           | Yes      | string  | B's number, including country code.                                                     |
| bindExpireSecond | Yes      | int     | Binding lifetime in seconds; defaults to 7,200 seconds.                                 |
| didX             | No       | string  | Preferred X number. A value selects a fixed DID; otherwise a DID is selected at random. |
| didY             | No       | string  | Preferred Y number. A value selects a fixed DID; otherwise a DID is selected at random. |
| customerBindId   | No       | string  | Customer-defined unique binding ID.                                                     |
| delayedGetY      | No       | boolean | Defer Y allocation; defaults to `false`.                                                |
| recording        | No       | boolean | Whether to record the call; defaults to `false`.                                        |
| ext              | No       | string  | Custom field passed through in the call record.                                         |
| iso2X            | No       | string  | ISO 2 code for `didX`; can specify its destination when omitted.                        |
| iso2Y            | No       | string  | ISO 2 code for `didY`; can specify its destination when omitted.                        |

## Response Parameters

| Parameter | Type   | Description                                     |
| :-------- | :----- | :---------------------------------------------- |
| code      | int    | `0` for success; other values indicate failure. |
| msg       | string | Result description.                             |
| requestId | string | Request ID.                                     |
| data      | Object | Request data.                                   |

`data` contains:

| Parameter | Type   | Description     |
| :-------- | :----- | :-------------- |
| bindId    | string | Binding ID.     |
| didX      | string | Bound X number. |
| didY      | string | Bound Y number. |

## Request Example

```shell
curl --location --request POST 'https://api.nxcloud.com/v1/pns/bind/axyb' \
--header 'action: bindAXYB' \
--header 'bizType: 5' \
--header 'accessKey: yyds' \
--header 'Content-Type: application/json' \
--header 'ts: 1728367890316' \
--header 'sign: af40432dffba76f4e5f528238242db86' \
--data-raw '{
    "phoneA": "85254987987",
    "phoneB": "85264654798",
    "bindExpireSecond": 300,
    "customerBindId": "fertertrytry89798798dsfs97dfsdf",
    "ext": "it is ext",
    "recording": false
}'
```

## Response Example

```json
{
  "code": 0,
  "msg": "success",
  "requestId": "1843534666482585600",
  "data": {
    "bindId": "26105f52c8d92c1f4646f078c4f1b300",
    "didX": "8521321654",
    "didY": "8521321655"
  }
}
```
