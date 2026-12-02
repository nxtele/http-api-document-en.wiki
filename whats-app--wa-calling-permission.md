# Obtain user call permissions

## Obtain the call permission status between a business phone number and a user

Use this endpoint to retrieve a WhatsApp user's call permission for a business phone number, together with the available
calling actions and their rate limits.

### Endpoint

- URL: `https://api2.nxcloud.com/api/wa/callPermission`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication

For authentication rules, see [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics).

## Request parameters

### Header parameters

| Parameter name | Type   | Required | Example value                    | Description                                                                                                              |
| -------------- | ------ | -------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| accessKey      | String | Yes      | fme2na3kdi3ki                    | User identifier                                                                                                          |
| ts             | String | Yes      | 1655710885431                    | Request timestamp in milliseconds. The maximum permitted clock skew is 60 seconds.                                       |
| bizType        | String | Yes      | 2                                | WhatsApp business type. Fixed value: `2`.                                                                                |
| action         | String | Yes      | mt                               | WhatsApp business operation. Fixed value: `mt`.                                                                          |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API request signature. See the [signing algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics). |

### Body parameters

| Parameter name    | Type   | Required | Example value | Description                                                                                                                        |
| ----------------- | ------ | -------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | pem28kje      | Application AppKey.                                                                                                                |
| business_phone    | String | Yes      | 86138xxxx8888 | Business WhatsApp phone number, including country/region code.                                                                     |
| messaging_product | String | Yes      | whatsapp      | Messaging product. Fixed value: `whatsapp`.                                                                                        |
| user_phone        | String | Yes      | 86139xxxx9999 | WhatsApp user phone number (`user_wa_id`) or business-scoped user ID (BSUID). A phone number must include its country/region code. |

### Request example

- phone

```json
{
  "appkey": "xxx",
  "business_phone": "86138xxxx8888",
  "messaging_product": "whatsapp",
  "user_phone": "86139xxxx9999"
}
```

- BSUID

```json
{
  "appkey": "xxx",
  "business_phone": "86138xxxx8888",
  "messaging_product": "whatsapp",
  "user_phone": "TW.89534545454564"
}
```

## Response parameters

| Parameter name | Type    | Example value | Description                                                                                                     |
| -------------- | ------- | ------------- | --------------------------------------------------------------------------------------------------------------- |
| code           | Integer | 0             | Platform response code. `0` means the request was forwarded successfully and an upstream response was received. |
| message        | String  | success       | Platform response message.                                                                                      |
| data           | Object  | -             | WhatsApp Calling permission result. Always check whether `data.error` is present.                               |

### data Object

| Parameter name    | Type          | Example value | Description                                                                                                                          |
| ----------------- | ------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| messaging_product | String        | whatsapp      | Messaging product. Fixed value: `whatsapp`.                                                                                          |
| permission        | Object        | -             | The user's call permission for the business phone number.                                                                            |
| actions           | Array[Object] | -             | Calling actions that are currently available, including their rate limits.                                                           |
| error             | Object        | -             | A business error returned by upstream WhatsApp. When present, no permission result was obtained even if the top-level `code` is `0`. |

### permission Object

| Parameter name  | Type    | Example value | Description                                                                                                                           |
| --------------- | ------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| status          | String  | permanent     | Call permission status: `no_permission` = no call permission; `temporary` = temporary permission; `permanent` = permanent permission. |
| expiration_time | Integer | 1796265392    | Expiry time of a temporary permission as a Unix timestamp in seconds. Returned only when `status` is `temporary`.                     |

### actions Array[Object]

| Parameter name     | Type          | Example value | Description                                                                                                   |
| ------------------ | ------------- | ------------- | ------------------------------------------------------------------------------------------------------------- |
| action_name        | String        | start_call    | Action name: `send_call_permission_request` = send a call permission request; `start_call` = initiate a call. |
| can_perform_action | Boolean       | true          | Whether the action can be performed now. Check this field before calling the action endpoint.                 |
| limits             | Array[Object] | -             | Rate limits for the action.                                                                                   |

### limits Array[Object]

| Parameter name | Type    | Example value | Description                                                                                |
| -------------- | ------- | ------------- | ------------------------------------------------------------------------------------------ |
| time_period    | String  | PT24H         | Rate-limit window in ISO 8601 duration format. `PT24H` means 24 hours; `P7D` means 7 days. |
| current_usage  | Integer | 0             | Number of times used in the current window.                                                |
| max_allowed    | Integer | 1             | Maximum number of times allowed in the current window.                                     |

### error Object

| Parameter name     | Type    | Example value                                                 | Description                                               |
| ------------------ | ------- | ------------------------------------------------------------- | --------------------------------------------------------- |
| message            | String  | Calling API not enabled...                                    | Upstream error description.                               |
| code               | Integer | 138000                                                        | Upstream WhatsApp error code.                             |
| type               | String  | OAuthException                                                | Upstream error type.                                      |
| error_subcode      | Integer | 2593051                                                       | Upstream error subcode.                                   |
| is_transient       | Boolean | false                                                         | Whether the error is transient.                           |
| error_user_title   | String  | Calling Not Enabled                                           | User-facing error title.                                  |
| error_user_msg     | String  | WhatsApp Cloud API Calling not enabled...                     | User-facing error message.                                |
| error_data.details | String  | WhatsApp Cloud API Calling not enabled for this phone number. | Error detail.                                             |
| fbtrace_id         | String  | AStVZK1G9Y57-z3B47ZUv1J                                       | Meta trace ID to provide to support when troubleshooting. |

## Response examples

### 1. Calling is not enabled

> A top-level `code` of `0` does not mean a permission result was returned. If `data.error` is present, enable Calling
> for the business phone number in WhatsApp Manager or through the Calling settings API.

```json
{
  "code": 0,
  "data": {
    "error": {
      "message": "Calling API not enabled. Enable calling for this phone number in WhatsApp Manager, or via the settings API.",
      "code": 138000,
      "type": "OAuthException",
      "error_data": {
        "messaging_product": "whatsapp",
        "details": "WhatsApp Cloud API Calling not enabled for this phone number."
      },
      "error_subcode": 2593051,
      "is_transient": false,
      "error_user_msg": "WhatsApp Cloud API Calling not enabled for this phone number.",
      "error_user_title": "Calling Not Enabled",
      "fbtrace_id": "AStVZK1G9Y57-z3B47ZUv1J"
    }
  },
  "message": "success"
}
```

### 2. The user has no permission and a permission request can be sent

```json
{
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "permission": {
      "status": "no_permission"
    },
    "actions": [
      {
        "action_name": "send_call_permission_request",
        "can_perform_action": true,
        "limits": [
          {
            "time_period": "PT24H",
            "current_usage": 0,
            "max_allowed": 1
          },
          {
            "time_period": "P7D",
            "current_usage": 0,
            "max_allowed": 2
          }
        ]
      }
    ]
  },
  "message": "success"
}
```

### 3. The user has permanent call permission

```json
{
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "permission": {
      "status": "permanent"
    },
    "actions": [
      {
        "action_name": "send_call_permission_request",
        "can_perform_action": true,
        "limits": [
          {
            "time_period": "PT24H",
            "current_usage": 0,
            "max_allowed": 1
          },
          {
            "time_period": "P7D",
            "current_usage": 0,
            "max_allowed": 2
          }
        ]
      },
      {
        "action_name": "start_call",
        "can_perform_action": true,
        "limits": [
          {
            "time_period": "PT24H",
            "current_usage": 0,
            "max_allowed": 100
          }
        ]
      }
    ]
  },
  "message": "success"
}
```

### 4. The user has no permission and the 24-hour request limit is reached

```json
{
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "permission": {
      "status": "no_permission"
    },
    "actions": [
      {
        "action_name": "send_call_permission_request",
        "can_perform_action": false,
        "limits": [
          {
            "time_period": "PT24H",
            "current_usage": 1,
            "max_allowed": 1
          },
          {
            "time_period": "P7D",
            "current_usage": 1,
            "max_allowed": 2
          }
        ]
      }
    ]
  },
  "message": "success"
}
```

### 5. The user has temporary call permission

```json
{
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "permission": {
      "status": "temporary",
      "expiration_time": 1796265392
    },
    "actions": [
      {
        "action_name": "send_call_permission_request",
        "can_perform_action": false,
        "limits": [
          {
            "time_period": "PT24H",
            "current_usage": 1,
            "max_allowed": 1
          },
          {
            "time_period": "P7D",
            "current_usage": 1,
            "max_allowed": 2
          }
        ]
      },
      {
        "action_name": "start_call",
        "can_perform_action": true,
        "limits": [
          {
            "time_period": "PT24H",
            "current_usage": 0,
            "max_allowed": 100
          }
        ]
      }
    ]
  },
  "message": "success"
}
```

## Response codes

| code      | message                                             | Meaning / resolution                                                                                                                       |
| --------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 0         | success                                             | Request processed. Check whether `data.error` is present and use `actions[].can_perform_action` to determine whether an action is allowed. |
| 1000~100X | Authentication failed                               | Authentication failed. See the API authentication section.                                                                                 |
| 9000      | Request parameter error                             | A required parameter is missing or invalid.                                                                                                |
| 9001      | System business error                               | System business error. Contact technical support.                                                                                          |
| 9002      | Phone number error                                  | Invalid phone number. Check the number and country/region code.                                                                            |
| 9003      | Customer APP does not exist / Status is unavailable | The application does not exist or is disabled.                                                                                             |
| 10003     | WhatsApp business phone is not bind app             | The WhatsApp business phone number is not bound to the application.                                                                        |
