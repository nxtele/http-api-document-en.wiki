# Query number information

Query WhatsApp number information query through API

- URL: `https://api2.nxcloud.com/api/wa/getPhone`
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
| action             | String   | Yes          | getPhone          | WhatsApp business operation, taking the fixed value "getPhone"                                                                              |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name      | Type   | Required | Sample value | Description                                                                                                                                                                                                                               |
| ------------------- | ------ | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey              | String | Yes      |              | appkey of Niu Xinyun WhatsApp application                                                                                                                                                                                                 |
| **business_phones** | String | No       | 86158xxx1795 | The merchant’s WhatsApp number list, which needs to include the country code. Multiple numbers are separated by ",". Such as 185xxx99,861xxx24. If the parameter is empty, all number information under the application will be returned. |
| messaging_product   | String | Yes      | whatsapp     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                                                                 |

## Request example

body(application/json) parameters:

```json
{
  "business_phones": "185xxx99,861xxx24",
  "appkey": "jh42xxxd434",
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

| Parameter name  | Type                         | Description                                                                                      |
| --------------- | ---------------------------- | ------------------------------------------------------------------------------------------------ |
| business_phones | array[business_phone object] | Number information sequence, for a response message with only 1 number, contains 1 phone object. |

- business_phone object parameters:

| Parameter name           | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id                       | string  | meta number id                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| display_phone_number     | string  | Number registered for WhatsApp                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| quality_rating           | string  | Number quality enumeration Enumeration values: GREEN: high quality; YELLOW: medium quality; <br> RED: low quality; UNKNOW: unknown quality                                                                                                                                                                                                                                                                                                                                                                                               |
| verified_name            | string  | Display name of the number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| name_status              | string  | Name review status enumeration <br>Enumeration value: <br>APPROVED: Display name is approved. <br>NONE: No certificate available <br>AVAILABLE_WITHOUT_REVIEW: The certificate for the phone number can be downloaded and the display name can be used without review <br>DECLINED: The name has not been approved yet. You cannot download the certificate <br>EXPIRED: Your certificate has expired and is no longer available for download <br>PENDING_REVIEW: Your name request is under review. You cannot download the certificate |
| status                   | string  | Number status enumeration <br>Enumeration values: <br>PENDING, DELETED, <br>MIGRATED, BANNED, <br>RESTRICTED, RATE_LIMITED, <br>FLAGGED, CONNECTED,<br>DISCONNECTED,UNKNOWN, <br>UNVERIFIED                                                                                                                                                                                                                                                                                                                                              |
| current_limit            | string  | 24-hour limit level enumeration for merchant-initiated sessions <br>Enumeration values: <br>TIER_1K: 1,000 customers/24 hours <br>TIER_10K: 10,000 customers/24 hours <br>TIER_100K: 100,000 customers/24 hours<br>TIER_50: 50 customers/24 hours<br> TIER_250: 250 customers/24 hours<br> TIER_UNLIMITED: Not applicable                                                                                                                                                                                                                |
| code_verification_status | string  | Number verification status enumeration<br> Enumeration value:<br> NOT_VERIFIED: Not verified VERIFIED: Verified EXPIRED: Expired                                                                                                                                                                                                                                                                                                                                                                                                         |
| waba_id                  | string  | WABA unique ID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| waba_name                | string  | WABA name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| on_biz_app               | boolean | true=is a smb coexistence number false=is not an sms coexistence number                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| throughput               | String  | STANDAND means the number transmission level is 80mps, HIGH means the number transmission level is 1000mps. NOT_APPLICABLE means not applicable. The Cloud API supports a maximum of 80 messages per second (mps), but enterprises can increase this limit to 1,000 through automatic upgrades.                                                                                                                                                                                                                                          |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "86xxx24": [
      {
        "display_phone_number": "+86 xxx 24",
        "waba_id": "xxx",
        "waba_name": "xxx",
        "id": "xxx",
        "quality_rating": "GREEN",
        "name_status": "APPROVED",
        "on_biz_app": false,
        "verified_name": "GLORY JACK",
        "code_verification_status": "VERIFIED",
        "current_limit": "",
        "throughput": "STANDAND",
        "status": "CONNECTED"
      }
    ],
    "1xxx99": [
      {
        "display_phone_number": "+1 xxx99",
        "waba_id": "xxx",
        "waba_name": "xxx",
        "id": "xxx",
        "quality_rating": "GREEN",
        "name_status": "APPROVED",
        "verified_name": "Glory HK",
        "on_biz_app": false,
        "code_verification_status": "NOT_VERIFIED",
        "current_limit": "",
        "throughput": "HIGH",
        "status": "CONNECTED"
      }
    ]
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
