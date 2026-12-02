# publish stream

Publish a stream based on the stream ID, and the stream status will be converted from DRAFT to PUBLISHED

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/publishFlow`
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
| action             | String   | Yes          | publishFlow       | WhatsApp business operation, taking the fixed value "publishFlow"                                                                           |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type   | Required | Sample value     | Description                                                                                               |
| ----------------- | ------ | -------- | ---------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      |                  | appkey of Niu Xinyun WhatsApp application                                                                 |
| **flow_id**       | String | Yes      | 1071188310687739 | Query flow JSON                                                                                           |
| messaging_product | String | Yes      | whatsapp         | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |

## Request example

body(application/json) parameters:

```json
{
  "flow_id": "1071188310687739 ",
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

- data JsonObject parameters:

| Parameter name | Type              | Description      |
| -------------- | ----------------- | ---------------- |
| data           | resultInfo object | response message |

- resultInfo object parameters:

| Parameter name | Type    | Description                                               |
| -------------- | ------- | --------------------------------------------------------- |
| success        | boolean | Release status, returns true if the release is successful |

## Response example

### Success Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "success": true
  }
}
```

### Failure example

```json
{
  "code": 400,
  "message": "publishFlow error",
  "data": {
    "error": {
      "message": "Unsupported post request. Object with ID '8945845653505311' does not exist, cannot be loaded due to missing permissions, or does not support this operation. Please read the Graph API documentation at https://developers.facebook.com/docs/graph-api",
      "type": "GraphMethodException",
      "code": 100.0,
      "error_subcode": 33.0,
      "fbtrace_id": "Aly7yxbNq53OYk76TLy_-TR"
    }
  }
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
