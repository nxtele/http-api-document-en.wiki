Add and remove agents from queue in batches

-   URL：`https://api2.nxcloud.com/saas/cc/openapi/AgentGroup/updateMembers`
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

| name          | type    | Required | Example Value | Description                                             |
| ------------- | ------- | -------- | ------------- | ------------------------------------------------------- |
| tenantId      | Integer | Y        | 144           | Tenant ID, obtained from the nxlink page and configured |
| queueNo       | string  | Y        | none          | agent group no(Unique Field, Cannot be modified)        |
| members       | string  | Y        | none          | Agent SIP number, separated by commas                   |

## Request Example

body（application/json）：

```json
{
    "tenantId": 144,
    "queueNo": "NXQueue0001",
    "members": "NXAgent0001,NXAgent002,NXAgent003"
}
```

## Response

| name | type    | Description   |
| ---- | ------- | ------------- |
| code | Integer | code          |
| data | Object  | response data |
| msg  | String  | message       |

## Response Example

### Success Example

```json
{
    "reqId": "a23738fb613d889026fa2c8f4e4378f1",
    "code": 0,
    "msg": "Success",
    "data": null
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

## Response Code Explanation

| code      | message              | Resolution                                                 |
| --------- | -------------------- | ---------------------------------------------------------- |
| 0         | Success              |                                                            |
| 88        | Failure              | Please contact technical support to troubleshoot the issue |
| 99        | System Error         | Please contact technical support to troubleshoot the issue |
| 1000~100X | Authorization Failed | For details, refer to the API authentication section       |
