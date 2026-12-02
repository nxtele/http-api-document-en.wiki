# Get media files

Get file information uploaded to WhatsApp through API

- URL: `https://api2.nxcloud.com/api/wa/getMedia`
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
| action             | String   | Yes          | getMedia                         | WhatsApp business operation, taking the fixed value "getMedia"                                                                              |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type   | Required | Sample value                         | Description                                                                                               |
| ----------------- | ------ | -------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| business_phone    | String | Yes      | 86158xxxx1795                        | Merchant mobile phone number, country code is required. Such as 86158xxxx1795                             |
| messaging_product | String | Yes      | whatsapp                             | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| Media-ID          | String | Yes      | fd81acff-eea8-4d9d-acc9-6c62904d6615 | Media file ID                                                                                             |

## Request example

body(application/json) parameters:

```json
{
  "business_phone": "86158xxxx1795",
  "Media-ID": "fd81acff-eea8-4d9d-acc9-6c62904d6615",
  "messaging_product": "whatsapp"
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data object parameters:

| Parameter name | Type   | Description           |
| -------------- | ------ | --------------------- |
| mime_type      | String | File type             |
| file_name      | String | file name             |
| url            | String | File download address |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "mime_type": "image/webp",
    "file_name": "c5e744fab2a3b69941ed3c64",
    "url": "https://goss.oss-cn-hongkong.aliyuncs.com/1b0a4c77-c5e7-44fa-b2a3-b69941ed3c64?Expires=16 63747602&OSSAccessKeyId=LTAI5tBrjWM5EyDe6MA5uc7z&Signature=EW1KaByzd3rybo2swNSEKkpF5Lk%3D"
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
