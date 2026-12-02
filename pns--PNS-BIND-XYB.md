# Bind XYB Model

## Overview

Caller A is unknown when the binding is created. An XYB relationship is formed and X is locked against other bindings. When A calls X, the relationship becomes AXYB and X is released for other bindings. This suits situations where the actual caller number is unknown, such as a courier who registered number M in an app but calls from number N.

## Request

- URL: `https://api.nxcloud.com/v1/pns/bind/xyb`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes; see the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

### Headers

| Parameter | Type   | Required | Description                                                                                                            | Example       |
| :-------- | :----- | :------- | :--------------------------------------------------------------------------------------------------------------------- | :------------ |
| accessKey | string | Yes      | User access key.                                                                                                       | fme2na3kdi3ki |
| action    | string | Yes      | Request action.                                                                                                        | bindXYB       |
| bizType   | string | Yes      | Fixed business type for the privacy number service.                                                                    | 5             |
| ts        | string | Yes      | Timestamp in milliseconds; maximum clock difference is 60 seconds.                                                     | 1655710885431 |
| sign      | string | Yes      | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |               |

### Body

| Parameter            | Required | Type    | Description                                                                                |
| :------------------- | :------- | :------ | :----------------------------------------------------------------------------------------- |
| businessId           | Yes      | string  | Application key.                                                                           |
| phoneB               | Yes      | string  | B's number, including country code.                                                        |
| bindExpireSecond     | Yes      | int     | API binding lifetime in seconds; defaults to 7,200 seconds.                                |
| customerUserId       | Yes      | string  | Unique customer user ID or device ID.                                                      |
| didX                 | No       | string  | Preferred X number. A value selects a fixed DID; otherwise a DID is selected at random.    |
| didY                 | No       | string  | Preferred Y number. A value selects a fixed DID; otherwise a DID is selected at random.    |
| customerBindId       | No       | string  | Customer-defined unique binding ID.                                                        |
| delayedGetY          | No       | boolean | Defer Y allocation; defaults to `false`.                                                   |
| recording            | No       | boolean | Other identifier, a bit combination; defaults to `false` in the Chinese source.            |
| bindExpireStrategy   | No       | int     | API binding expiration strategy: `0` default, `1` reset, `2` extend; defaults to `0`.      |
| callInExpireSecond   | No       | int     | Expiration lifetime after A calls in, in seconds.                                          |
| callInExpireStrategy | No       | int     | Expiration strategy after A calls in: `0` default, `1` reset, `2` extend; defaults to `0`. |
| ext                  | No       | string  | Custom field passed through in the call record.                                            |
| iso2X                | No       | string  | ISO 2 code for `didX`; can specify its destination when omitted.                           |
| iso2Y                | No       | string  | ISO 2 code for `didY`; can specify its destination when omitted.                           |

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

The Chinese example includes `phoneA` although its parameter table does not list it.

```shell
curl --location --request POST 'https://api.nxcloud.com/v1/pns/bind/xyb' \
--header 'action: bindXYB' \
--header 'bizType: 5' \
--header 'accessKey: yyds' \
--header 'Content-Type: application/json' \
--header 'ts: 1728368629937' \
--header 'sign: e4a337239860e155c9c7667ef7f921c2' \
--data-raw '{
    "phoneA": "85254987987",
    "phoneB": "85264654798",
    "bindExpireSecond": 300,
    "bindExpireStrategy": 1,
    "callInExpireSecond": 3000,
    "callInExpireStrategy": 1,
    "customerBindId": "fertertrytry89798798dsfs97dfsdf5tyt",
    "ext": "it is ext",
    "recording": true,
    "customerUserId": "devId+dsfewfe56465"
}'
```

## Response Example

```json
{
  "code": 0,
  "msg": "success",
  "requestId": "1843537768371720192",
  "data": {
    "bindId": "5a9b5a7a0090dc44f1e6b0fc92462251",
    "didX": "85213135313",
    "didY": "85213135356"
  }
}
```
