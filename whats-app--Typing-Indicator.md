# Access the "typing" prompt (Typing Indicator)

Ability to trigger WhatsApp "typing" prompt via API.
When a message is received and the webhook indicates that an upstream message receipt has been received, you can use the message.id value to mark the message as read and display a "typing" prompt so that WhatsApp users know you are preparing a reply. This is good practice if you need a few seconds to reply.

<img width="300" height="88" alt="Example of the WhatsApp typing indicator, first view" src="https://github.com/user-attachments/assets/6500c718-11ad-4714-ab10-53b26e567005" />
<img width="300" height="80" alt="Example of the WhatsApp typing indicator, second view" src="https://github.com/user-attachments/assets/be26a0b3-a17a-4f56-8cbc-2ae5f0676050" />

The "typing" prompt will turn off after you reply or after 25 seconds, whichever occurs first. To avoid a bad user experience, only show the "typing" prompt when you're about to respond.

- URL: `https://api2.nxcloud.com/api/wa/typingIndicator`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### Header parameters

| Parameter name | Type   | Required | Example value                    | Description                                                                                                                     |
| -------------- | ------ | -------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| accessKey      | String | Yes      | fme2na3kdi3ki                    | User ID                                                                                                                         |
| ts             | String | Yes      | 1655710885431                    | The timestamp of the current request (milliseconds), the server allows the client to request a maximum time error of 60 seconds |
| bizType        | String | Yes      | 2                                | WhatsApp business type, fixed value `2`                                                                                         |
| action         | String | Yes      | read                             | WhatsApp business operation, fixed value `read`                                                                                 |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, see the authentication document                                                                  |

### Body parameters

| Parameter name        | Type   | Required | Example value                                                  | Description                                          |
| --------------------- | ------ | -------- | -------------------------------------------------------------- | ---------------------------------------------------- |
| appkey                | String | Yes      | xxx                                                            | Apply appkey                                         |
| messaging_product     | String | Yes      | whatsapp                                                       | Messaging channel, fixed value `whatsapp`            |
| business_phone        | String | Yes      | xxx                                                            | Merchant mobile phone number (requires country code) |
| status                | String | Yes      | read                                                           | Fixed value `read`                                   |
| message_id            | String | Yes      | wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjkzRjVGODY0OTJCQzM5QzQ1MgA= | Incoming message ID (incoming message id)            |
| typing_indicator      | Object | Yes      | `{"type":"text"}`                                              | Input prompt object                                  |
| typing_indicator.type | String | Yes      | text                                                           | Fixed value `text`                                   |

## Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "status": "read",
  "message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjkzRjVGODY0OTJCQzM5QzQ1MgA=",
  "typing_indicator": {
    "type": "text"
  }
}
```

## Response parameters

| Parameter name | Type       | Description                                            |
| -------------- | ---------- | ------------------------------------------------------ |
| code           | Integer    | Result encoding                                        |
| data           | JsonObject | Request results (may contain downstream error objects) |
| message        | String     | Request result description                             |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "success": true
  },
  "message": "success"
}
```

### Error case 1: message_id is invalid

```json
{
  "code": 0,
  "data": {
    "error": {
      "code": 100.0,
      "message": "(#100) Invalid parameter",
      "type": "OAuthException",
      "fbtrace_id": "APoPA639oqWRwvF3dFSQsUz",
      "error_data": {
        "messaging_product": "whatsapp",
        "details": "Please check the message ID you have provided."
      }
    }
  },
  "message": "success"
}
```

### Error case 2: message_id is an outbound message (not inbound)

```json
{
  "code": 0,
  "data": {
    "error": {
      "code": 100.0,
      "message": "(#100) Invalid parameter",
      "type": "OAuthException",
      "fbtrace_id": "A9PTrNfMQxS6EZ8uUlxAAey",
      "error_data": {
        "messaging_product": "whatsapp",
        "details": "Message supplied to mark message as read API with message ID: wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjkzRjVGODY0OTJCQzM5QzQ1MgA= is outgoing. Please use an incoming message ID."
      }
    }
  },
  "message": "success"
}
```

### Failure example: parameter error

```json
{
  "code": 9000,
  "data": null,
  "message": "Invalid parameter (typing_indicator.type must be 'text')"
}
```

### Failure example: System failure

```json
{
  "code": -1,
  "message": "failure",
  "data": null
}
```

## Response code description

| code      | message                                              | solution                                                                                                      |
| --------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 0         | success                                              | The request was successful. If `data.error` is not empty, please follow the downstream error handling         |
| -1        | failure                                              | System abnormality, please contact technical personnel to troubleshoot                                        |
| 1000~100X | Authentication issues                                | See the API authentication section for details                                                                |
| 9000      | Parameter exception                                  | Parameters are missing or in wrong format, please check required parameters and fixed values                  |
| 9001      | System business error                                | Please contact technical personnel to troubleshoot the problem                                                |
| 9002      | Wrong merchant mobile number                         | Please confirm whether the merchant number belongs to WhatsApp number                                         |
| 10003     | This WhatsApp number is not bound to the application | Please contact the sales personnel to handle the binding operation of the application and mobile phone number |

## Notes on docking

1. `status` must pass `read`.
2. `typing_indicator` must be passed, and `typing_indicator.type` must be `text`.
3. `message_id` must be the **inbound message ID**, and the outbound message ID will trigger the downstream `Invalid parameter`.
4. It is recommended that the conditions for determining business success are:
   - `code == 0`
   - and `data.error` does not exist.
