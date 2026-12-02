#Create client application

Initiate customer application creation service through API (for integrators only)

- URL: `https://api2.nxcloud.com/api/wa/integrator/embedded/register/createApp`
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
| action             | String   | Yes          | createApp                        | WhatsApp business operation, taking the fixed value "createApp"                                                                             |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name | Type   | Required | Sample value                        | Description                             |
| -------------- | ------ | -------- | ----------------------------------- | --------------------------------------- |
| app_name       | String | Yes      | Whatsapp                            | App name                                |
| webhook        | String | Yes      | https://\*\*\*/api/webhook/whatsApp | webhook address                         |
| dr_sign_algo   | String | No       | sha256                              | Receipt signing algorithm (md5, sha256) |

## Request example

body(application/json) parameters:

```json
{
  "app_name": "Whatsapp",
  "webhook": "https://***/api/webhook/whatsApp"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data object parameters:

| Parameter name | Type    | Description |
| -------------- | ------- | ----------- |
| app_id         | Integer | appid       |
| app_name       | String  | App name    |
| appkey         | String  | appkey      |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "app_id": 1000,
    "app_name": "Whatsapp",
    "app_key": "KI92cew9"
  },
  "message": "Request successful"
}
```

### Failure example

```json
{
  "code": -1,
  "message": "Request failed",
  "data": null
}
```

## Response code description

| code      | message                                                     | solution                                                       |
| --------- | ----------------------------------------------------------- | -------------------------------------------------------------- |
| 0         | Request successful                                          |
| -1        | Request failed                                              | Please contact technical personnel to troubleshoot the problem |
| 1000~100X | Authentication problem                                      | See the API authentication section for details                 |
| 9000      | Parameter exception                                         | Parameter missing, please check required parameters            |
| 9001      | System business error                                       | Please contact technical personnel to troubleshoot the problem |
| 9007      | Non-integrator request                                      | Please confirm if it is an integrator                          |
| 9009      | Only a maximum of 1000 customer applications can be created | A maximum of 1000 customer applications can be created         |
