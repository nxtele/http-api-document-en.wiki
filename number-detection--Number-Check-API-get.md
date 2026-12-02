# Query a Single Number Detection Result

## Overview

Query the result of one number detection request.

### Request URL

`http://api2.nxcloud.com/api/number/get`

### Request Method

- Method: POST
- Content-Type: application/json

**Authentication:** See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

![Authentication diagram](https://user-images.githubusercontent.com/33716197/186609154-14abec1d-8e3f-41d0-91d6-d4d56c64fce7.png)

### Request Headers

| Parameter | Type   | Required | Example                          | Description                                                                                                            |
| :-------- | :----- | :------- | :------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fme2na3kdi3ki                    | User identity.                                                                                                         |
| ts        | String | Yes      | 1655710885431                    | Timestamp in milliseconds; the server allows a maximum clock difference of 60 seconds.                                 |
| bizType   | String | Yes      | 1                                | Fixed business type identifying number detection.                                                                      |
| action    | String | Yes      | numbercheck                      | Fixed operation identifying number detection.                                                                          |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### Request Body

| Parameter | Required | Type   | Description                                                                                      |
| :-------- | :------- | :----- | :----------------------------------------------------------------------------------------------- |
| date      | Yes      | string | Date in `yyyy-MM-dd` format. Detection records from at most the past 14 days can be queried.     |
| requestId | Yes      | string | The request ID of the detection result, pushed in the customer receipt; used for an exact match. |

#### Request Example

```json
{
  "requestId": "fa019f186b4c4419ba3b264dd5f1b3b2",
  "date": "2023-09-14"
}
```

## Response Parameters

| Parameter | Type    | Description         |
| :-------- | :------ | :------------------ |
| data      | object  | Request result.     |
| msg       | string  | Result description. |
| code      | integer | Result code.        |

`data` contains:

| Parameter | Type          | Description        |
| :-------- | :------------ | :----------------- |
| result    | array[object] | Detection results. |

Each `result` item contains:

| Parameter  | Type    | Description                                    |
| :--------- | :------ | :--------------------------------------------- |
| country    | string  | ISO country code.                              |
| numberType | string  | Number type: `mobile`, `others`, or `invalid`. |
| operator   | string  | Mobile operator.                               |
| requestId  | string  | Request ID.                                    |
| batchNo    | string  | Batch number.                                  |
| checkLevel | Integer | Detection type.                                |
| price      | number  | Cost, accurate to four decimal places.         |
| currency   | string  | Currency.                                      |

Additional fields returned for HRL detection:

| Parameter | Type   | Description                               |
| :-------- | :----- | :---------------------------------------- |
| mcc       | string | Mobile country code.                      |
| mnc       | string | Mobile network code.                      |
| ported    | string | Number ported: `YES`, `NO`, or `UNKNOWN`. |
| active    | string | Number active: `YES`, `NO`, or `UNKNOWN`. |

### Successful Response 1

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "result": [
      {
        "country": "IN",
        "batchNo": "101601624663",
        "numberType": "mobile",
        "mnc": "98",
        "active": "YES",
        "mcc": "404",
        "operator": "Bharti Airtel - Gujarat (98)",
        "ported": "NO",
        "checkLevel": 5,
        "phone": "886968****",
        "requestId": "fa019f186b4c4419ba3b264dd5f1b3b2",
        "price": 0.274,
        "currency": "USD"
      }
    ]
  }
}
```

### Successful Response 2

```json
{
  "code": 0,
  "message": "Success",
  "data": { "result": [] }
}
```

### Failed Response

```json
{
  "code": 9000,
  "message": "date format incorrect [yyyy-MM-dd]"
}
```

## Error Codes

| Code | Message                                           |
| :--- | :------------------------------------------------ |
| 0    | Success                                           |
| -1   | Failure                                           |
| 9000 | date format incorrect [yyyy-MM-dd]                |
| 211  | Request frequency limited to once every 3 seconds |
