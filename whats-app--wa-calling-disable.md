# Disable calling capability

## Disable the calling ability of merchant numbers

Use this interface to enable calling capabilities of disabled numbers.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/calling/disable`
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
| action             | String   | Yes          | mt                               | WhatsApp business operation, fixed value "mt"                                                                                               |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name | Type   | Required | Example value | Description                                                                                    |
| -------------- | ------ | -------- | ------------- | ---------------------------------------------------------------------------------------------- |
| appkey         | String | Yes      | pem28kje      | Apply appkey                                                                                   |
| business_phone | String | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795 |

#### Request example 1

```json
{
  "appkey": "xxx",
  "business_phone": "xxx"
}
```

### Response parameters

| Parameter name | Type   | Sample value | Description |
| -------------- | ------ | ------------ | ----------- |
| code           | String | 0            |             |
| message        | String | Success      |             |
| data           | Object |              |             |

#### data Object

| Parameter name | Type    | Sample value | Description                                           |
| -------------- | ------- | ------------ | ----------------------------------------------------- |
| disabled       | Boolean | true         | true to disable successfully/false to disable failure |
| business_phone | String  | xxx          | Merchant number                                       |

#### Response example 1 Disable configuration successful

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "disabled": true,
    "business_phone": "xxx"
  },
  "traceId": "97176a1d20494c9380c218b202d56282"
}
```

#### Response example 2 The number is not bound to the application

```json
{
  "code": 10003,
  "message": "WhatsApp business phone is not bind app",
  "traceId": "dfc3f3a9be3d4b089aadf5e8374c0a9b"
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
| 10009     | Calling line setting not exist                      | The calling line configuration is abnormal                                                                                                                            |
| 10010     | Business phone no calling quotation                 | The business number is not configured with calling quotation                                                                                                          |
| 10011     | Get business phone sip password fail                | Exception in getting business number sip information                                                                                                                  |
| 10012     | Calling setting fail {0}                            | An exception occurred in the Calling configuration                                                                                                                    |
| 10013     | Calling setting not exist                           | Calling configuration does not exist                                                                                                                                  |
| 10015     | {0} not in (0, 1)                                   | Incorrect parameter                                                                                                                                                   |
| 10016     | {0} has error                                       | The parameter is illegal                                                                                                                                              |
