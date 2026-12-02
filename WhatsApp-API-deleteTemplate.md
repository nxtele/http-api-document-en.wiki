# Delete message template

Delete the template information of the specified name under the WhatsApp number through API

- URL: `https://api2.nxcloud.com/api/wa/deleteTemplate`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value** | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fmexxx3ki         | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431     | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                 | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | deleteTemplate    | WhatsApp business operation, taking the fixed value "deleteTemplate"                                                                        |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name     | Type   | Required | Sample value    | Description                                                                                               |
| ------------------ | ------ | -------- | --------------- | --------------------------------------------------------------------------------------------------------- |
| appkey             | String | Yes      |                 | appkey of Niu Xinyun WhatsApp application                                                                 |
| **business_phone** | String | Yes      | 86158xxx1795    | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                           |
| messaging_product  | String | Yes      | whatsapp        | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| name               | String | Yes      | test_name       | Template name (multi-language templates with the same name are deleted together)                          |
| id                 | String | No       | 34358xxxxxx5268 | Template id (only a single template will be deleted if the id is carried)                                 |

## Request example

body(application/json) parameters:

```json
{
  "business_phone": "185xxx99",
  "appkey": "jh42xxxd434",
  "messaging_product": "whatsapp",
  "name": "template"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data JsonObject parameters:

| Parameter name | Type    | Description                                                                            |
| -------------- | ------- | -------------------------------------------------------------------------------------- |
| success        | boolean | Operation success status, true means successful deletion, false means deletion failed. |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "success": true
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

| code      | message                                              | solution                                                                                                  |
| --------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 0         | Request successful                                   |
| -1        | Request failed                                       | Please contact technical personnel to troubleshoot the problem                                            |
| 1000~100X | Authentication problem                               | See the API authentication section for details                                                            |
| 9000      | Parameter exception                                  | Parameter missing, please check required parameters                                                       |
| 9001      | System business error                                | Please contact technical personnel to troubleshoot the problem                                            |
| 9002      | Wrong merchant mobile number                         | Please confirm whether the merchant number belongs to whatsapp number                                     |
| 9006      | This WhatsApp number is not bound to the application | Please contact the sales staff to handle the binding operation of the application and mobile phone number |
