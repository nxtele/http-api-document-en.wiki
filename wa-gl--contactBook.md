# Address book entry

Use the Address Book API to get or delete a specific user's entry from the address book.

Once deleted, the user's phone number and BSUID will no longer be included in the webhook payload for any business phone number in the business portfolio unless the phone number is in a 30-day cache or a new interaction triggers a new address book entry.

## Interface list

| Function                    | URL                         | Content-Type       |
| --------------------------- | --------------------------- | ------------------ |
| Get the address book entry  | `/api/wa/getContactBook`    | `application/json` |
| Delete a contact book entry | `/api/wa/deleteContactBook` | `application/json` |

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### Header parameters

| Parameter name | Type   | Required | Example value                    | Description                                                                                                                     |
| -------------- | ------ | -------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| accessKey      | String | Yes      | fme2na3kdi3ki                    | User ID                                                                                                                         |
| ts             | String | Yes      | 1655710885431                    | The timestamp of the current request (milliseconds), the server allows the client to request a maximum time error of 60 seconds |
| bizType        | String | Yes      | 2                                | WhatsApp business type, fixed value `2`                                                                                         |
| action         | String | Yes      | mt                               | WhatsApp business operation, fixed value `mt`                                                                                   |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, see the authentication document                                                                  |

### Get address book entries

- URL: `https://api2.nxcloud.com/api/wa/getContactBook`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### Body parameters

| Parameter name    | Type   | Required | Example value | Description                                          |
| ----------------- | ------ | -------- | ------------- | ---------------------------------------------------- |
| appkey            | String | Yes      | xxx           | Apply appkey                                         |
| business_phone    | String | Yes      | xxx           | Merchant mobile phone number (requires country code) |
| messaging_product | String | Yes      | whatsapp      | Messaging channel, fixed value `whatsapp`            |
| bsuid             | String | Yes      | CN.xxx        | BSUID of the address book entry to be queried        |

## BSUID rules

1. Must use standard BSUID format, for example: `US.13491208655302741918`.
2. The BSUID must belong to the same business portfolio as the business phone number.
3. Parent BSUID is not supported.

## Request example

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "bsuid": "CN.xxx"
}
```

## Response parameters

| Parameter name | Type        | Description                                           |
| -------------- | ----------- | ----------------------------------------------------- |
| code           | Integer     | Result encoding                                       |
| data           | data Object | request result (may contain downstream error objects) |
| message        | String      | Request result description                            |

### data Object

| Parameter name | Type          | Description                  |
| -------------- | ------------- | ---------------------------- |
| contacts       | Array[Object] | List of address book entries |

### contacts Object

| Parameter name | Type    | Description                                                                                                            |
| -------------- | ------- | ---------------------------------------------------------------------------------------------------------------------- |
| bsuid          | String  | BSUID of the address book entry to be queried                                                                          |
| present        | Boolean | Set to true if the phone number exists in the contact list for the specified BSUID; set to false if no entry is found. |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "contacts": [
      {
        "bsuid": "CN.xxx",
        "present": true
      }
    ]
  },
  "message": "success"
}
```

### Delete address book entry

- URL: `https://api2.nxcloud.com/api/wa/deleteContactBook`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`
-

### Body parameters

| Parameter name    | Type   | Required | Example value      | Description                                          |
| ----------------- | ------ | -------- | ------------------ | ---------------------------------------------------- |
| appkey            | String | Yes      | xxx                | Apply appkey                                         |
| business_phone    | String | Yes      | xxx                | Merchant mobile phone number (requires country code) |
| messaging_product | String | Yes      | whatsapp           | Messaging channel, fixed value `whatsapp`            |
| bsuid             | String | Yes      | CN.736657536200390 | The BSUID of the address book entry to be deleted    |

## BSUID rules

1. Must use standard BSUID format, for example: `US.13491208655302741918`.
2. The BSUID must belong to the same business portfolio as the business phone number.
3. Parent BSUID is not supported.

## Request example

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "bsuid": "CN.736657536200390"
}
```

## Response parameters

| Parameter name | Type        | Description                                           |
| -------------- | ----------- | ----------------------------------------------------- |
| code           | Integer     | Result encoding                                       |
| data           | data Object | request result (may contain downstream error objects) |
| message        | String      | Request result description                            |

### data Object

| Parameter name | Type         | Description                                                                                                              |
| -------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------ |
| success        | Boolean      | Set to `true` if the request is processed successfully                                                                   |
| deleted        | Boolean      | - if the address book entry exists and was deleted: `true` - if the entry with the specified BSUID is not found: `false` |
| error          | error Object | error description                                                                                                        |

## Response example

### Success Example

```json
{
  "code": 0,
  "data": {
    "deleted": true,
    "success": true,
    "messaging_product": "whatsapp"
  },
  "message": "success"
}
```

### Example of request failure: bsuid is incorrect

```json
{
  "code": 0,
  "data": {
    "error": {
      "code": 2.0,
      "message": "Service temporarily unavailable",
      "type": "FacebookApiException",
      "is_transient": true,
      "fbtrace_id": "APrUkLmuDDFiCMKWx0cZK-y"
    }
  },
  "message": "success"
}
```

### Failure example: wrong parameter (missing bsuid)

```json
{
  "code": 9000,
  "data": null,
  "message": "bsuid not null"
}
```

## Response code description

| code      | message                                             | description                                                                                                   |
| --------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 0         | success                                             | The request has been accepted by the server. If `data.error` is not empty, please handle the downstream error |
| -1        | failure                                             | System exception                                                                                              |
| 1000~100X | Authentication issues                               | See the API authentication section for details                                                                |
| 9000      | Parameter exception                                 | Parameter missing or format error                                                                             |
| 9001      | System business error                               | Please contact technical personnel for troubleshooting                                                        |
| 9002      | Wrong merchant mobile number                        | Please confirm whether the merchant number belongs to WhatsApp number                                         |
| 10003     | This WhatsApp number is not bound to an application | Please complete the binding of the application and number first                                               |

## Notes on docking

1. This interface is the interface for deleting address book entries. It is currently called by POST.
2. `bsuid` is required. If it is not passed, a parameter error will be returned.
3. Suggested business success criteria:
   - `code == 0`
   - and `data.error` does not exist
4. `deleted=false` and `success=true` means that the request was successful but the deletable entry was not hit.
