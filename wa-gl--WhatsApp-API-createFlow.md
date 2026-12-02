# Create stream

Create a new stream, which exists in DRAFT status. At this time, you can change the stream by uploading an updated JSON file.

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/createFlow`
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
| action             | String   | Yes          | createFlow        | WhatsApp business operation, taking the fixed value "createFlow"                                                                            |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type          | Required | Sample value                   | Description                                                                                                                                                                                     |
| ----------------- | ------------- | -------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey            | String        | Yes      |                                | appkey of Niu Xinyun WhatsApp application                                                                                                                                                       |
| **phone**         | String        | Yes      | 86158xxx1795                   | Merchant’s WhatsApp number list, need to include country code, such as 185xxx99                                                                                                                 |
| messaging_product | String        | Yes      | whatsapp                       | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                       |
| name              | String        | Yes      | This is the name of the stream | stream name                                                                                                                                                                                     |
| categories        | Array[String] | Yes      | ["SIGN_UP"]                    | List of stream categories. Can have multiple values, but at least one is required. List of values: SIGN_UP,SIGN_IN,APPOINTMENT_BOOKING,LEAD_GENERATION,CONTACT_US,CUSTOMER_SUPPORT,SURVEY,OTHER |
| clone_flow_id     | String        | No       | 1071188310687739               | ID of the source flow to clone                                                                                                                                                                  |
| endpoint_uri      | String        | No       | https://www.xxx.com/endpoint   | The URL of the WA stream endpoint, customized by the user                                                                                                                                       |

## Request example

- Normal text template
  body(application/json) parameters:

```json
{
  "appkey": "8eoxxxos",
  "messaging_product": "whatsapp",
  "phone": "86185xxx99",
  "name": "This is the name of the stream",
  "categories": ["SIGN_UP"]
}
```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "id": "1071188310687739 "
  },
  "message": "Request successful"
}
```

### Failure example

```json
{
  "code": 400,
  "message": "CreateFlow error",
  "data": {
    "error": {
      "message": "(#100) The parameter categories is required.",
      "type": "OAuthException",
      "code": 100.0,
      "fbtrace_id": "AvGNk1HJnGvsdnG7WpZsICE"
    }
  }
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
