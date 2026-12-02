# Query cdr records

Query WhatsApp message sending records through API [data within 30 days can be queried]

- URL: https://api2.nxcloud.com/api/wa/query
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

| Parameter name | Type   | Required | Example value                     | Description                                                    |
| -------------- | ------ | -------- | --------------------------------- | -------------------------------------------------------------- |
| appkey         | String | Yes      | pem28kje                          | Apply appkey                                                   |
| cus_message_id | String | Yes      | wamid.HBgLODUyNTUzMTE3MDUVAgARGBI | The id returned after successfully requesting the mt interface |

## Response parameters

| Parameter name | Type    | Description                |
| -------------- | ------- | -------------------------- |
| code           | Integer | Result encoding            |
| data           | Object  | request result             |
| message        | String  | Request result description |

### Sent successfully

- data object parameters:

| Parameter name    | Type          | Description                                |
| ----------------- | ------------- | ------------------------------------------ |
| app_id            | String        | Communication channel type                 |
| business_phone    | String        | Merchant phone number                      |
| cus_message_id    | String        | Message id                                 |
| meta_message_id   | String        | meta message id                            |
| wabaId            | String        | wabaId                                     |
| recipient_id      | String        | User mobile phone number                   |
| recipient_user_id | String        | User BSUID                                 |
| status            | String        | Receipt status. sent,delivered,read,failed |
| send_time         | String        | Send time                                  |
| template_name     | String        | Template name                              |
| costs             | Object[Array] | Cost information                           |

- costs object parameters:

| Parameter name | Type    | Description                                                                                                                                                                           |
| -------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| cdr_type       | Integer | cdr type, 1 (Message), 4 (Marketing Session), 5 (Notification Session), 6 (Verification Session), 7 (Service Session), 8 (Free Session), 9 (International Verification), 10 (MM Lite) |
| currency       | String  | Currency                                                                                                                                                                              |
| direction      | Integer | 1=DOWN downward 2=UP upward                                                                                                                                                           |
| price          | Double  | amount                                                                                                                                                                                |

## Response example

### Successful Examples Incurring Fees

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "app_id": "19",
    "business_phone": "xxx",
    "cus_message_id": "wamid.e275a873e47c4e5e999663889653ceb5",
    "meta_message_id": "wamid.HBgNODYxMzYwMzAxOTc1ORUCABEYEjVCNTYyNjJCQjVDODFFOTI5MgA=",
    "wabaId": "xxx",
    "costs": [
      {
        "cdr_type": 10,
        "currency": "CNY",
        "direction": 1,
        "price": 0.02
      }
    ],
    "recipient_id": "xxx",
    "recipient_user_id": "xxx",
    "status": "delivered",
    "template_name": "template_ok",
    "send_time": "2025-09-05 07:46:27"
  },
  "traceId": "57f2486a20d8468691d4857e5f3c91ed"
}
```

### Success Example No fees incurred

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "app_id": "19",
    "business_phone": "xxx",
    "cus_message_id": "wamid.07964ffe1e1e4c9a853480b38148e817",
    "meta_message_id": "",
    "wabaId": "xxx",
    "template_name": "",
    "costs": [],
    "recipient_id": "xxx",
    "status": "failed",
    "send_time": "2025-09-08 07:46:13"
  },
  "traceId": "fb7cc11ec0944fbd88c6f83083a206c8"
}
```

### Failure example appkey does not exist

```json
{
  "code": 9003,
  "message": "Customer APP does not exist / Status is unavailable",
  "traceId": "1f1903c490524ecd8740c2d998735450"
}
```

### Failure example record does not exist

```json
{
  "code": 10006,
  "message": "WhatsApp Record does not exist",
  "traceId": "e422dbc41aa2447d83cc99beb6a4403c"
}
```

## Response code description

| code      | message                                             | solution                                                                                                                                                              |
| --------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0         | Success                                             |                                                                                                                                                                       |
| -1        | Failure                                             | Please contact technical personnel to troubleshoot the problem                                                                                                        |
| 1000~100X | Authentication failed                               | See the API authentication section for details                                                                                                                        |
| 1100      | Customer does not exist / Status is unavailable     | The account status is abnormal, please contact the salesperson to handle the account problem                                                                          |
| 1102      | Insufficient balance                                | The account balance is insufficient, please contact the sales staff to recharge                                                                                       |
| 9000      | Request parameter error                             | The parameter is missing, please check the required parameters                                                                                                        |
| 9001      | System business error                               | System business error, please contact technical personnel to troubleshoot                                                                                             |
| 9003      | Customer APP does not exist / Status is unavailable | The application status is abnormal (does not exist/disabled), please contact the business personnel to handle the cloud platform application creation/disabling issue |
| 10006     | WhatsApp Record does not exist                      | WhatsApp template does not exist or is of low quality                                                                                                                 |
