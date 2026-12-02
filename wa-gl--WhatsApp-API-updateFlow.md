# Update stream

After you create a process, you can use update requests to update names or categories.

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/updateFlow`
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
| action             | String   | Yes          | updateFlow        | WhatsApp business operation, taking the fixed value "updateFlow"                                                                            |
| sign               | String   | Yes          | 6e95xxx826        | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type          | Required | Sample value                 | Description                                                                                                                                                                                     |
| ----------------- | ------------- | -------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey            | String        | Yes      |                              | appkey of Niu Xinyun WhatsApp application                                                                                                                                                       |
| **flow_id**       | String        | Yes      | 2357068888014486             | Flow ID                                                                                                                                                                                         |
| messaging_product | String        | No       | whatsapp                     | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                                       |
| name              | String        | Yes      | The name of the new stream   | Stream name                                                                                                                                                                                     |
| categories        | Array[String] | No       | ["SIGN_UP"]                  | List of stream categories. Can have multiple values, but at least one is required. List of values: SIGN_UP,SIGN_IN,APPOINTMENT_BOOKING,LEAD_GENERATION,CONTACT_US,CUSTOMER_SUPPORT,SURVEY,OTHER |
| endpoint_uri      | String        | No       | https://www.xxx.com/endpoint | The URL of the WA stream endpoint, customized by the user                                                                                                                                       |

## Request example

- Normal text template
  body(application/json) parameters:

```json
{
  "appkey": "8eoxxxos",
  "messaging_product": "whatsapp",
  "business_phone": "86185xxx99",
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
  "message": "updateFlow error",
  "data": {
    "error": {
      "message": "Invalid parameter",
      "type": "OAuthException",
      "code": 100.0,
      "error_subcode": 4233023.0,
      "is_transient": false,
      "error_user_title": "No properties to update",
      "error_user_msg": "No properties to update has been provided in request. Please specify at least one property which needs to be updated.",
      "fbtrace_id": "APlUGV_FEBTyQebtgeZqVvw"
    }
  }
}
```

## Response code description

| code | message            | solution                                                       |
| ---- | ------------------ | -------------------------------------------------------------- |
| 0    | Request successful |
| 400  | Request failed     | Please contact technical personnel to troubleshoot the problem |
