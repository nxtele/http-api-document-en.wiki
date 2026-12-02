# Query the stream preview address based on the stream ID

Query the stream preview address based on the stream ID

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/getPreviewByFlowId`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value**  | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fmexxx3ki          | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431      | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                  | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | getPreviewByFlowId | WhatsApp business operation, taking the fixed value "getPreviewByFlowId"                                                                    |
| sign               | String   | Yes          | 6e95xxx826         | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type   | Required | Sample value     | Description                                                                                               |
| ----------------- | ------ | -------- | ---------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      |                  | appkey of Niu Xinyun WhatsApp application                                                                 |
| **flow_id**       | String | Yes      | 1743798696088965 | Flow ID                                                                                                   |
| messaging_product | String | Yes      | whatsapp         | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |

## Request example

body(application/json) parameters:

```json
{
  "flow_id": "1743798696088965",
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

| Parameter name | Type              | Description   |
| -------------- | ----------------- | ------------- |
| data           | resultInfo object | response data |

- resultInfo object parameters:

| Parameter name | Type               | Description                 |
| -------------- | ------------------ | --------------------------- |
| id             | string             | The unique ID of the stream |
| preview        | previewInfo object | preview information         |

- previewInfo object parameters:

| Parameter name | Type   | Description             |
| -------------- | ------ | ----------------------- |
| preview_url    | string | URL of the preview view |
| expires_at     | string | URL expiration time     |

## Response example

### Success Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "preview": {
      "preview_url": "https://business.facebook.com/wa/manage/flows/1743798696088965/preview/?token=5e816ae0-97de-46e4-bdd5-496d18f6aca9",
      "expires_at": "2024-01-06T08:31:27+0000"
    },
    "id": "1743798696088965"
  }
}
```

### Failure example

```json
{
  "code": 400,
  "message": "getFlowPreview Result error",
  "data": {
    "error": {
      "message": "Unsupported get request. Object with ID '17437986960889653' does not exist, cannot be loaded due to missing permissions, or does not support this operation. Please read the Graph API documentation at https://developers.facebook.com/docs/graph-api",
      "type": "GraphMethodException",
      "code": 100.0,
      "error_subcode": 33.0,
      "fbtrace_id": "AX-f5ozd7JUmRLWAwX0wIOx"
    }
  },
  "traceId": "a51099d5e1b34bb2aa78467cec18c6b2"
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
