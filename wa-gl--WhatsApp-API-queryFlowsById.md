# Query flow information based on flow ID

Query flow information based on flow ID

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/queryFlowsById`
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
| action             | String   | Yes          | queryFlowsById    | WhatsApp business operation, taking the fixed value "queryFlowsById"                                                                        |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type   | Required | Sample value     | Description                                                                                               |
| ----------------- | ------ | -------- | ---------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      |                  | appkey of Niu Xinyun WhatsApp application                                                                 |
| **flow_id**       | String | Yes      | 3603023670018850 | Flow ID                                                                                                   |
| messaging_product | String | Yes      | whatsapp         | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |

## Request example

body(application/json) parameters:

```json
{
  "flow_id": "3603023670018850",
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

| Parameter name | Type            | Description |
| -------------- | --------------- | ----------- |
| data           | flowInfo object | flow object |

- flowInfo object parameters:

| Parameter name    | Type                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id                | string                 | The unique ID of the stream                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| name              | string                 | User-defined stream name, invisible to the user                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| status            | string                 | DRAFT: This is the initial status, the Flow is still under development, the flow can only be sent via "mode":"draft" for testing. PUBLISHED: The process has been marked as published by the developer so it can now be sent to the customer. The process cannot be deleted or updated thereafter. DEPRECATED: The developer has marked the flow as deprecated (because it cannot be deleted after publishing). This prevents the flow from being sent and opened, allowing the developer to deactivate its endpoint. Deprecated flows cannot be deleted or undeprecated. BLOCKED: Monitoring detects that the endpoint is unhealthy and sets the status to "Blocked". Flow cannot be sent or opened in this state; developers need to repair the endpoint to restore it to a published state. THROTTLED: Monitoring detects an unhealthy endpoint and sets the status to Throttled. Flows in the throttled state can be opened, but only 10 flow messages can be sent per hour. The developer needs to fix the endpoint to return it to the PUBLISHED state. |
| categories        | Array[String]          | stream category list                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| validation_errors | Array[String]          | List of errors in the process, all errors must be fixed before publishing the process                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| json_version      | String                 | The version specified by the developer in the uploaded Flow JSON asset                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| data_api_version  | String                 | The data API version specified by the developer in the uploaded Flow JSON asset, only applies to flows with endpoints                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| data_channel_uri  | String                 | [Deprecated in API v19.0] Please use the endpoint_uri field instead, the URL of the WA Flow Endpoint specified by the developer via the API or in the Builder UI                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| endpoint_uri      | String                 | The URL of the WA Flow Endpoint specified by the developer via the API or in the Builder UI                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| preview           | previewInfo object     | URL of a web preview page used to visualize the flow and its expiration time                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| application       | applicationInfo object | Facebook developer application originally used to create Flow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

- previewInfo object parameters:

| Parameter name | Type   | Description             |
| -------------- | ------ | ----------------------- |
| preview_url    | string | URL of the preview view |
| expires_at     | string | URL expiration time     |

- applicationInfo object parameters:

| Parameter name | Type   | Description                           |
| -------------- | ------ | ------------------------------------- |
| category       | string | Category of the application           |
| link           | string | The link URL of the application       |
| name           | string | name of the application               |
| id             | string | unique identifier for the application |

## Response example

### Success Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "id": "3603023670018851",
    "name": "flows_hqq_008",
    "categories": ["OTHER"],
    "preview": {
      "preview_url": "https://business.facebook.com/wa/manage/flows/3603023670018850/preview/?token=44639eab-3848-4b7c-86d6-10a8f23d022d",
      "expires_at": "2024-01-13T10:03:53+0000"
    },
    "status": "PUBLISHED",
    "validation_errors": [],
    "json_version": "3.0",
    "application": {
      "category": "Utility class",
      "link": "https://testnxlink.nxcloud.com/admin/#/login",
      "name": "NXLink",
      "id": "1407008009801816"
    }
  }
}
```

### Failure example

```json
{
  "code": 400,
  "message": "queryFlowDetailByFlowId Result error",
  "data": {
    "error": {
      "message": "Unsupported get request. Object with ID '36030236700188502' does not exist, cannot be loaded due to missing permissions, or does not support this operation. Please read the Graph API documentation at https://developers.facebook.com/docs/graph-api",
      "type": "GraphMethodException",
      "code": 100.0,
      "error_subcode": 33.0,
      "fbtrace_id": "ANEoVNpSo03Xl9Ju08OStnY"
    }
  }
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
