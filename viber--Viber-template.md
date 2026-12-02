# Viber Message Template

Manage the creation, querying, and deletion of Viber message templates, as well as language list queries, through the API. Templates are used for Viber notification messages and verification code messages that require pre-approval. Once a template is approved, it can be referenced by `templateId` in the Viber message sending interface.

## API overview

- **Request Method**: `POST`
- **Content-Type**：`application/json`
- **Interface Domain Name**: `https://api2.nxcloud.com`

### Workflow

1. Call "Get Message Template Language List" to confirm the available language codes.
2. Call "Create Message Template" to submit the template content, variable definitions, and variable examples.
3. The template enters Viber's official review process, with the initial status being "PENDING."
4. Obtain the review results through the "Query Message Template" or the template review callback.
5. Once the template status is "APPROVED," use `templateId`, `templateParams`, and `templateLang` in the "Send Viber Message" interface to send template messages.

## Endpoints

This API contains 4 interfaces:
|Endpoints|Request Path| action |
| ---------------- | --------------------------------- | ---------------- |
|Create message template| `/api/viber/template/create` | `templateCreate` |
|Query message templates| `/api/viber/template/get` | `templateGet` |
|Delete message template| `/api/viber/template/delete` | `templateDelete` |
|Get template languages| `/api/viber/template/getLangList` | `templateLang` |

## Authentication

For authentication rules, please refer to: [API Interface Call Agreement](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

### Header Parameters (Common to Four Interfaces)

| Parameter | Type   | Required | Example                          | Description                                                                                           |
| --------- | ------ | -------- | -------------------------------- | ----------------------------------------------------------------------------------------------------- |
| accessKey | String | Yes      | fme2na3kdi3ki                    | User Identity                                                                                         |
| ts        | String | Yes      | 1655710885431                    | Current request timestamp (milliseconds); the server allows a maximum deviation of 60 seconds         |
| bizType   | String | Yes      | 7                                | Viber business type, fixed value `7`                                                                  |
| action    | String | Yes      | templateCreate                   | Business Operation ID                                                                                 |
| sign      | String | Yes      | 6e9506557d1f289501d333ee2c365826 | Signature, [Signature Algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

---

## 1. Create a message template

- **URL**：`https://api2.nxcloud.com/api/viber/template/create`
- **action**：`templateCreate`

> After submission, the template enters Viber's official review process, with the initial status being `PENDING`. The review result is notified via a callback (`APPROVED` / `DECLINED`).

### Use cases

- **OTP**: Used for one-time verification codes, login verification, payment verification, and other strong identity verification scenarios.
- **Transactional**: Used for transactional messages such as order notifications, logistics notifications, account change reminders, and service status notifications.

### Creation rules

- `category` only supports `OTP` and `Transactional`, and is case-sensitive. Passing in other forms such as `otp` and `transactional` will return error code `11012`.
- `locales` currently only supports the submission of content in 1 language. If you need multilingual templates, please create separate templates for each language.
- Template variables use double curly bracket format, such as `{{pin}}` and `{{user_name}}`.
- All variables declared in `params` must appear in `locales.template`; all variables in the template content must also be declared in `params`.
- `varExample` is used to assist Viber's official review. The variable name must correspond one-to-one with `params.name`.
- When the static template does not contain variables, both `params` and `varExample` are passed as empty arrays `[]`.
- When `category=OTP`, the template variable must contain `{{pin}}`, and the corresponding definition and example must be provided in `params` and `varExample`.
- It is not recommended to place variables at the end of template text; some template content rules will reject text with a placeholder as the last word.

### Request parameters

| Parameter  | Type            | Required | Example       | Description                                                                                                                        |
| ---------- | --------------- | -------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| appkey     | String          | Yes      | pem28kje      | Application appkey, used to identify the customer application and vendor service_id                                                |
| category   | String          | Yes      | Transactional | Template Type: `OTP` (Verification Code)/`Transactional`                                                                           |
| params     | Array\<Object\> | Yes      | See below.    | Dynamic parameter list. For static templates (without variables), pass an empty array `[]`. Maximum of 5 parameters.               |
| locales    | Array\<Object\> | Yes      | See below.    | Language and template content. Currently, only 1 item is supported.                                                                |
| varExample | Array\<Object\> | Yes      | See below.    | List of variable examples, corresponding one-to-one with `params`. Static templates pass an empty array `[]`, with a maximum of 5. |

#### Params Element Structure

| Parameter | Type   | Required | Example | Description                                                                                                                                                |
| --------- | ------ | -------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name      | String | Yes      | pin     | Variable name, maximum 50 characters. When category=OTP, a variable named pin must be defined in params, and {{pin}} must be included in locales.template. |
| type      | String | Yes      | TEXT    | Variable data type, currently fixed as "TEXT"                                                                                                              |

#### Structure of the locales element

| Parameter | Type   | Required | Example               | Description                                                                                                                     |
| --------- | ------ | -------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| lang      | String | Yes      | en                    | For the Viber template language code, please use the lang value returned by the "Get Message Template Language List" interface. |
| template  | String | Yes      | Your code is {{pin}}. | Template content (including placeholders), length 1–875 characters                                                              |

#### varExample Element Structure

| Parameter | Type   | Required | Example | Description                                                                            |
| --------- | ------ | -------- | ------- | -------------------------------------------------------------------------------------- |
| name      | String | Yes      | pin     | The variable name must match the "name" in "params" and must be 50 characters or less. |
| example   | String | Yes      | 123456  | Sample value of the variable, used to assist in review, up to 100 characters           |

### Request example

#### Create a single-variable template:

Notification template for single dynamic fields such as verification codes, order numbers, and amounts. In the example, `pin` appears in `params`, `locales.template`, and `varExample`.

```json
{
  "appkey": "pem28kje",
  "category": "OTP",
  "params": [
    {
      "name": "pin",
      "type": "TEXT"
    }
  ],
  "locales": [
    {
      "lang": "en",
      "template": "Your verification code is {{pin}}. Do not share it with anyone."
    }
  ],
  "varExample": [
    {
      "name": "pin",
      "example": "123456"
    }
  ]
}
```

#### Create a multivariate template

Suitable for templates that require the simultaneous replacement of multiple fields such as usernames, verification codes, and order numbers. Each variable requires a variable declaration and a review example.

```json
{
  "appkey": "rBzPWOjN",
  "category": "OTP",
  "params": [
    {
      "name": "user_name",
      "type": "TEXT"
    },
    {
      "name": "pin",
      "type": "TEXT"
    }
  ],
  "locales": [
    {
      "lang": "en",
      "template": "Hello {{user_name}}. Your pin is {{pin}}.Viber teams"
    }
  ],
  "varExample": [
    {
      "name": "user_name",
      "example": "John"
    },
    {
      "name": "pin",
      "example": "12345"
    }
  ]
}
```

#### Static Template (No Variables):

Suitable for notifications with fixed content, such as shipping instructions, service notifications, or reminders with fixed text. Static templates still need to submit `locales`, but `params` and `varExample` should be passed as empty arrays.

```json
{
  "appkey": "pem28kje",
  "category": "Transactional",
  "params": [],
  "locales": [
    {
      "lang": "en",
      "template": "Your order has been shipped and will arrive within 3 business days."
    }
  ],
  "varExample": []
}
```

### Response parameters

| Parameter  | Type            | Description                                                                      |
| ---------- | --------------- | -------------------------------------------------------------------------------- |
| templateId | String          | Unique template ID, used for subsequent queries / deletions / message deliveries |
| category   | String          | Template Type: `OTP` / `Transactional`                                           |
| status     | String          | Template status: `PENDING`/ `APPROVED`/ `DECLINED`                               |
| params     | Array\<Object\> | Dynamic Parameter List (`name`, `type`)                                          |
| locales    | Array\<Object\> | List of languages and template content (`lang`, `template`)                      |
| varExample | Array\<Object\> | List of variable examples (`name`, `example`)                                    |

### Segment State Description

| State    | Meaning      | Description                                                                   |
| -------- | ------------ | ----------------------------------------------------------------------------- |
| PENDING  | Under review | The template has been submitted for Viber review and cannot yet be sent.      |
| APPROVED | Approved     | The template can be sent using the `templateId` returned by the creation API. |
| DECLINED | Rejected     | Adjust the content based on the rejection reason and submit a new template.   |

### Response examples

#### Single-variable template created successfully:

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c",
    "category": "OTP",
    "status": "PENDING",
    "params": [{ "name": "pin", "type": "TEXT" }],
    "locales": [
      {
        "lang": "en",
        "template": "Your verification code is {{pin}}. Do not share it with anyone."
      }
    ],
    "varExample": [{ "name": "pin", "example": "123456" }]
  },
  "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

#### Simple template created successfully:

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "templateId": "a22decc7-8b47-47d3-a586-75ecf0cdbdbd",
    "category": "Transactional",
    "status": "PENDING",
    "params": [],
    "locales": [
      {
        "lang": "en",
        "template": "Your order has been shipped."
      }
    ],
    "varExample": []
  },
  "traceId": "2abaa57160794a25adcb1fc607ddc9b9"
}
```

#### Failed to create missing variable:

A similar error is returned when the placeholders in the template body do not match the `params` declaration. Please check that the variable names, case, and number are exactly the same.

```json
{
  "code": 11011,
  "message": "Viber template api error: Parameters in the text doesn't match specified parameters",
  "traceId": "9dfcd0a71f134292a612db155bdf6d8f"
}
```

#### Template content is unreasonable

When the template content does not comply with Viber's official rules, the specific reason for the error will be returned. Please adjust the text according to the error message and submit it again.

```json
{
  "code": 11011,
  "message": "Viber template api error: Last word in the template text cannot be a placeholder",
  "traceId": "f4c53fae86b748e4befccd250bdf97c6"
}
```

## 2. Search message templates

- **URL**：`https://api2.nxcloud.com/api/viber/template/get`
- **action**：`templateGet`

> Query template details and the current review status based on the `templateId`. The template status is updated asynchronously through the Viber review callback, and there may be a brief delay.

### Query behavior

- After creating a template, it is recommended to save the `templateId` in the response for subsequent queries, deletions, and message delivery.
- The query interface returns the current template content, variable definitions, variable examples, and review status.
- If the template still shows as "PENDING," it means that Viber's official review is not yet complete. You can check again later or wait for the review callback.
- If the template is `DECLINED`, please adjust the template content based on the callback or error message and recreate it.

### Request parameters

| Parameter  | Type   | Required | Example                              | Description                                                                 |
| ---------- | ------ | -------- | ------------------------------------ | --------------------------------------------------------------------------- |
| appkey     | String | Yes      | pem28kje                             | Application AppKey                                                          |
| templateId | String | Yes      | gef11yb2-9c7e-4b7a-958d-961b8f03db4c | Template ID, obtained from the `templateId` field of the interface response |

### Request example

```json
{
  "appkey": "pem28kje",
  "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c"
}
```

### Response parameters

| Parameter  | Type            | Description                                                                      |
| ---------- | --------------- | -------------------------------------------------------------------------------- |
| templateId | String          | Unique template ID, used for subsequent queries / deletions / message deliveries |
| category   | String          | Template Type: `OTP` / `Transactional`                                           |
| status     | String          | Template status: `PENDING`/ `APPROVED`/ `DECLINED`                               |
| params     | Array\<Object\> | Dynamic Parameter List (`name`, `type`)                                          |
| locales    | Array\<Object\> | List of languages and template content (`lang`, `template`)                      |
| varExample | Array\<Object\> | List of variable examples (`name`, `example`)                                    |

### Response examples

#### Query Successfully

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c",
    "category": "Transactional",
    "status": "APPROVED",
    "params": [{ "name": "pin", "type": "TEXT" }],
    "locales": [
      {
        "lang": "en",
        "template": "Your verification code is {{pin}}. Do not share it with anyone."
      }
    ],
    "varExample": [{ "name": "pin", "example": "123456" }]
  },
  "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

#### Query failed

When `templateId` does not exist, has been deleted, or does not belong to the current `appkey`, a "template does not exist" error may be returned.

```json
{
  "code": 11011,
  "message": "Viber template api error: template not found or deleted",
  "traceId": "01d979456a494cc09ebfbc6e77b5a7a2"
}
```

---

## 3. Delete message template

- **URL**：`https://api2.nxcloud.com/api/viber/template/delete`
- **action**：`templateDelete`

> **Note**: The deletion operation is **permanently irreversible**. Once a template with the "APPROVED" status is deleted, it can no longer be used for message distribution. Please proceed with caution.

### Deletion behavior

- Before deleting the template, please confirm that the `templateId` is no longer referenced in the business system.
- After deletion, sending messages using this template ID will fail.
- To restore the same text, you need to recreate the template and wait for approval. The new template will generate a new `templateId`.
- It is recommended to delete only templates that were created by mistake, are no longer in use, or have been rejected after review.

### Request parameters

| Parameter  | Type   | Required | Example                              | Description                                                                 |
| ---------- | ------ | -------- | ------------------------------------ | --------------------------------------------------------------------------- |
| appkey     | String | Yes      | pem28kje                             | Application AppKey                                                          |
| templateId | String | Yes      | gef11yb2-9c7e-4b7a-958d-961b8f03db4c | Template ID, obtained from the `templateId` field of the interface response |

### Request example

```json
{
  "appkey": "pem28kje",
  "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c"
}
```

### Response parameters

| Parameter | Type    | Description                                                |
| --------- | ------- | ---------------------------------------------------------- |
| code      | Integer | code=0 Deletion successful. Other values indicate failure. |
| message   | String  | Success/Specific Reason for Failure                        |

### Response examples

#### Delete successful

```json
{
  "code": 0,
  "message": "Success",
  "traceId": "7425eff2d99042c2bc38f827ef297c1f"
}
```

#### Deletion failed -- Template does not exist

```json
{
  "code": 11011,
  "message": "Viber template api error: TemplateNotFound",
  "traceId": "3efa19451f8d47cc8e523de94b965a88"
}
```

---

## 4. Get the list of message template languages

- **URL**：`https://api2.nxcloud.com/api/viber/template/getLangList`
- **action**：`templateLang`

> Query the language codes that can be used when creating templates and sending template messages. When creating a template, `locales.lang` needs to use the `lang` value returned by this interface.

### Instructions for Use

- This interface does not require a Body parameter; simply pass an empty JSON object.
- The returned `lang` is used to create the template's `locales.lang`, and is also used as `messageData.templateLang` when sending messages.
- Templates need to be created separately for different languages; the current creation interface only supports 1 `locale` at a time.

### Request parameters

{}

### Request example

```json
{}
```

### Response parameters

| Parameter | Type          | Description                                             |
| --------- | ------------- | ------------------------------------------------------- |
| code      | Integer       | code=0 Query successful. Other values indicate failure. |
| message   | String        | Success/Specific Reason for Failure                     |
| data      | Array<Object> | List of Supported Template Languages                    |

#### Data element structure

| Parameter | Type   | Description                                                                                     |
| --------- | ------ | ----------------------------------------------------------------------------------------------- |
| name      | String | Full name of language                                                                           |
| lang      | String | Language abbreviation. This value is used for creating templates and sending template messages. |

### Response examples

```json
{
  "code": 0,
  "message": "Success",
  "data": [
    {
      "name": "English",
      "lang": "en"
    },
    {
      "name": "Arabic",
      "lang": "ar"
    },
    {
      "name": "Bulgarian",
      "lang": "bg"
    },
    {
      "name": "Croatian",
      "lang": "hr"
    },
    {
      "name": "Czech",
      "lang": "cs"
    },
    {
      "name": "Danish",
      "lang": "da"
    },
    {
      "name": "German",
      "lang": "de"
    },
    {
      "name": "Greek",
      "lang": "el"
    },
    {
      "name": "Spanish",
      "lang": "es"
    },
    {
      "name": "Finnish",
      "lang": "fi"
    },
    {
      "name": "French",
      "lang": "fr"
    },
    {
      "name": "Hebrew",
      "lang": "he"
    },
    {
      "name": "Burmese",
      "lang": "my"
    },
    {
      "name": "Hungarian",
      "lang": "hu"
    },
    {
      "name": "Indonesian",
      "lang": "id"
    },
    {
      "name": "Italian",
      "lang": "it"
    },
    {
      "name": "Norwegian",
      "lang": "nb"
    },
    {
      "name": "Dutch",
      "lang": "nl"
    },
    {
      "name": "Polish",
      "lang": "pl"
    },
    {
      "name": "Portuguese(Portugal)",
      "lang": "pt"
    },
    {
      "name": "Portuguese (Brazil)",
      "lang": "br"
    },
    {
      "name": "Romanian",
      "lang": "ro"
    },
    {
      "name": "Russian",
      "lang": "ru"
    },
    {
      "name": "Slovak",
      "lang": "sk"
    },
    {
      "name": "Serbian",
      "lang": "sr"
    },
    {
      "name": "Swedish",
      "lang": "sv"
    },
    {
      "name": "Thai",
      "lang": "th"
    },
    {
      "name": "Turkish",
      "lang": "tr"
    },
    {
      "name": "Ukrainian",
      "lang": "uk"
    },
    {
      "name": "Vietnamese",
      "lang": "vi"
    },
    {
      "name": "Persian",
      "lang": "fa"
    },
    {
      "name": "Belarusian",
      "lang": "be"
    },
    {
      "name": "Japanese",
      "lang": "ja"
    }
  ],
  "traceId": "9b626ba9de6045fcb47376e0ee9fa8d4"
}
```

## Response codes

The interface uniformly returns `code`, `message`, and `traceId`. When troubleshooting issues, please prioritize determining the error type based on the `code` and provide the `traceId` when contacting technical support.

| code         | message                                             | Solution                                                                              |
| ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 0            | Success                                             | —                                                                                     |
| -1           | Failure                                             | Please contact a technician to troubleshoot the issue.                                |
| 1000 ～ 100X | Authentication failed                               | See the API Authentication section for details.                                       |
| 9000         | Request parameter error                             | Parameter missing or invalid. Check required parameters.                              |
| 9001         | System business error                               | System business error. Please contact technical support.                              |
| 9003         | Customer APP does not exist / Status is unavailable | Application status is abnormal. Please contact the business personnel for resolution. |
| 11010        | Viber template auth error                           | Please contact technical personnel to check the configuration                         |
| 11011        | Viber template api error: {0}                       | Please contact a technician                                                           |
| 11012        | Template category must be 'OTP' or 'Transactional'  | Invalid category. Only `OTP` / `Transactional` are supported.                         |
| 11013        | Viber customer app config error                     | The application configuration corresponding to the appkey is incorrect                |
| 11014        | Do not support template maintenance                 | Template maintenance feature not supported                                            |

---

## FAQ

### 1. Can the template be issued immediately after it has been successfully created?

No. Successful creation only indicates that the template has entered the review process, and its status is usually `PENDING`. The template can only be used in the message sending interface once its status changes to "APPROVED."

### 2. How do `params`, `locales.template`, and `varExample` correspond to each other?

The three are linked by variable names. For example, if the template content contains `{{pin}}`, then `params` must contain `"name": "pin"`, and `varExample` must also contain `"name": "pin"`. Variable names should be exactly the same, including case and underscores.

### 3. Do static templates need to pass `params` and `varExample`?

The field needs to be passed, but the value is an empty array `[]`. Do not omit the field.

### 4. How is `br` used in the query language list?

The `lang` value returned by the language list is the value available for the interface input parameter. When creating a Portuguese (Brazil) template, use the `br` returned by the interface.

### 5. Can I modify the original template after the template review is rejected?

The current interface does not provide the ability to update templates. Please adjust the content according to the reason for rejection, then call the creation interface again to submit the new template.

## Appendix: Instructions for Distributing Templates

Once the template has been approved (`APPROVED`), it can be used in the [Send Viber Message](https://github.com/nxtele/http-api-document-en/wiki/viber--Viber-API-mt) interface:

- Enter `templateId` in `messageData.templateId`
- Fill in the actual values of the template variables in `messageData.templateParams`
- Enter the language code in `messageData.templateLang`

```json
{
  "appkey": "pem28kje",
  "phone": "791xxxxxxx30",
  "functionType": "text",
  "messageData": {
    "rateType": "Transactional",
    "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c",
    "templateParams": {
      "pin": "123456"
    },
    "templateLang": "en"
  }
}
```

## Appendix: Template Review Callback

After the template is submitted, Viber will notify you of the review result via a callback. The callback parameters are described below:

| Field      | Type    | Description                                                                                    |
| ---------- | ------- | ---------------------------------------------------------------------------------------------- |
| status     | String  | Template Status: PENDING / APPROVED / DECLINED                                                 |
| type       | Integer | Event Type: `1002` (Successfully submitted and queued) / `1000` (Approved) / `1001` (Rejected) |
| timestamp  | Long    | Event Timestamp (milliseconds)                                                                 |
| templateId | String  | Template UUID                                                                                  |

Callback Payload Example:

```json
{
  "status": "APPROVED",
  "type": 1000,
  "timestamp": 1768566169817,
  "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c"
}
```

| type value | Event                  | Corresponding Template Status |
| ---------- | ---------------------- | ----------------------------- |
| 1002       | templateCreated        | PENDING                       |
| 1000       | templateStatusApproved | APPROVED                      |
| 1001       | templateStatusRejected | DECLINED                      |
