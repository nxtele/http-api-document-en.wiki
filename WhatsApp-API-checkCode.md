# Verification of Verification Code for Integrators
Initiate the process of verifying the verification code through the API. (For Integrators Only)
- URL: `https://api2.nxcloud.com/api/wa/integrator/embedded/register/checkCode`
- Method: `POST`
- Content-Type: `application/json`
- Requires authentication: Yes

## Authentication Mechanism
Please refer to the following address for authentication rules: [API Interface Call Convention](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## Request Parameters
### Header parameters:

| Parameter Name | Type | Required | Example Value | Description |
| -------------- | ---- | -------- | ------------- | ----------- |
| accessKey | String | Yes | fme2na3kdi3ki | User identity identifier |
| ts | String | Yes | 1655710885431 | Current timestamp of the request in milliseconds. The maximum allowable time difference between the server and the user is 60 seconds. |
| bizType | String | Yes | 2 | WhatsApp business type, fixed value "2" |
| action | String | Yes | checkCode | WhatsApp business operation, fixed value "checkCode" |
| sign | String | Yes | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |

### Body parameters:

| Parameter Name | Type | Required | Example Value | Description |
| -------------- | ---- | -------- | ------------- | ----------- |
| phone_number | String | Yes | 185xxx99 | Phone number |
| code | String | Yes | 1541 | Verification code |

## Request Example
Body (application/json) parameters:
```json
{
    "phone_number": "185xxx99",
    "code": "1541"
}
```

## Response Parameters

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| code | Integer | Result code |
| data | JsonObject | Request result |
| message | String | Description of the request result |

## Response Example
### Success Example
```json
{
    "code": 0,
    "data": null,
    "message": "Request successful"
}
```

### Failure Example
```json
{
    "code": -1,
    "message": "Request failed",
    "data": null
}
```

## Response Code Explanation

| Code | Message | Solution |
| ---- | ------- | -------- |
| 0 | Request successful | |
| -1 | Request failed | Please contact technical personnel to troubleshoot the issue |
| 1000~100X | Authentication issue | Refer to the API authentication section for details |
| 9000 | Parameter exception | Missing parameters, please check the required parameters |
| 9001 | System business error | Please contact technical personnel to troubleshoot the issue |
| 9007 | Non-integrator request | Please confirm if it is an integrator request |