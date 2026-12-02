# Query DID Call Records

- URL: `https://api2.nxcloud.com/api/did/cdr`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

## Authentication

See the [API interface contract](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request Parameters

### Headers

| Parameter | Type   | Required | Example                          | Description                                                                                                            |
| :-------- | :----- | :------- | :------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fme2na3kdi3ki                    | User identity.                                                                                                         |
| ts        | String | Yes      | 1655710885431                    | Timestamp in milliseconds; the server allows a maximum clock difference of 60 seconds.                                 |
| bizType   | String | Yes      | 4                                | Fixed business type: `4`.                                                                                              |
| action    | String | Yes      | cdr                              | Fixed operation: `cdr`.                                                                                                |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Request signature; see the [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### JSON Body

| Parameter  | Type    | Required | Example    | Description                                                       |
| :--------- | :------ | :------- | :--------- | :---------------------------------------------------------------- |
| date       | string  | Yes      | 2022-10-01 | Date in `yyyy-MM-dd` format.                                      |
| pageSize   | integer | Yes      | 10         | Results per page, fewer than 1,000.                               |
| page       | integer | Yes      | 1          | Starting page.                                                    |
| didNumber  | string  | No       | 123456789  | DID number; empty means no DID filter.                            |
| callNumber | string  | No       | 123456789  | Other party's number; empty means no filter.                      |
| type       | integer | No       | 0          | Call type: `0` inbound, `1` outbound; empty means no type filter. |

## Request Example

```json
{
  "type": 0,
  "date": "2022-08-23",
  "pageSize": 10,
  "page": 1
}
```

## Response Parameters

| Parameter | Type       | Description         |
| :-------- | :--------- | :------------------ |
| code      | Integer    | Result code.        |
| data      | JsonObject | Request result.     |
| message   | String     | Result description. |

Fields in `data`:

| Parameter  | Type           | Description                  |
| :--------- | :------------- | :--------------------------- |
| totalRow   | Integer        | Total number of records.     |
| pageNumber | Integer        | Current page number.         |
| totalPage  | Integer        | Total number of pages.       |
| pageSize   | Integer        | Results per page.            |
| list       | array of items | Results on the current page. |

Fields in each `list` item:

| Parameter         | Type       | Description                                                                            |
| :---------------- | :--------- | :------------------------------------------------------------------------------------- |
| number            | string     | DID number.                                                                            |
| callNumber        | string     | Other party's number.                                                                  |
| callType          | int        | `0` inbound; `1` outbound.                                                             |
| countryName       | string     | Country or destination.                                                                |
| callDuration      | long       | Call duration in seconds.                                                              |
| feeType           | int        | Billing mode: `0` is 60+60; `1` is 1+1.                                                |
| feeDurationMinute | bigDecimal | Billable duration in minutes.                                                          |
| callPriceUnit     | bigDecimal | Unit price in yuan.                                                                    |
| callPrice         | bigDecimal | Call charge in yuan.                                                                   |
| endDirection      | int        | Party ending the call: `0` caller, `1` recipient, other values indicate another party. |
| endReason         | string     | End reason code.                                                                       |
| endReasonName     | string     | End reason.                                                                            |
| callerIp          | string     | Caller IP.                                                                             |
| calleeIp          | string     | Recipient IP.                                                                          |
| startTime         | string     | Connection time.                                                                       |
| endTime           | string     | Hangup time.                                                                           |

## Response Examples

### Success

```json
{
  "code": 0,
  "data": {
    "totalRow": 1,
    "pageNumber": 1,
    "totalPage": 1,
    "pageSize": 10,
    "list": [
      {
        "callDuration": 64,
        "endReason": "-7",
        "feeDurationMinute": 2,
        "feeType": 0,
        "callType": 0,
        "callerIp": "127.0.0.1",
        "endReasonName": "Caller hung up",
        "callNumber": "123456789",
        "calleeIp": "127.0.0.1",
        "callPrice": 0.11,
        "endDirection": 0,
        "startTime": "2022-10-01 11:04:57",
        "id": 1,
        "countryName": "Thailand",
        "endTime": "2022-10-01 11:06:01",
        "callPriceUnit": 0.055
      }
    ]
  },
  "message": "Request successful"
}
```

### Failure

```json
{
  "code": 1002,
  "data": null,
  "message": "Invalid parameters"
}
```

## Response Codes

| Code      | Message              | Resolution                 |
| :-------- | :------------------- | :------------------------- |
| 0         | Request successful   | —                          |
| -1        | Request failed       | Contact technical support. |
| 1002      | Parameter error      | Check required parameters. |
| 1000~100X | Authentication error | See API authentication.    |
