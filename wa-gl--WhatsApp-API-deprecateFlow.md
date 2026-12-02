# Discard the published stream

The published stream is discarded and the stream status is converted from DRAFT to DEPRECATED

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/deprecateFlow`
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
| action             | String   | Yes          | deprecateFlow     | WhatsApp business operation, taking the fixed value "deprecateFlow"                                                                         |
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

| Parameter name | Type    | Description                                                   |
| -------------- | ------- | ------------------------------------------------------------- |
| success        | boolean | operation status, returns true if the operation is successful |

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
  "message": "deprecateFlow error",
  "data": {
    "error": {
      "message": "Deprecating attempt failed",
      "type": "OAuthException",
      "code": 139003.0,
      "error_subcode": 4016007.0,
      "is_transient": false,
      "error_user_title": "Can't deprecate flow",
      "error_user_msg": "Flow was never published, it cannot be deprecated",
      "fbtrace_id": "A0-AIrqILhNGdCAwv5H46TD"
    }
  },
  "traceId": "7def087810954771a2ba07b331f346d7"
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
