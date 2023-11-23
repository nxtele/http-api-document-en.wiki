

Obtain agent list

-   URL：`https://api2.nxcloud.com/saas/cc/openapi/Agent/page`
-   Method：`POST`
-   Content-Type：`application/json`
-   Required：`yes`



## Authentication Mechanism

For authentication rules, please refer to the address：[API Usage Guidelines](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## Parameters

### header：

| **name**  | **type** | **Required** | **Example Value**                | **Description**                                              |
| --------- | -------- | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey | String   | Y            | fme2na3kdi3ki                    | User Identity Identifier                                     |
| ts        | String   | Y            | 1655710885431                    | The timestamp of the current request (in milliseconds), with a maximum allowed time difference of 60 seconds between the user client and the NX server |
| bizType   | String   | Y            | 8                                | Business type, taking the fixed value '8'                    |
| action    | String   | Y            | cc                               | Business operation, taking the fixed value 'cc'              |
| sign      | String   | Y            | 6e9506557d1f289501d333ee2c365826 | API Input Parameter Signature，[Signature Algorithm](https://github.com/nxtele/http-api-document/wiki/API) |

### body ：

| **name**      | **type** | **Required** | **Example Value** | **Description**                                         |
| ------------- | -------- | ------------ | ----------------- | ------------------------------------------------------- |
| tenantId      | Integer  | Y            | 144               | Tenant ID, obtained from the nxlink page and configured |
| userName      | String   | N            |                   | user Account(Email or start with NX account)            |
| size          | Integer  | Y            | 100               | Page Size (Maximum 100)                                 |
| page          | Integer  | Y            | 1                 | Page Number (Starting from 1)                           |

## Request Example

body（application/json）：

```json
{
  "userName": "NX000000001",
  "tenantId": 144,
  "size": 100,
  "page": 1
}
```

## Response

| name  | type    | Description  |
| ----- | ------- | ------------ |
| code  | Integer | code         |
| data  | Object  | reponse data |
| msg   | String  | message      |
| total | Integer | Total Count  |



### Success 

- data ：

| name                 | type              | Description                                                  |
| -------------------- | ----------------- | ------------------------------------------------------------ |
| allowCountry         | string            | Allowed country  iso_2 for dialing, multiple iso_2 separated by commas. |
| enableStatusLog      | boolean           | Enable Status Log Recording                                  |
| endPointName         | string            | Access Point Name                                            |
| gmtCreate            | string(date-time) | none                                                         |
| gmtModified          | string(date-time) | none                                                         |
| queueName            | string            | queue name, multiple queues separated by commas.             |
| nickName             | string            | agent nickname                                               |
| recording            | boolean           | Whether to record: 0 disable, 1 enable.                      |
| sipNumber            | string            | SIP number(Unique Field,Cannot be modified)                  |
| status               | integer(int32)    | status：0 disable，1 enable                                   |
| userName             | string            | agent account(Email)                                         |
| voiceSeat            | boolean           | Whether there are voice agents                               |

## Response Example

### Success Example

```json
{
    "reqId": "a23738fb613d889026fa2c8f4e4378f1",
    "code": 0,
    "msg": "Success",
    "data": [
        {
          "allowCountry": "US, SG",
          "endPointName": "HONGKONG",
          "enableStatusLog": false,
          "gmtCreate": "2019-08-24T14:15:22Z",
          "gmtModified": "2019-08-24T14:15:22Z",
          "queueName": "groupName",
          "nickName": "string",
          "recording": false,
          "sipNumber": "NX00001",
          "status": 0,
          "userName": "Email@nxcloud.com",
          "voiceSeat": false
        },
        {
          "allowCountry": "US, SG",
          "endPointName": "HONGKONG",
          "enableStatusLog": false,
          "gmtCreate": "2019-08-24T14:15:22Z",
          "gmtModified": "2019-08-24T14:15:22Z",
          "queueName": "groupName",
          "nickName": "string",
          "recording": false,
          "sipNumber": "NX00002",
          "status": 0,
          "userName": "Email@nxcloud.com",
          "voiceSeat": false
        }
    ],
    "total": 2
}
```

### Failure Example

```json
{
  "reqId": "FFDD1791E22F4D9DBA967C245C58E544",
  "code": 1001,
  "msg": "Authorization Failed",
  "data": {},
  "total": 0   
}
```

## Response Code Explanation

| code      | message              | Resolution                                                 |
| --------- | -------------------- | ---------------------------------------------------------- |
| 0         | Success              |                                                            |
| 88        | Failure              | Please contact technical support to troubleshoot the issue |
| 99        | System Error         | Please contact technical support to troubleshoot the issue |
| 1000~100X | Authorization Failed | For details, refer to the API authentication section       |
