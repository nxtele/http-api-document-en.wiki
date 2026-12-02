# Number detection callback

## Brief instruction

- Push detection results.

### Request URL

- Specify `drUrl` in the [submit detection](https://github.com/nxtele/http-api-document-en/wiki/number-detection--Number-Check-API-submit) API or configure the URL on the NXCloud platform.

### Request Method

- Method: POST
- Content-Type: application/json

### Retry policy

Results are normally pushed to the specified URL within 10 seconds to 5 minutes. HTTP 200 OK acknowledges the callback and completes the request.
For an HTTP error, NXCloud retries every minute for up to 60 minutes until delivery succeeds. It stops retrying after 60 minutes.

#### Request Body

**Basic version**

```json
{
  "message": "Request successful",
  "code": 0,
  "batchNo": "901946960376",
  "requestId": "9ddd1a8664124511bf28d3d280994961-250142",
  "phone": "8613320xxxx",
  "data": {
    "numberType": "mobile",
    "operator": "china union",
    "country": "CN"
  },
  "cost": {
    "price": 0.002,
    "currency": "CNY"
  }
}
```

**HLR detection**

```json
{
  "message": "Request successful",
  "code": 0,
  "batchNo": "901946960376",
  "requestId": "9ddd1a8664124511bf28d3d280994961-000001",
  "phone": "8613320xxxx",
  "data": {
    "numberType": "mobile",
    "operator": "china union",
    "mcc": "310",
    "mnc": "10",
    "ported": "YES",
    "active": "YES",
    "country": "CN"
  },
  "cost": {
    "price": 0.002,
    "currency": "CNY"
  }
}
```

**Detection failed**

```json
{
  "requestId": "cc5ef7d6-62be-42c9-abdf-b6ea9d6ed5e6-000003",
  "code": 266,
  "message": "subBalance failed",
  "batchNo": "700337042751",
  "phone": "86xxx3456",
  "data": null,
  "cost": {
    "price": 0.002,
    "currency": "CNY"
  }
}
```

**Callback fields**

| Parameter | Type    | Description                                     |
| :-------- | :------ | ----------------------------------------------- |
| requestId | string  | Message ID, at most 64 characters.              |
| code      | integer | `code=0` indicates success.                     |
| message   | string  | Result description.                             |
| batchNo   | string  | Batch number.                                   |
| phone     | string  | Mobile number.                                  |
| data      | object  | Detection information; see the structure below. |
| cost      | object  | Cost information; see the structure below.      |

**`data` returned by basic detection**

| Parameter  | Type   | Description                                    |
| :--------- | :----- | ---------------------------------------------- |
| country    | string | ISO region code.                               |
| numberType | string | Number type: `mobile`, `others`, or `invalid`. |
| operator   | string | Carrier.                                       |

**`data` returned by HLR detection**

| Parameter  | Type   | Description                                    |
| :--------- | :----- | ---------------------------------------------- |
| country    | string | ISO region code.                               |
| numberType | string | Number type: `mobile`, `others`, or `invalid`. |
| operator   | string | Carrier.                                       |
| mcc        | string | mcc                                            |
| mnc        | string | mnc                                            |
| ported     | string | Number ported: `YES`, `NO`, or `UNKNOWN`.      |
| active     | string | Number active: `YES`, `NO`, or `UNKNOWN`.      |

**cost**

| Parameter | Type   | Description                    |
| :-------- | :----- | ------------------------------ |
| price     | number | Price, to four decimal places. |
| currency  | string | Currency.                      |

**Callback error codes**

| code | message                   | Resolution                                          |
| :--- | ------------------------- | --------------------------------------------------- |
| 0    | Success                   |                                                     |
| -1   | Failure                   | Contact your account representative to investigate. |
| 261  | vendorRouter obtain fail  | Route not supported.                                |
| 262  | vendorAppInfo obtain fail | Route configured incorrectly.                       |
| 263  | vendor api_class missed   | Route configured incorrectly.                       |
| 264  | vendor quotation missed   | Route not supported.                                |
| 265  | vendor new_code missed    | Route configured incorrectly.                       |
| 266  | subBalance failed         | Insufficient balance.                               |
| 267  | dr data failed            | Invalid callback format.                            |
| 268  | bizApiDetect failed       | Contact your account representative to investigate. |
