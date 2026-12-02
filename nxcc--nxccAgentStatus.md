# Agent Status Log

Query Agent Status Information

- URL: `https://api-hk.nxlink.ai/saas/cc/openapi/agent/status/page`
- Method: `POST`
- Content-Type: `application/json`
- Required: `yes`

## 🌐 Service Access Points

NXLink has deployed multiple service regions globally. Please select the corresponding service access point based on your business location. Different regions use different website domains and API gateway domains.

| Code      | Region    | NXLink Website                   | API Gateway                 |
| :-------- | :-------- | :------------------------------- | :-------------------------- |
| APAC      | Hong Kong | `https://app.nxlink.ai`          | `https://api-hk.nxlink.ai`  |
| AMER      | Americas  | `https://chl-nxlink.nxcloud.com` | `https://chl-api.nxlink.ai` |
| APAC(IDN) | Indonesia | `https://idn.nxlink.ai`          | `https://api-idn.nxlink.ai` |

## Authentication Mechanism

For authentication rules, please refer to: [API Interface Calling Conventions](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request Parameters

### Header:

| **Parameter** | **Type** | **Required** | **Example**                      | **Description**                                                                                                     |
| ------------- | -------- | ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| accessKey     | String   | Y            | fme3qw3kdi3ki                    | User identity identifier                                                                                            |
| ts            | String   | Y            | 1655710885431                    | Current request timestamp (in milliseconds), NX server allows a maximum time error of 60 seconds                    |
| bizType       | String   | Y            | 8                                | Business type, fixed value "8"                                                                                      |
| action        | String   | Y            | cc                               | Business operation, fixed value "cc"                                                                                |
| sign          | String   | Y            | 6e9506557d1f289501d333ee2c365826 | API parameter signature, [Signature Algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

### Body:

| **Parameter** | **Type** | **Required** | **Example**         | **Description**                                                                                                                                                                                                                                      |
| ------------- | -------- | ------------ | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- | ---------- | ---------------------- |
| tenantId      | long     | Y            | 144                 | Team ID, queried and configured from NX page                                                                                                                                                                                                         |
| userGroupName | string   | N            | test group          | Member group name (exact match)                                                                                                                                                                                                                      |
| groupCode     | string   | N            | NxXXXXXG001         | Agent group code (unique value)                                                                                                                                                                                                                      |
| agentName     | string   | N            | xxxxxxx@nxcloud.com | Agent email (exact match)                                                                                                                                                                                                                            |
| statusEnum    | Integer  | N            | 1                   | Agent status, 0: Offline 1: Work-Idle 2: On call 3: Work-Busy 4: After-call work 5: Ringing 6: System busy 7: Network disconnected 8: Rest-meeting 9: Rest-Eating 10: Rest-Toilet 11: Rest-Sleeping 12. Rest-Else 13. Login 14. Logout 15.Monitoring | Y   | 1742140800 | Start time (timestamp) |
| endTimestamp  | long     | Y            | 1742400000          | End time (timestamp)                                                                                                                                                                                                                                 |
| current       | long     | N            | 1                   | Current page number for pagination. Default: 1                                                                                                                                                                                                       |
| size          | long     | N            | 10                  | Number of records per page. Default: 10                                                                                                                                                                                                              |

## Request Example

Body (application/json):

```json
{
  "userGroupName": "hqq group",
  "groupCode": "NX1036000G001",
  "agentName": "xxxxxxx@nxcloud.com",
  "statusEnum": 1,
  "startTimestamp": "1742140800",
  "endTimestamp": "1742400000"
}
```

## Response Parameters

| name | type    | Description        |
| ---- | ------- | ------------------ |
| code | Integer | Result code        |
| data | Object  | Request result     |
| msg  | String  | Result description |

### Successful Request

- data:

| name           | type    | Required | Description                                                                                                                                                                                                                                          |
| -------------- | ------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| nickName       | string  | N        | Agent nickname                                                                                                                                                                                                                                       |
| userName       | string  | Y        | Agent account                                                                                                                                                                                                                                        |
| loginStatus    | Integer |          | Login status. 1: Online; 2: Offline; 3: Network disconnected                                                                                                                                                                                         |
| workStatus     | Integer |          | Agent status, 0: Offline 1: Work-Idle 2: On call 3: Work-Busy 4: After-call work 5: Ringing 6: System busy 7: Network disconnected 8: Rest-meeting 9: Rest-Eating 10: Rest-Toilet 11: Rest-Sleeping 12. Rest-Else 13. Login 14. Logout 15.Monitoring |
| startTimeStamp | long    |          | Status start timestamp                                                                                                                                                                                                                               |
| endTimeStamp   | long    |          | Status end timestamp                                                                                                                                                                                                                                 |
| duration       | Integer |          | Duration (s)                                                                                                                                                                                                                                         |
| userGroupNames | string  |          | Member group                                                                                                                                                                                                                                         |
| groupCode      | string  |          | Agent group                                                                                                                                                                                                                                          |
| statusEnum     | Integer |          | Agent status, 0: Offline 1: Work-Idle 2: On call 3: Work-Busy 4: After-call work 5: Ringing 6: System busy 7: Network disconnected 8: Rest-meeting 9: Rest-Eating 10: Rest-Toilet 11: Rest-Sleeping 12. Rest-Else 13. Login 14. Logout 15.Monitoring |

## Response Examples

### Success Example

```json
{
  "reqId": "D897694F631E47E093D430CED9143E14",
  "code": 0,
  "msg": "Request successful",
  "data": {
    "records": [
      {
        "userName": "KenXXXX@nxcloud.com",
        "nickName": null,
        "loginStatus": 2,
        "workStatus": 0,
        "startTimeStamp": 1743555692,
        "endTimeStamp": 1743555927,
        "duration": 235,
        "userGroupNames": "Default group",
        "groupCode": "Sandy route",
        "statusEnum": 0
      },
      {
        "userName": "KenXXXX@nxcloud.com",
        "nickName": null,
        "loginStatus": 1,
        "workStatus": 3,
        "startTimeStamp": 1743555631,
        "endTimeStamp": 1743555692,
        "duration": 61,
        "userGroupNames": "Default group",
        "groupCode": "Sandy route",
        "statusEnum": 3
      }
    ],
    "total": 10,
    "size": 10,
    "current": 1,
    "orders": [],
    "optimizeCountSql": true,
    "searchCount": true,
    "countId": null,
    "maxLimit": null,
    "pages": 1
  }
}
```

### Failure Example

```json
{
  "reqId": "FFDD1791E22F4D9DBA967C245C58E544",
  "code": 1001,
  "msg": "Authorization Failed",
  "data": {}
}
```

## Response Code Description

| code      | message                                       | Resolution                                          |
| --------- | --------------------------------------------- | --------------------------------------------------- |
| 0         | Request successful                            | Request successful                                  |
| 88        | Request failed                                | Please contact technical staff to resolve the issue |
| 99        | System error                                  | Please contact technical staff to resolve the issue |
| 1000~100X | Authentication failed                         | See API authentication section for details          |
| 41000     | Parameter error or empty                      | Please verify request parameters                    |
| 42166     | Only supports querying data within six months | Please readjust query start and end times           |
| 42167     | Start time cannot be greater than end time    | Please readjust query start and end times           |
| 42168     | Single query time span cannot exceed 3 days   | Please readjust query start and end times           |
