# Template library

Get WhatsApp Template Library template data via API. This interface is used to query template library templates based on language, use cases, topics, industries, keywords and other conditions, and supports cursor paging.

- URL: `https://api2.nxcloud.com/api/wa/getLibrary`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

### Header parameters

| Parameter name | Type   | Required | Example value                      | Description                                                                              |
| -------------- | ------ | -------- | ---------------------------------- | ---------------------------------------------------------------------------------------- |
| `accessKey`    | String | Yes      | `fme2na3kdi3ki`                    | User ID                                                                                  |
| `ts`           | String | Yes      | `1655710885431`                    | Current request timestamp, milliseconds; the server allows a maximum error of 60 seconds |
| `bizType`      | String | Yes      | `2`                                | WhatsApp business type, fixed value `2`                                                  |
| `action`       | String | Yes      | `mt`                               | WhatsApp business operation, fixed value `mt`                                            |
| `sign`         | String | Yes      | `6e9506557d1f289501d333ee2c365826` | API input parameter signature                                                            |

### Signature instructions

The original signature text is spliced in the following order:

```text
accessKey={accessKey}&action={action}&bizType={bizType}&ts={ts}&body={request body JSON string}&accessSecret={accessSecret}
```

## Request parameters

### Body parameters

| Parameter name      | Type   | Required | Example value         | Description                                                                                                    |
| ------------------- | ------ | -------- | --------------------- | -------------------------------------------------------------------------------------------------------------- |
| `appkey`            | String | Yes      | `xxx`                 | Apply appkey                                                                                                   |
| `business_phone`    | String | Yes      | `8613800000000`       | Merchant WhatsApp number, country code required                                                                |
| `messaging_product` | String | Yes      | `whatsapp`            | Fixed value `whatsapp`                                                                                         |
| `language`          | String | No       | `en`                  | Template language. The current example uses `en`, and `en_US` etc. may also appear in the Meta document locale |
| `usecase`           | String | No       | `IDENTITY_COMPLIANCE` | Template use case                                                                                              |
| `search`            | String | No       | `appointment`         | Search keywords, used to search by template name, text, title, etc.                                            |
| `topic`             | String | No       | `PUBLIC_SERVICE`      | Template theme                                                                                                 |
| `industry`          | String | No       | `FINANCIAL_SERVICES`  | Industry                                                                                                       |
| `limit`             | Number | No       | `50`                  | Number returned per page                                                                                       |
| `before`            | String | No       | `MAZDZD`              | Previous page cursor                                                                                           |
| `after`             | String | No       | `MAZDZK`              | Next page cursor                                                                                               |

### Filter field value

#### topic template theme

| code                            | description                   |
| ------------------------------- | ----------------------------- |
| `ACCOUNT_OR_PRODUCT_PROTECTION` | Account or product protection |
| `ACCOUNT_UPDATES`               | Account updates               |
| `AI_AGENTS`                     | AI agent                      |
| `CALL_PERMISSIONS`              | Call permissions              |
| `CONTACT_REQUEST`               | Contact request               |
| `CUSTOMER_FEEDBACK`             | Customer Feedback             |
| `EVENT_REMINDER`                | Event Reminder                |
| `GROUP_INVITE_LINK`             | Group invitation link         |
| `IDENTITY_VERIFICATION`         | Authentication                |
| `LEGAL_REGULATORY_COMPLIANCE`   | Legal & Compliance            |
| `ORDER_MANAGEMENT`              | Order Management              |
| `PAYMENTS`                      | Payments                      |
| `PUBLIC_DISRUPTION`             | Public interrupt              |
| `PUBLIC_SAFETY`                 | Public Safety                 |
| `PUBLIC_SERVICE`                | Public Services               |

#### industry industry

| code                 | description        |
| -------------------- | ------------------ |
| `E_COMMERCE`         | E-commerce         |
| `FINANCIAL_SERVICES` | Financial Services |
| `TELECOMMUNICATION`  | Telecommunications |

#### usecase template use case

| code                            |
| ------------------------------- |
| `ACCOUNT_CREATION_CONFIRMATION` |
| `APPOINTMENT_CANCELLATION`      |
| `APPOINTMENT_CONFIRMATION`      |
| `APPOINTMENT_MISSED`            |
| `APPOINTMENT_REMINDER`          |
| `APPOINTMENT_SCHEDULEING`       |
| `AUTO_PAY_REMINDER`             |
| `CALL_PERMISSION_REQUEST`       |
| `CRISIS_RESPONSE`               |
| `DELIVERY_CONFIRMATION`         |
| `DELIVERY_FAILED`               |
| `DELIVERY_UPDATE`               |
| `DIRECT_AI_AGENT`               |
| `DISBURSEMENTS`                 |
| `EVENT_DETAILS_REMINDER`        |
| `EVENT_RSVP_CONFIRMATON`        |
| `FEEDBACK_SURVEY`               |
| `FOLLOW_UP_MISSED_CALLS`        |
| `FRAUD_ALERT`                   |
| `FRAUD_AWARENESS`               |
| `GROUP_INVITE_UPON_REQUEST`     |
| `HEALTH_AWARENESS`              |
| `HEALTH_EMERGENCY`              |
| `IDENTITY_COMPLIANCE`           |
| `IN_PERSON_VERIFICATION`        |
| `LOW_BALANCE_WARNING`           |
| `NETWORK_TROUBLESHOOTING`       |
| `OPERATION_DISRUPTION`          |
| `ORDER_ACTION_NEEDED`           |
| `ORDER_CONFIRMATION`            |
| `ORDER_DELAY`                   |
| `ORDER_OR_TRANSACTION_CANCEL`   |
| `ORDER_PICK_UP`                 |
| `ORDER_REFUND`                  |
| `PAYMENT_ACTION_REQUIRED`       |
| `PAYMENT_CONFIRMATION`          |
| `PAYMENT_DUE_REMINDER`          |
| `PAYMENT_NOTICE`                |
| `PAYMENT_OVERDUE`               |
| `PAYMENT_REJECT_FAIL`           |
| `PAYMENT_SCHEDULED`             |
| `PAYMENT_SUCCESSFUL`            |
| `PHONE_NUMBER_REQUEST`          |
| `PRIVACY_DISCLOSURES`           |
| `PRODUCT_RECALLS`               |
| `RECEIPT_ATTACHMENT`            |
| `RECHARGE_CONFIRMATION`         |
| `RECHARGE_REJECT_FAIL`          |
| `RENEWAL_CONFIRMATION`          |
| `RENEWAL_REMINDER`              |
| `RESCHEDULEING_REQUEST`         |
| `RETURN_CONFIRMATION`           |
| `ROAMING_REMINDER`              |
| `SERVICE_DISRUPTION`            |
| `SEVERE_WEATHER`                |
| `SHIPMENT_CONFIRMATION`         |
| `STATEMENT_AVAILABLE`           |
| `SYSTEM_OUTAGES`                |
| `TECHNICIAN_ARRIVAL`            |
| `TICKET_ACKNOWLEDGEMENT`        |
| `TRANSACTION_ALERT`             |
| `UPGRADE_CONFIRMATION`          |
| `VERIFY_TRANSACTION`            |
| `VERIFY_USER`                   |
| `VOTING_REGISTRATION`           |
| `WARRANTY_ALERTS`               |

Pagination instructions:

1. `before` and `after` are both cursor parameters. When turning pages, one of the two is usually passed.
2. Pass `after` to page backward, and the value is `data.paging.cursors.after` of the current response.
3. Pass `before` to page forward, and the value is `data.paging.cursors.before` of the current response.
4. Whether paging is allowed depends on `data.paging.next` and `data.paging.previous` in the response.
5. The client does not need to directly request the `next` or `previous` URL, just continue to call the current interface and pass the corresponding cursor.

## Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "language": "en",
  "usecase": "IDENTITY_COMPLIANCE",
  "search": "appointment",
  "topic": "PUBLIC_SERVICE",
  "industry": "FINANCIAL_SERVICES",
  "limit": 50,
  "after": "MAZDZK"
}
```

## Response parameters

| Parameter name | Type    | Description                                          |
| -------------- | ------- | ---------------------------------------------------- |
| `code`         | Integer | Result encoding, `0` means the request is successful |
| `message`      | String  | Request result description                           |
| `traceId`      | String  | Link ID to facilitate troubleshooting                |
| `data`         | Object  | Template library paging data                         |

### data Object

| Parameter name          | Type                   | Description                                                                       |
| ----------------------- | ---------------------- | --------------------------------------------------------------------------------- |
| `data`                  | Array[template Object] | Template list                                                                     |
| `paging`                | Object                 | Paging information                                                                |
| `paging.next`           | String                 | Next page link, a value indicates that you can page backward; may not exist       |
| `paging.previous`       | String                 | Previous page link, a value indicates that you can page forward; it may not exist |
| `paging.cursors.before` | String                 | Previous page cursor                                                              |
| `paging.cursors.after`  | String                 | Next page cursor                                                                  |

### template Object

| Parameter name       | Type                 | Description                                                                             |
| -------------------- | -------------------- | --------------------------------------------------------------------------------------- |
| `id`                 | String               | Template library template ID                                                            |
| `name`               | String               | Template name                                                                           |
| `language`           | String               | Template language                                                                       |
| `category`           | String               | Template category, such as `UTILITY`, `AUTHENTICATION`                                  |
| `topic`              | String               | Template theme                                                                          |
| `usecase`            | String               | Template use case                                                                       |
| `industry`           | Array[String]        | Applicable industries, one template can correspond to multiple industries               |
| `header`             | String               | Template header copy; may not exist                                                     |
| `body`               | String               | Template body, which may contain variable placeholders such as `{{1}}`, `{{2}}`, etc.   |
| `body_params`        | Array[String]        | Example values of text variables, the order corresponds to the placeholders in the text |
| `body_param_types`   | Array[String]        | Body variable type, the order corresponds to `body_params`                              |
| `header_param_types` | Array[String]        | Header variable type; may not exist                                                     |
| `buttons`            | Array[button Object] | Template button; may not exist                                                          |

### button Object

| Parameter name | Type   | Description                                        |
| -------------- | ------ | -------------------------------------------------- |
| `type`         | String | Button type, such as `URL`, `PHONE_NUMBER`, `FLOW` |
| `text`         | String | Button display copy                                |
| `url`          | String | URL button link, only URL type exists              |
| `phone_number` | String | Phone button number, only PHONE_NUMBER type exists |

## Response example

```json
{
  "traceId": "9C0F0E1903934128BE9F5E9684B23478",
  "code": 0,
  "message": "Success",
  "data": {
    "data": [
      {
        "id": "25804093442537649",
        "name": "account_creation_confirmation_3",
        "language": "en",
        "category": "UTILITY",
        "topic": "ACCOUNT_UPDATES",
        "usecase": "ACCOUNT_CREATION_CONFIRMATION",
        "industry": ["E_COMMERCE", "FINANCIAL_SERVICES"],
        "header": "Finalize account set-up",
        "body": "Hi {{1}},\n\nYour new account has been created successfully. \n\nPlease verify {{2}} to complete your profile.",
        "body_params": ["John", "your email address"],
        "body_param_types": ["TEXT", "TEXT"],
        "buttons": [
          {
            "type": "URL",
            "text": "Verify account",
            "url": "https://www.example.com"
          }
        ]
      }
    ],
    "paging": {
      "next": "https://graph.facebook.com/v20.0/message_template_library?search=appointment&limit=4&language=en&after=MwZDZD",
      "cursors": {
        "before": "MAZDZD",
        "after": "MwZDZD"
      }
    }
  }
}
```

## Response code description

| code        | message               | description                                    |
| ----------- | --------------------- | ---------------------------------------------- |
| `0`         | `Success`             | The request was successful                     |
| `-1`        | `failure`             | System exception                               |
| `1000~100X` | Authentication issues | See the API authentication section for details |
| `9000`      | Parameter exception   | Parameter missing or format error              |

## Notes on docking

1. It does not need to be passed when the filter field is empty.
2. `search` is a fuzzy search field and can be used together with other filtering items.
3. It is recommended not to pass `before` and `after` at the same time to avoid unclear paging direction.
4. Only when `data.paging.next` has a value, the next page is enabled; only when `data.paging.previous` has a value, the previous page is enabled.
5. The response fields come from the Meta template library. Some fields may be missing and need to be compatible with null values ​​when displayed.
6. The template text, buttons and parameter examples are only for preview; when actually creating the template, you need to go through the template creation interface.

## Create a template case through the template library

The following example shows the common configuration method of `library_template_button_inputs` when calling the template creation interface after selecting a template from the template library.

### Static URL button

```json
{
  "name": "fraud_alert_09213",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/document"
      }
    }
  ]
}
```

### Static URL Button + Phone Number Button

```json
{
  "name": "fraud_alert_09213",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "PHONE_NUMBER",
      "phone_number": "+8613320237446"
    },
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/document"
      }
    }
  ]
}
```

### Dynamic URL button

```json
{
  "name": "fraud_alert_0921",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/{{1}}",
        "url_suffix_example": "document"
      }
    }
  ]
}
```

### Dynamic URL Button + Phone Number Button

```json
{
  "name": "fraud_alert_0921",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "PHONE_NUMBER",
      "phone_number": "+8613320237446"
    },
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/{{1}}",
        "url_suffix_example": "document"
      }
    }
  ]
}
```

### No button template

```json
{
  "name": "fraud_alert_09213",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": []
}
```
