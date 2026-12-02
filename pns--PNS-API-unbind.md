# Unbind a Privacy Number

## Overview

Remove an existing privacy number binding.

### Request

- URL: `https://api.nxcloud.com/v1/pns/bind/lift`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

### Authentication

See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request Parameters

### Headers

| Parameter | Type   | Required | Description                                                                                                            | Example       |
| :-------- | :----- | :------- | :--------------------------------------------------------------------------------------------------------------------- | :------------ |
| accessKey | string | Yes      | User access key.                                                                                                       | fme2na3kdi3ki |
| action    | string | Yes      | Request action.                                                                                                        | unbind        |
| bizType   | string | Yes      | Fixed business type identifying the privacy number service.                                                            | 5             |
| ts        | string | Yes      | Timestamp in milliseconds; the server allows a maximum clock difference of 60 seconds.                                 | 1655710885431 |
| sign      | string | Yes      | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |               |

### Body

| Parameter | Required | Type   | Description                                        |
| :-------- | :------- | :----- | :------------------------------------------------- |
| bindId    | Yes      | string | `bindId` returned by a successful binding request. |

## Response Parameters

| Parameter | Type   | Description                     |
| :-------- | :----- | :------------------------------ |
| code      | int    | Result code; `0` means success. |
| msg       | string | Result description.             |
| requestId | string | Request ID.                     |
| data      | Object | Null.                           |

## Request Example

```shell
curl --location --request POST 'https://api.nxcloud.com/v1/pns/bind/lift' \
--header 'action: unbind' \
--header 'bizType: 5' \
--header 'accessKey: yyds' \
--header 'Content-Type: application/json' \
--header 'ts: 1728359394964' \
--header 'sign: d73f48559784e6c8b8c54ec9aa85bc1b' \
--data-raw '{
    "bindId": "feg65er4g6r5t4g654g64fg4g8"
}'
```

## Response Example

```json
{
  "code": 0,
  "msg": "string",
  "requestId": "string",
  "data": {}
}
```
