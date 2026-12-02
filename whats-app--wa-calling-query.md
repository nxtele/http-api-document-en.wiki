# Query the transaction records of calling

Use this interface to query the calling transaction records.

## Interface

- URL: `https://api2.nxcloud.com/api/wa/calling/query`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value**                | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fme2na3kdi3ki                    | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431                    | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                                | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | mt                               | WhatsApp business operation, taking the fixed value "mt"                                                                                    |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name | Type   | Required | Example value | Description                                                                                    |
| -------------- | ------ | -------- | ------------- | ---------------------------------------------------------------------------------------------- |
| appkey         | String | Yes      | pem28kje      | Apply appkey                                                                                   |
| business_phone | String | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795 |
| call_id        | String | Yes      |               | call_id                                                                                        |

#### Request example 1

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "call_id": "outgoing:wacid.HBgNODYxMzc2MzMzOTA3MBUCABIYIDAyQ0JGREQyNkM1Qjg0ODI3NTU3Q0JBOEYwRUZEM0I3HBgMNjIyMTUwOTgwMzY2FQIAFTgA"
}
```

### Response parameters

| Parameter name | Type   | Sample value | Description |
| -------------- | ------ | ------------ | ----------- |
| code           | String | 0            |             |
| message        | String | Success      |             |
| data           | Object |              |             |

#### data Object

| Parameter name | Type          | Sample value | Description                                                                                    |
| -------------- | ------------- | ------------ | ---------------------------------------------------------------------------------------------- |
| app_id         | Integer       | 282          | application id                                                                                 |
| business_phone | String        | 86133xxx     | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795 |
| wabaId         | String        | 1            | waba_id                                                                                        |
| calls          | Array[Object] |              | calls information                                                                              |

#### calls Array[Object]

| Parameter name | Type    | Sample value | Description                                                         |
| -------------- | ------- | ------------ | ------------------------------------------------------------------- |
| call_id        | String  | xxx          | String                                                              |
| from           | String  | xxx          | Caller number                                                       |
| to             | String  | xxx          | Receiver number                                                     |
| costs          | Object  |              | Cost information                                                    |
| start_time     | String  | 1757915478   | Call start timestamp                                                |
| end_time       | String  | 1757915479   | Call termination timestamp                                          |
| record         | String  | https:xxx    | Recording file address                                              |
| call_duration  | Integer | 20           | Call duration/second                                                |
| fee_duration   | Integer | 24           | Billing duration/second                                             |
| bill_type      | String  | 6+6          | Billing method 6+6                                                  |
| end_direction  | Integer | 0            | Hang-up party: 0 calling party, 1 called party, 2 server, 3 unknown |
| end_reason     | String  | Busy Here    | Termination reason                                                  |

#### costs Object

| Parameter name | Type    | Sample value | Description                     |
| -------------- | ------- | ------------ | ------------------------------- |
| direction      | Integer | 1            | 1-outgoing call 0-incoming call |
| currency       | String  | USD          | Currency                        |
| price          | Double  | 0.33         | Fee corresponding to currency   |

#### Response example 1 record exists

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "app_id": 282,
    "business_phone": "xxx",
    "wabaId": "xxx",
    "calls": [
      {
        "call_id": "outgoing:wacid.HBgNODYxMzc2MzMzOTA3MBUCABIYIDAyQ0JGREQyNkM1Qjg0ODI3NTU3Q0JBOEYwRUZEM0I3HBgMNjIyMTUwOTgwMzY2FQIAFTgA",
        "from": "xxx",
        "to": "xxx",
        "costs": [
          {
            "direction": 0,
            "currency": "EUR",
            "price": 0.08
          }
        ],
        "start_time": "1757915478",
        "end_time": "1757915509",
        "record": "https://hhd.xxx",
        "call_duration": 31,
        "fee_duration": 36,
        "bill_type": "6+6",
        "end_direction": 1,
        "end_reason": "NORMAL_CLEARING"
      }
    ]
  },
  "traceId": "0146fbd1aa46440fac0934bcc8343ca4"
}
```

#### Response example 2 Record does not exist

```json
{
  "code": 10014,
  "message": "Calling cdr not exist",
  "traceId": "7673af8320764892977efbb25e4077dc"
}
```

## Response code description

| code      | message                                             | meaning/solution                                                                                                                                                      |
| --------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0         | Success                                             |                                                                                                                                                                       |
| -1        | Failure                                             | Please contact technical personnel to troubleshoot the problem                                                                                                        |
| 1000~100X | Authentication failed                               | See the API authentication section for details                                                                                                                        |
| 1100      | Customer does not exist / Status is unavailable     | The account status is abnormal, please contact the salesperson to handle the account problem                                                                          |
| 1102      | Insufficient balance                                | The account balance is insufficient, please contact the sales staff to recharge                                                                                       |
| 9000      | Request parameter error                             | The parameter is missing, please check the required parameters                                                                                                        |
| 9001      | System business error                               | System business error, please contact technical personnel to troubleshoot                                                                                             |
| 9002      | Phone number error                                  | Illegal number, please check the correctness of the number                                                                                                            |
| 9003      | Customer APP does not exist / Status is unavailable | The application status is abnormal (does not exist/disabled), please contact the business personnel to handle the cloud platform application creation/disabling issue |
| 10003     | WhatsApp business phone is not bind app             | This WhatsApp number is not bound to the app, please contact the business personnel to handle the binding operation of the app and mobile phone number                |
| 10014     | Calling cdr not exist                               | Calling cdr does not exist                                                                                                                                            |
