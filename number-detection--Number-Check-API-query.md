# Query number detection results

## Brief instruction

- Batch query of number detection results with pagination.
- Rate limit: one request every three seconds.

### Request URL

`http://api2.nxcloud.com/api/number/query`

### Request Method

- Method: POST
- Content-Type: application/json

**Authentication Mechanism**

For authentication rules, see [API calling conventions](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

![image](https://user-images.githubusercontent.com/33716197/186609154-14abec1d-8e3f-41d0-91d6-d4d56c64fce7.png)

### Request Header

| Parameter Name | Parameter Type | Required? | Example                          | Description                                                                                                                              |
| :------------- | -------------- | --------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey      | String         | Yes       | fme2na3kdi3ki                    | User Identity                                                                                                                            |
| ts             | String         | Yes       | 1655710885431                    | The timestamp of the current request (in milliseconds). The Niuxin server allows a maximum time error of 60 seconds for client requests. |
| bizType        | String         | Yes       | 1                                | [Business Type] Fixed value used to identify number detection                                                                            |
| action         | String         | Yes       | numbercheck                      | Fixed value used to identify number detection                                                                                            |
| sign           | String         | Yes       | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                |

### Request Body

| Parameter | Required | Type    | Description                                                                     |
| :-------- | :------- | :------ | ------------------------------------------------------------------------------- |
| page      | Yes      | integer | Current page number.                                                            |
| pageSize  | Yes      | integer | Page size; up to 100 records per page.                                          |
| date      | Yes      | string  | Date in `yyyy-MM-dd` format; only records from the last 14 days can be queried. |
| requestId | No       | string  | Detection `requestId` sent in the customer callback; use for exact lookup.      |
| batchNo   | No       | string  | Batch number for batch lookup. `batchNo` and `requestId` cannot both be empty.  |
| phone     | No       | string  | Mobile number.                                                                  |

#### `batchNo` and `requestId` cannot both be empty.

#### Request example

```json
{
  "requestId": "fa019f186b4c4419ba3b264dd5f1b3b2",
  "date": "2023-09-14",
  "pageSize": 10,
  "page": 1
}
```

**Description of Return Parameters**

| Parameter | Type    | Description                              |
| :-------- | :------ | ---------------------------------------- |
| data      | object  | Request result; see the structure below. |
| msg       | string  | Explanation of Request Results           |
| code      | integer | Result Code                              |

**data**

| Parameter | Type          | Description                   |
| :-------- | :------------ | ----------------------------- |
| page      | integer       | Current page number.          |
| pageSize  | integer       | Page size.                    |
| totalPage | integer       | Total number of pages.        |
| totalSize | integer       | Total number of records.      |
| result    | array[object] | Detection results; see below. |

**result**

| Parameter  | Type    | Description                                                      |
| :--------- | :------ | ---------------------------------------------------------------- |
| country    | string  | ISO region code.                                                 |
| numberType | string  | Number type: `mobile` mobile, `others` other, `invalid` invalid. |
| operator   | string  | Carrier.                                                         |
| requestId  | string  | requestId                                                        |
| batchNo    | string  | Batch number.                                                    |
| checkLevel | Integer | Detection type.                                                  |
| country    | string  | ISO region code.                                                 |
| price      | number  | Price, to four decimal places.                                   |
| currency   | string  | Currency.                                                        |

#### Additional HLR detection fields

| Parameter | Type   | Description                               |
| :-------- | :----- | ----------------------------------------- |
| mcc       | string | mcc                                       |
| mnc       | string | mnc                                       |
| ported    | string | Number ported: `YES`, `NO`, or `UNKNOWN`. |
| active    | string | Number active: `YES`, `NO`, or `UNKNOWN`. |

**Successful response 1**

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
    ],
    "totalSize": 1,
    "totalPage": 1,
    "pageSize": 10,
    "page": 1
  }
}
```

**Successful response 2**

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "result": [],
    "totalSize": 0,
    "totalPage": 0,
    "pageSize": 10,
    "page": 1
  }
}
```

**Failed response**

```json
{
  "code": 9000,
  "message": "date format incorrect [yyyy-MM-dd]"
}
```

#### Error codes

| code | msg                                               |
| :--- | ------------------------------------------------- |
| 0    | Success                                           |
| -1   | Failure                                           |
| 9000 | date format incorrect [yyyy-MM-dd]                |
| 211  | Request frequency limited to once every 3 seconds |
