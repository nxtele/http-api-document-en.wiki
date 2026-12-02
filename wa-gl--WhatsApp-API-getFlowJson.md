#Query stream JSON
Query flow JSON based on flow_id

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/getFlowJson`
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
| action             | String   | Yes          | getFlowJson       | WhatsApp business operation, taking the fixed value "getFlowJson"                                                                           |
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

| Parameter name | Type            | Description                |
| -------------- | --------------- | -------------------------- |
| data           | jsonInfo object | template information array |
| paging         | object          | paging information         |

- jsonInfo object parameters:

| Parameter name | Type   | Description                     |
| -------------- | ------ | ------------------------------- |
| name           | string | stream asset name               |
| asset_type     | string | asset type                      |
| download_url   | string | Streaming JSON download address |

- paging object parameters:

| Parameter name | Type   | Description                           |
| -------------- | ------ | ------------------------------------- |
| cursors        | object | cursor                                |
| next           | string | next is not empty to page backward.   |
| previous       | string | previous is not empty to page forward |

- cursors object parameters:

| Parameter name | Type   | Description                  |
| -------------- | ------ | ---------------------------- |
| before         | string | Cursor value (previous page) |
| after          | string | Cursor value (next page)     |

## Response example

### Success Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "data": [
      {
        "name": "flow.json",
        "asset_type": "FLOW_JSON",
        "download_url": "https://mmg.whatsapp.net/m1/v/t24/An9NKSmcfjQPCx89LSKc_bQzv2wbG6uuDaGNH5_gUvqe3bTnWoqIwLRrVg4OE0aLMM3ffWrPM1zC0ucCJELs3HkfuggL _PK51mqrqkBntaIFKis7OKsJyIifL4x34G51KQ?ccb=10-5&oh=01_AdQOMOq62E1ABWL10zJGfP1uoMteHprklXje1_JKLLGjIQ&oe=65A890D5&_nc_sid=471a72"
      }
    ],
    "paging": {
      "cursors": {
        "before": "QVFIUkd5aWk3X3pHRW50OTRaVHgwYnBwSWRJTTlad2JjZAUx5WW9LLVh5czBoam1hSnliREFwMzlVZA1dfenJ1NkhNVmRUdldvcjV1SUJoZAWNPZAGFHakZACZAVRR",
        "after": "QVFIUkd5aWk3X3pHRW50OTRaVHgwYnBwSWRJTTlad2JjZAUx5WW9LLVh5czBoam1hSnliREFwMzlVZA1dfenJ1NkhNVmRUdldvcjV1SUJoZAWNPZAGFHakZACZAVRR"
      }
    }
  }
}
```

### Failure example

```json
{
  "code": 400,
  "message": "queryFlowJsonByFlowId error",
  "data": {
    "error": {
      "message": "Unsupported get request. Object with ID '10711883106877391' does not exist, cannot be loaded due to missing permissions, or does not support this operation. Please read the Graph API documentation at https://developers.facebook.com/docs/graph-api",
      "type": "GraphMethodException",
      "code": 100.0,
      "error_subcode": 33.0,
      "fbtrace_id": "Av089MdVWiSc6YLPwIwMu5W"
    }
  }
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
