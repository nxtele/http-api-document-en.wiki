# Query the stream list based on whatsapp number

Query flow information based on flow ID

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/queryFlowsByPhone`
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
| action             | String   | Yes          | queryFlowsByPhone | WhatsApp business operation, taking the fixed value "queryFlowsByPhone"                                                                     |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type    | Required | Sample value | Description                                                                                               |
| ----------------- | ------- | -------- | ------------ | --------------------------------------------------------------------------------------------------------- |
| appkey            | String  | Yes      |              | appkey of Niu Xinyun WhatsApp application                                                                 |
| **phone**         | String  | Yes      | 86158xxx1795 | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                           |
| messaging_product | String  | Yes      | whatsapp     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| after             | String  | No       |              | Backward paging cursor value                                                                              |
| before            | String  | No       |              | Forward paging cursor value                                                                               |
| limit             | integer | No       |              | Number of templates per page (if limit is empty, the default value is 20)                                 |

## Request example

body(application/json) parameters:

```json
{
  "phone": "185xxx99",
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

| Parameter name | Type                   | Description                |
| -------------- | ---------------------- | -------------------------- |
| data           | array[flowInfo object] | template information array |
| paging         | object                 | paging information         |

- flowInfo object parameters:

| Parameter name    | Type          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id                | string        | The unique ID of the stream                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| name              | string        | User-defined stream name, invisible to the user                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| status            | string        | DRAFT: This is the initial status, the Flow is still under development, the flow can only be sent via "mode":"draft" for testing. PUBLISHED: The process has been marked as published by the developer so it can now be sent to the customer. The process cannot be deleted or updated thereafter. DEPRECATED: The developer has marked the flow as deprecated (because it cannot be deleted after publishing). This prevents the flow from being sent and opened, allowing the developer to deactivate its endpoint. Deprecated flows cannot be deleted or undeprecated. BLOCKED: Monitoring detects that the endpoint is unhealthy and sets the status to "Blocked". Flow cannot be sent or opened in this state; developers need to repair the endpoint to restore it to a published state. THROTTLED: Monitoring detects an unhealthy endpoint and sets the status to Throttled. Flows in the throttled state can be opened, but only 10 flow messages can be sent per hour. The developer needs to fix the endpoint to return it to the PUBLISHED state. |
| categories        | Array[String] | stream category list                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| validation_errors | Array[String] | List of errors in the process, all errors must be fixed before publishing the process                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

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
        "name": "Message templates_test_flow_demo_MARKETING_692f7",
        "status": "PUBLISHED",
        "categories": ["OTHER"],
        "validation_errors": [],
        "id": "776102294276134"
      },
      {
        "name": "Message templates_test_flow_start_MARKETING_b26dd",
        "status": "PUBLISHED",
        "categories": ["SURVEY"],
        "validation_errors": [],
        "id": "7524375840909375"
      }
    ],
    "paging": {
      "cursors": {
        "before": "QVFIUjRUamJQT3hSb1Q2WFhLTXdVbGJrd0ZAwalpqekFHR011aUJUcXVPM0pWcVduNGl0TEtEdk9ES1BsdzhMRVB5MXg2MGRPek9RYW5CN1ZAFWWhNU1JSWWtn",
        "after": "QVFIUjBHeGFzVHJCeW9MZA3l6NTUycjZAaRlFMelpNbHVyME1BNm9abEJjWkpfTVRwdlgtc0otQjZAPUWpWWW1GcWxrbGZA6NzJjTzVUc0lHaks2VDZAuRXRIcTJB"
      },
      "next": "https://graph.facebook.com/v18.0/109038475250925/flows?limit=25&after=QVFIUjBHeGFzVHJCeW9MZA3l6NT UycjZAaRlFMelpNbHVyME1BNm9abEJjWkpfTVRwdlgtc0otQjZAPUWpWWW1GcWxrbGZA6NzJjTzVUc0lHaks2VDZAuRXRIcTJB"
    }
  }
}
```

### Failure example

```json
{
  "code": 400,
  "message": "185060083991 Please configure a WhatsApp account first",
  "data": {}
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
