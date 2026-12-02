# Business account (Username) management

Business account (Username) can be used to display business identity. Businesses can use a business account, but using a business account will not hide the business phone number in WhatsApp or WhatsApp Business client.

Across the entire WhatsApp system:

- One business account corresponds to a single business phone number.
- A phone number can only have one account at any time.
- Two WhatsApp phone numbers (including consumer or business numbers) cannot use the same account.

## Chat window display priority

When displaying business homepage information in the app chat window, the priority from high to low is as follows (business phone numbers are always displayed):

1. Saved contact name
2. Certified business name or official business account name
3. Account (Username)
4. Telephone number

## Business account format rules

Business accounts must follow the following rules:

- Can only contain English letters (a-z), numbers (0-9), periods (.) and underscore (\_) characters
- Non-English characters (such as ñ, é, ü) are not supported
- Must be between 3 and 35 characters in length
- Must contain at least one English letter (a-z, A-Z)
- May not begin or end with a period, or contain 2 periods in a row
- must not start with `www`
- Cannot end with a domain (such as `.com`, `.org`, `.net`, `.int`, `.edu`, `.gov`, `.mil`, `.us`, `.in`, `.html`, etc.)
- Ignore case when comparing accounts, but do not ignore periods and underscores
  - `myID` and `myid` are considered the same account
  - `myid`, `my.id`, `my_id` are regarded as different accounts

## Function

This API contains 4 interfaces:

```text
//Adopt or change business account
/api/wa/setUsername

// Get the current account
/api/wa/getUsername

// Get reserved account
/api/wa/suggestionsUsername

// Delete account
/api/wa/deleteUsername
```

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters

| Parameter name | Type   | Required | Example value                    | Description                                                                                                                     |
| -------------- | ------ | -------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| accessKey      | String | Yes      | fme2na3kdi3ki                    | User ID                                                                                                                         |
| ts             | String | Yes      | 1655710885431                    | The timestamp of the current request (milliseconds), the server allows the client to request a maximum time error of 60 seconds |
| bizType        | String | Yes      | 2                                | WhatsApp business type, fixed value `2`                                                                                         |
| action         | String | Yes      | mt                               | Business operation name                                                                                                         |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, see the authentication document                                                                  |

---

## Adopt or change business account

### Interface

- URL: `https://api2.nxcloud.com/api/wa/setUsername`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters

| Parameter name    | Type   | Required | Example value | Description                                      |
| ----------------- | ------ | -------- | ------------- | ------------------------------------------------ |
| appkey            | String | Yes      | xxx           | Apply appkey                                     |
| business_phone    | String | Yes      | xxx           | Merchant WhatsApp number (requires country code) |
| messaging_product | String | Yes      | whatsapp      | Fixed value `whatsapp`                           |
| username          | String | Yes      | nxclxxx       | Target business account                          |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "username": "xxx"
}
```

### Response results

| Parameters    | Description                  |
| ------------- | ---------------------------- |
| `code`        | Status code, 0 means success |
| `message`     | response message             |
| `data` object | Return data                  |

#### data object

| Parameters | Description                                                       |
| ---------- | ----------------------------------------------------------------- |
| `status`   | The status of the most recently requested account. Values can be: |

approved — The requested account has been approved and will be displayed to WhatsApp users once the account feature becomes available.
reserved — The requested account has been reserved and approved, but has not yet been displayed to WhatsApp users. Once this feature becomes available to everyone, it will be visible to WhatsApp users. |
| `error` | Error object. Failure scenario returns, common fields include `code`, `message`, `type`, `fbtrace_id`, `is_transient` |

### Response example

Success:

```json
{
  "code": 0,
  "data": {
    "status": "approved"
  },
  "message": "success"
}
```

Failure:

```json
{
  "code": 0,
  "data": {
    "error": {
      "code": 3.0,
      "message": "Authorization Error",
      "type": "OAuthException",
      "fbtrace_id": "AKCCGckqmBZdcdqdgCi71WI"
    }
  },
  "message": "success"
}
```

---

## Get the current account

Get the business account status or account information associated with the business phone number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/getUsername`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters

| Parameter name    | Type   | Required | Example value | Description                                      |
| ----------------- | ------ | -------- | ------------- | ------------------------------------------------ |
| appkey            | String | Yes      | xxx           | Apply appkey                                     |
| business_phone    | String | Yes      | xxx           | Merchant WhatsApp number (requires country code) |
| messaging_product | String | Yes      | whatsapp      | Fixed value `whatsapp`                           |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp"
}
```

### Response results

| Parameters    | Description                  |
| ------------- | ---------------------------- |
| `code`        | Status code, 0 means success |
| `message`     | response message             |
| `data` object | Return data                  |

#### data object

| Parameters | Description                             |
| ---------- | --------------------------------------- |
| `username` | Current valid business account          |
| `status`   | status — Account status. Values can be: |

approved — The account has been approved and is visible to WhatsApp users.
reserved — The account is reserved for business phone numbers but is not visible to WhatsApp users. Once account functionality is available to everyone, the account will become visible. |

### Response example

Account has been set up:

```json
{
  "code": 0,
  "data": {
    "username": "nxcxxx",
    "status": "approved"
  },
  "message": "success"
}
```

No account set up:

```json
{
  "code": 0,
  "data": {},
  "message": "success"
}
```

---

## Get reserved account

Get the list of accounts that have been reserved for the current business portfolio.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/suggestionsUsername`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`
- action: `suggestionsUsername`

### body parameters

| Parameter name    | Type   | Required | Example value | Description                                      |
| ----------------- | ------ | -------- | ------------- | ------------------------------------------------ |
| appkey            | String | Yes      | xxx           | Apply appkey                                     |
| business_phone    | String | Yes      | xxx           | Merchant WhatsApp number (requires country code) |
| messaging_product | String | Yes      | whatsapp      | Fixed value `whatsapp`                           |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp"
}
```

### Response results

| Parameters    | Description                  |
| ------------- | ---------------------------- |
| `code`        | Status code, 0 means success |
| `message`     | response message             |
| `data` object | Return data                  |

#### data object

| Parameters             | Description                             |
| ---------------------- | --------------------------------------- |
| `username_suggestions` | Reserved account candidate list (array) |
| `error`                | Error object. Failure scenario return   |

### Response example

```json
{
  "code": 0,
  "data": {
    "username_suggestions": ["nxcxxx", "nxcxxxt", "nxaxxxx", "nxcxxxxd"]
  },
  "message": "success"
}
```

---

## Delete account

Delete the business account associated with the business phone number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/deleteUsername`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`
- action: `deleteUsername`

### body parameters

| Parameter name    | Type   | Required | Example value | Description                                      |
| ----------------- | ------ | -------- | ------------- | ------------------------------------------------ |
| appkey            | String | Yes      | xxx           | Apply appkey                                     |
| business_phone    | String | Yes      | xxx           | Merchant WhatsApp number (requires country code) |
| messaging_product | String | Yes      | whatsapp      | Fixed value `whatsapp`                           |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp"
}
```

### Response results

| Parameters    | Description                  |
| ------------- | ---------------------------- |
| `code`        | Status code, 0 means success |
| `message`     | response message             |
| `data` object | Return data                  |

#### data object

| Parameters | Description                                                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------------------------------- |
| `success`  | Boolean value. If the account is successfully deleted, this value will be set to true, otherwise it will be set to false. |
| `error`    | Error object. Failure scenario returns, common fields include `code`, `message`, `type`, `fbtrace_id`, `is_transient`     |

### Response example

```json
{
  "code": 0,
  "data": {
    "success": true
  },
  "message": "success"
}
```

## Response code description

| code      | message                                             | description                                                                                |
| --------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 0         | success                                             | The request has been accepted; if `data.error` is not empty, it will be treated as failure |
| -1        | failure                                             | System exception                                                                           |
| 1000~100X | Authentication issues                               | See the authentication document for details                                                |
| 9000      | Parameter exception                                 | Parameter missing or wrong format                                                          |
| 9001      | System business error                               | Business processing exception                                                              |
| 9002      | Wrong business phone number                         | Please confirm whether `business_phone` is valid                                           |
| 10003     | This WhatsApp number is not bound to an application | Please complete the binding of the application and number first                            |

## Notes on docking

1. The core input parameter is `business_phone`, and the remaining parameters are transparently transmitted using `map body`.
2. When adopting or changing an account, `username` is required.
3. Suggested success judgment conditions:
   - `code == 0`
   - and `data.error` does not exist.
4. `code == 0` only means that the gateway/service request is successful, but does not mean that the downstream business must be successful. You need to check `data.error`.

## Appendix webhook

Apply webhook to listen for events business_username_updates

### This webhook will be triggered when the business account status changes.

- username — the account whose status has changed. Omitted if status is set to deleted.
- status — The value can be:

1. approved — Indicates that the account has been approved and is visible to WhatsApp users. Fires when the account's status changes from reserved to approved, or when the account is changed via the WhatsApp Business app.
2. deleted — Indicates that the account has been deleted through the WhatsApp Business app.
3. reserved — Indicates that the account is reserved for business phone numbers but is not visible to WhatsApp users. Once account functionality is available to everyone, the account will become visible.

```json
{
  "field": "business_username_updates",
  "value": {
    "business_phone": "xxx",
    "display_phone_number": "xxx",
    "status": "approved",
    "time": 1780275371,
    "username": "xxx",
    "wabaId": "xxx"
  }
}
```
