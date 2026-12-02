# Update stream JSON

To update the streaming JSON for a specified stream, note that the file must be attached as form data.

- URL: `https://api2.nxcloud.com/v1/wa/m/flows/updateFlowJson`
- Method: `POST`
- Content-Type: `multipart/form-data`
- Authentication required: `Yes` (Note: The signature algorithm of this interface is `hex(md5(headersStr + accessSecretStr))`, there is no need to splice the body parameter when calculating the signature)

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value**                | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fme2na3kdi3ki                    | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431                    | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                                | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | updateFlowJson                   | WhatsApp business operation, taking the fixed value "updateFlowJson"                                                                        |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

### body parameters:

| Parameter name    | Type   | Required | Sample value    | Description                                                                                               |
| ----------------- | ------ | -------- | --------------- | --------------------------------------------------------------------------------------------------------- |
| flow_id           | String | Yes      | 387345730623799 | Flow ID                                                                                                   |
| messaging_product | String | Yes      | whatsapp        | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| file              | file   | is       | -               | json file                                                                                                 |

## Request example

body (multipart/form-data) parameters:

```
messaging_product = whatsapp
flow_id= 387345730623799
file =

```

## Response parameters

| Parameter name | Type       | Description                |
| -------------- | ---------- | -------------------------- |
| code           | Integer    | result encoding            |
| data           | JsonObject | request result             |
| message        | String     | request result description |

- data object parameters:

| Parameter name    | Type          | Description                                                                           |
| ----------------- | ------------- | ------------------------------------------------------------------------------------- |
| success           | boolean       | Success or failure of the update operation                                            |
| validation_errors | array[object] | List of errors in the process, all errors must be fixed before publishing the process |

## Response example

### Success Example

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "success": true,
    "validation_errors": []
  }
}
```

### Failure example

```json
{
  "code": 400,
  "message": "updateFlowJsonByFlowId error",
  "data": {
    "error": {
      "message": "Updating attempt failed",
      "type": "OAuthException",
      "code": 139001.0,
      "error_subcode": 4016010.0,
      "is_transient": false,
      "error_user_title": "Flow can't be updated",
      "error_user_msg": "Flow can only be modified in Draft status",
      "fbtrace_id": "A361amdy-RWNN3LqcsqzTyi"
    }
  },
  "traceId": "dd5bef3482a042f5b8338a76df789b31"
}
```

## Response code description

| code      | message                | solution                                                       |
| --------- | ---------------------- | -------------------------------------------------------------- |
| 0         | Request successful     |
| 400       | Request failed         | Please contact technical personnel to troubleshoot the problem |
| 1000~100X | Authentication problem | See the API authentication section for details                 |
