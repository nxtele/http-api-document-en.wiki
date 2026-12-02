# Bind NXEYB Model

## Overview

Unlike AXEYB, a single NXEYB binding supports calls from multiple callers A. An XEB relationship is created at binding time; Y is allocated when A calls in. Different callers to X create separate AXEYB relationships: if A1 and A2 call X1, the results are A1X1E1Y1B1 and A2X1E1Y2B1. This suits food delivery merchants whose employees use different numbers to contact a customer.

## Request

- URL: `https://api.nxcloud.com/v1/pns/bind/nxeyb`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes; see the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

### Headers

| Parameter | Type   | Required | Description                                                                                                            | Example       |
| :-------- | :----- | :------- | :--------------------------------------------------------------------------------------------------------------------- | :------------ |
| accessKey | string | Yes      | User access key.                                                                                                       | fme2na3kdi3ki |
| action    | string | Yes      | Request action.                                                                                                        | bindNXEYB     |
| bizType   | string | Yes      | Fixed business type for the privacy number service.                                                                    | 5             |
| ts        | string | Yes      | Timestamp in milliseconds; maximum clock difference is 60 seconds.                                                     | 1655710885431 |
| sign      | string | Yes      | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |               |

### Body

| Parameter        | Required | Type    | Description                                                                  |
| :--------------- | :------- | :------ | :--------------------------------------------------------------------------- |
| businessId       | Yes      | string  | Application key.                                                             |
| phoneB           | Yes      | string  | B's number, including country code.                                          |
| bindExpireSecond | Yes      | int     | Binding lifetime in seconds; defaults to 7,200 seconds.                      |
| didX             | No       | string  | Preferred X number; selects a fixed DID if supplied, otherwise a random DID. |
| customerBindId   | No       | string  | Customer-defined unique binding ID; may be empty.                            |
| recording        | No       | boolean | Other identifier; defaults to `false` in the Chinese source.                 |
| ext              | No       | string  | Custom field passed through in the call record.                              |
| iso2X            | No       | string  | ISO 2 code for `didX`; can specify its destination when omitted.             |
| iso2Y            | No       | string  | ISO 2 code for `didY`; can specify its destination.                          |

## Response Parameters

| Parameter | Type   | Description                                     |
| :-------- | :----- | :---------------------------------------------- |
| code      | int    | `0` for success; other values indicate failure. |
| msg       | string | Result description.                             |
| requestId | string | Request ID.                                     |
| data      | Object | Request data.                                   |

`data` contains:

| Parameter  | Type   | Description                |
| :--------- | :----- | :------------------------- |
| bindId     | string | Binding ID.                |
| didX       | string | Bound X number.            |
| didY       | string | Bound Y number.            |
| extensionX | string | Four-digit extension of X. |

## Request Example

The Chinese example includes `phoneA` although its parameter table does not list it.

```shell
curl --location --request POST 'https://api.nxcloud.com/v1/pns/bind/nxeyb' \
--header 'action: bindNXEYB' \
--header 'bizType: 5' \
--header 'accessKey: yyds' \
--header 'User-Agent: Apifox/1.0.0 (https://apifox.com)' \
--header 'Content-Type: application/json' \
--header 'ts: 1728359394964' \
--header 'sign: d73f48559784e6c8b8c54ec9aa85bc1b' \
--data-raw '{
    "phoneA": "85213215564",
    "phoneB": "85254648795",
    "bindExpireSecond": 300,
    "ext": "it is ext",
    "recording": true
}'
```

## Response Example

```json
{
  "code": 0,
  "msg": "success",
  "requestId": "1843499034666340352",
  "data": {
    "bindId": "75a1a571f98a2b24505fbfa14aba8789",
    "didX": "8521313564",
    "didY": "8521465462",
    "extensionX": "0191"
  }
}
```
