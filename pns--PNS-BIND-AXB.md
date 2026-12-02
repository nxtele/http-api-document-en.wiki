# Bind AXB Model

## Overview

The platform binds private number X to caller A and recipient B. Calls between A and B are connected through X, hiding their real numbers. Suitable for ride hailing, courier and food delivery, and O2O services.

## Request

- URL: `https://api.nxcloud.com/v1/pns/bind/axb`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes; see the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

### Headers

| Parameter | Type   | Required | Description                                                                                                            | Example       |
| :-------- | :----- | :------- | :--------------------------------------------------------------------------------------------------------------------- | :------------ |
| accessKey | string | Yes      | User access key.                                                                                                       | fme2na3kdi3ki |
| action    | string | Yes      | Request action.                                                                                                        | bindAXB       |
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
| customerBindId   | No       | string  | Customer-defined unique binding ID. May be empty; used for idempotency.                 |
| recording        | No       | boolean | Whether to record the call; defaults to `false`.                                        |
| ext              | No       | string  | Custom field passed through in the call record.                                         |
| iso2X            | No       | string  | ISO 2 code for `didX`; can specify the destination when `didX` is omitted.              |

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

## Request Example

```shell
curl --location --request POST 'https://api.nxcloud.com/v1/pns/bind/axb' \
--header 'action: bindAxb' \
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
    "bindId": "75a1a571f98a2b24505fbfa14aba87a6",
    "didX": "8521313564"
  }
}
```
