# Query callback records (callback)

Query WhatsApp callback record through API

- URL: `https://api2.nxcloud.com/api/wa/callback`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: Yes

---

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

### Header parameters

| Parameter name | Type   | Required | Example value                      | Description                                                          |
| -------------- | ------ | -------- | ---------------------------------- | -------------------------------------------------------------------- |
| accessKey      | String | Yes      | `fme2na3kdi3ki`                    | User ID                                                              |
| ts             | String | Yes      | `1776221463135`                    | Millisecond timestamp, allowed error 60 seconds                      |
| bizType        | String | Yes      | `2`                                | WhatsApp Business Fixed Value                                        |
| action         | String | Yes      | `mt`                               | WA authentication action (needs to comply with authentication rules) |
| sign           | String | Yes      | `6e9506557d1f289501d333ee2c365826` | Request signature                                                    |

---

## Request parameters (Body)

| Parameter name    | Type   | Required | Example value         | Description                              |
| ----------------- | ------ | -------- | --------------------- | ---------------------------------------- |
| appkey            | String | Yes      | `pem28kje`            | Application appkey                       |
| messaging_product | String | Yes      | `whatsapp`            | Fixed value                              |
| business_phone    | String | Yes      | `xxx`                 | Merchant number                          |
| field             | String | Yes      | `account_update`      | Callback event type                      |
| start_ime         | String | Yes      | `2026-04-16 00:00:00` | Start time, format `yyyy-MM-dd HH:mm:ss` |
| end_time          | String | Yes      | `2026-04-16 23:59:59` | End time, format `yyyy-MM-dd HH:mm:ss`   |

### field supports values (ignoring case)

- `smb_app_state_sync`
- `smb_message_echoes`
- `history`
- `account_update`

### Time range limit

- `start_ime <= end_time`
- The time window needs to be within the last 7 days

---

## Request example

```json
{
  "appkey": "pem28kje",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "field": "account_update",
  "start_ime": "2026-04-16 00:00:00",
  "end_time": "2026-04-16 23:59:59"
}
```

---

## Response parameters

| Parameter name | Type          | Description                                    |
| -------------- | ------------- | ---------------------------------------------- |
| code           | Integer       | result code                                    |
| message        | String        | Result description                             |
| data           | Array<String> | Callback original `content` list (JSON string) |

---

## Response example

### account_update successful

For the specific meaning of the receipt content, please refer to the document https://www.nxcloud.com/document/whats-app/webhook

```json
{
  "code": 0,
  "data": [
    "{\"field\":\"account_update\",\"value\":{\"wabaId\":\"xxx\",\"business_phone\":\"xxx\",\"waba_info\": {\"owner_business_id\":\"xxx\",\"waba_id\":\"xxx\"},\"time\":1775634505,\"event\":\"PARTNER_ADDED\"}}",
    "{\"field\":\"account_update\",\"value\":{\"wabaId\":\"xxx\",\"business_phone\":\"xxx\",\"waba_info\":{ \"owner_business_id\":\"xxx\",\"waba_id\":\"xxx\"},\"time\":1775634505,\"event\":\"PARTNER_REMOVED\"}}"
  ],
  "message": "success"
}
```

### history success

For the specific meaning of the receipt content, please refer to the document https://www.nxcloud.com/document/wa-gl/smb

```json
{
    "code": 0,
    "data": [
        "{\"field\":\"history\",\"value\":{\"wabaId\":\"xxx\",\"business_phone\":\"xxx\",\"metadata\":{\"phone_number_id\":\"xxx\",\"display_phone_number\":\"xxx\"},\"messaging _product\":\"whatsapp\",\"messages\":[{\"image\":{\"sha256\":\"T8FaYFvXheFg2ttkUKd09 bcp6IcDjVttSlFlKz9NsN8=\",\"mime_type\":\"image/jpeg\",\"id\":\"1307616347910608\",\ "url\":\"https://lookaside.fbsbx.com/whatsapp_business/attachments/?mid=1307616347910608&source=webhook&ext=1775095139&hash=ARkbuGqYGg7rvpp6OJcvtg0KxLXJlXhyR4326efsT49H jw\"},\"from\":\"xxx\",\"id\":\"wamid.HBgNODYxMzUzMjQwNzA0MRUCABIYIEE1RUNENTRFRkMyME UyQTIzMkY4Qzc3RTM4NDVDRDJGAA==\",\"type\":\"image\",\"timestamp\":\"1775024747\"}]}}"
    ],
    "message": "success"
}
```

### smb_app_state_sync successful

For the specific meaning of the receipt content, please refer to the document https://www.nxcloud.com/document/wa-gl/smb

```json
{
    "code": 0,
    "data": [
        "{\"field\":\"smb_app_state_sync\",\"value\":{\"wabaId\":\"xxx\",\"business_phone\":\"xxx\",\"metadata\":{\"phone_n umber_id\":\"xxx\",\"display_phone_number\":\"xxx\"},\"state_sync\":[{\"metadata\":{\"timestamp\":\"0\"},\"contact\ ":{\"phone_number\":\"xxx\"},\"action\":\"remove\",\"type\":\"contact\"},{\"metadata\":{\"timestamp\":\"0\"},\"cont act\":{\"phone_number\":\"xxx\"},\"action\":\"remove\",\"type\":\"contact\"}],\"messaging_product\":\"whatsapp\"}}"
    ],
    "message": "success"
}
```

### smb_message_echoes successful

For the specific meaning of the receipt content, please refer to the document https://www.nxcloud.com/document/wa-gl/smb

```json
{
  "code": 0,
  "data": [
    "{\"field\":\"smb_message_echoes\",\"value\":{\"message_echoes\":[{\"from\":\"xxx\",\"to\":\"xxx\",\"id\":\"wamid.HBgLOD UyMzg1MzM4NTkVAgARGBQzQkUwRUQzMkQ2N0UyMjczREIzNwA=\",\"text\":{\"body\":\"434\"},\"type\":\"text\",\"timestamp\":\"17762 33682\"}],\"wabaId\":\"xxx\",\"business_phone\":\"xxx\",\"metadata\":{\"phone_number_id\":\"xxx\",\"display_phone_number \":\"xxx\"},\"messaging_product\":\"whatsapp\",\"contacts\":[{\"user_id\":\"CN.1168301782009975\",\"wa_id\":\"xxx\"}]}}"
  ],
  "message": "success"
}
```

### Failure example: parameter error

```json
{
  "code": 9000,
  "message": "Parameter exception (field cannot be empty)",
  "data": null
}
```

### Failure example: appkey does not exist

```json
{
  "code": -1,
  "message": "appkey:xxx does not exist",
  "data": null
}
```

### Failure example: Number is not bound/no permissions

```json
{
  "code": 10003,
  "message": "WhatsApp business phone is not bind app",
  "data": null
}
```

---

## Response code description

| code      | message                                 | description                                                               |
| --------- | --------------------------------------- | ------------------------------------------------------------------------- |
| 0         | success                                 | success                                                                   |
| -1        | failure                                 | Business failure (such as appkey does not exist)                          |
| 9000      | Request parameter error                 | Parameter error                                                           |
| 9002      | Phone number error                      | Merchant number does not exist or is unavailable                          |
| 10003     | WhatsApp business phone is not bind app | The merchant number does not belong to the current authenticated customer |
| 1000~100X | Authentication failed                   | Authentication failed (see the authentication document for details)       |

---

## Notes on docking

1. `messaging_product` must pass `whatsapp`.

2. The time format must be `yyyy-MM-dd HH:mm:ss`.

3. `field` only supports the above 4 values.

4. This interface returns the callback original text string array, and the client needs to deserialize it by itself.
