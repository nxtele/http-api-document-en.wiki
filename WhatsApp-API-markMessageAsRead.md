# Mark inbound messages as read

Mark inbound messages of WhatsApp merchant number as read via API

- URL: `https://api2.nxcloud.com/api/wa/markMessageAsRead`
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
| action             | String   | Yes          | read                             | WhatsApp business operation, taking the fixed value "read"                                                                                  |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type   | Required | Sample value                 | Description                                                                                               |
| ----------------- | ------ | -------- | ---------------------------- | --------------------------------------------------------------------------------------------------------- |
| business_phone    | String | Yes      | 86158xxxx1795                | Merchant mobile phone number, country code is required. Such as 86158xxxx1795                             |
| messaging_product | String | Yes      | whatsapp                     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| message_id        | String | Yes      | gBGHhhdgYFCBnwIJRtOSxJNsbq7p | Inbound message ID                                                                                        |
| status            | String | Yes      | read                         | The fixed value is read                                                                                   |

## Request example

body(application/json) parameters:

```json
{
  "business_phone": "185xxxx8399",
  "messaging_product": "whatsapp",
  "message_id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
  "status": "read"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data object parameter: null

## Response example

### Success Example

```json
{
  "code": 0,
  "data": null,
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

| code      | message                                              | solution                                                                                                  |
| --------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 0         | Request successful                                   |
| -1        | Request failed                                       | Please contact technical personnel to troubleshoot the problem                                            |
| 1000~100X | Authentication problem                               | See the API authentication section for details                                                            |
| 9000      | Parameter exception                                  | Parameter missing, please check required parameters                                                       |
| 9001      | System business error                                | Please contact technical personnel to troubleshoot the problem                                            |
| 9002      | Wrong merchant mobile number                         | Please confirm whether the merchant number belongs to whatsapp number                                     |
| 9006      | This WhatsApp number is not bound to the application | Please contact the sales staff to handle the binding operation of the application and mobile phone number |
