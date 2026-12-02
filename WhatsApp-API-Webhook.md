#WhatsAppWebhook

For the provided webhook address, push information related to WhatsApp business (currently webhook supports pushing [status reply] (#status reply), [message reply] (#message reply), [template status update] (#template status update), [WABA account update] (#WABA account update))

Receiving HTTP 200 OK means that NXCLOUD's receipt push has been accepted, and NXCLOUD will regard this request as completed.
If an HTTP ERROR message is received, NXCLOUD will fail and retry within a short period of time. Retry up to 10 times.

- URL: `webhook_url`
- Method: `POST`
- Content-Type: `application/json`

## Status reply

For scenarios where WhatsApp-API is called to send messages, the receipt of the message is provided.

### Instructions for signature verification

For customer applications configured with the `Receipt Signing Algorithm`, all receipt requests will be signed by the server. The client can verify the signature of the return receipt request by itself. For the signature verification algorithm, please refer to [Signature Algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics#yFiqL)

### Response parameters

body parameters:

| Parameter name    | Type                   | Description                                                                                                                    |
| ----------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| statuses          | array[statuses Object] | status object                                                                                                                  |
| contacts          | array[contact Object]  | Returned only for Sent, Delivered, and Read status messages. For `failed` status message webhooks, will be omitted completely. |
| business_phone    | String                 | Business phone number                                                                                                          |
| messaging_product | String                 | Message type, fixed value "whatsapp"                                                                                           |

- statuses Object parameters:

| Parameter name                | Type                | Description                                                                                                                                                                                                                                     |
| ----------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| conversation                  | Object              | conversation information                                                                                                                                                                                                                        |
| errors                        | array[error Object] | error message                                                                                                                                                                                                                                   |
| recipient_id                  | String              | The user's phone number [this field may have no value after the user is anonymized] or the group id                                                                                                                                             |
| recipient_user_id             | String              | If you send the message to the user's BSUID or parent BSUID, this property is set to the user's BSUID or parent BSUID. Otherwise, this is omitted.                                                                                              |
| parent_recipient_user_id      | String              | If you have enabled parent BSUID, this property is set to the user's parent BSUID. Otherwise, this is omitted entirely.                                                                                                                         |
| timestamp                     | String              | callback timestamp                                                                                                                                                                                                                              |
| status                        | String              | The status of the message, [sent (sent)] (# message has been sent), [delivered (delivered)] (# message has been delivered), [read (read)] (# message has been read), [failed (sending failure)] (# message delivery failed)                     |
| id                            | String              | Message ID (the ID returned when sending a message)                                                                                                                                                                                             |
| costs                         | array[cost Object]  | cost information                                                                                                                                                                                                                                |
| meta_message_id               | String              | meta original message ID, this field may not exist; <br> This field value may be used when sending reference messages, id and meta_message_id <br> When coexistence, meta_message_id is used as the referenced message id, otherwise id is used |
| biz_opaque_callback_data      | String              | The tracking parameters carried when sending the message                                                                                                                                                                                        |
| pricing                       | Object              | Billing model                                                                                                                                                                                                                                   |
| template_id                   | String              | Template id, when using the Direct send feature, the actual template id used will be returned                                                                                                                                                   |
| is_bid_spec                   | String              | If the receipt belongs to the status receipt (delivered/read) of the bidding message, this field will be included is_bid_spec=1                                                                                                                 |
| recipient_participant_id      | String              | The phone number of the group chat user [This field may have no value after the user is anonymized]                                                                                                                                             |
| recipient_participant_user_id | String              | This attribute is set to the group chat user's BSUID or parent BSUID if you send the message to the user's BSUID or parent BSUID. Otherwise, this is omitted.                                                                                   |
| recipient_type                | String              | recipient_type=group indicates the status receipt of the group chat message                                                                                                                                                                     |

- conversation Object parameters:

| Parameter name       | Type       | Description                  |
| -------------------- | ---------- | ---------------------------- |
| id                   | String     | Session ID                   |
| expiration_timestamp | String     | Session expiration timestamp |
| origin               | JsonObject | Session type information     |

- origin Object parameters:

| Parameter name | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type           | String | Session type, marketing (marketing session), utility (notification session), authentication (verification session), service (service session), referral_conversion (free session), marketing_lite (MM Lite API session) ● group_marketing — Represents a group marketing conversation. ● group_utility – Represents a group utility conversation. ● group_service — Represents a group service conversation |

- pricing Object parameters:

| Parameter name | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| billable       | boolean | Indicates whether the given message or conversation is billable. Values ​​vary by pricing model. 1. This flag is set to false if the conversation was initiated from a free entry point. Conversations initiated from free entry points are not billed 2. For all other conversations, it is set to true                                                                                                                                                                                                                                                                                                                                                                                                                     |
| category       | String  | authentication — Represents the authentication template message authentication_international — Represents the authentication template message sent to WhatsApp users in countries or regions that have authentication international pricing. marketing — Represents a marketing template message utility — Represents a transaction-related template message service — Represents a non-template message referral_conversion — Represents the message as part of a free access point conversation ● group_marketing — Represents a group marketing message. ● group_utility – Represents group utility messages. ● group_service — represents the group service message ● marketing_lite_dynamic — max price bidding message |
| pricing_model  | String  | CBP — Indicates that conversation-oriented pricing applies PMP — Indicates that per-message pricing applies                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| type           | String  | regular — Indicates that the message is chargeable free_customer_service — Indicates that the message is free because the message is a transaction-related template message or a non-template message sent within the customer service time window free_entry_point — Indicates that the message is free because the message is part of a free access point conversation                                                                                                                                                                                                                                                                                                                                                     |

- error Object parameters:

| Parameter name | Type    | Description                                                             |
| -------------- | ------- | ----------------------------------------------------------------------- |
| code           | Integer | Platform error code ([Error code description](#Error code description)) |
| meta_code      | Integer | meta error code                                                         |
| title          | String  | Error message                                                           |

- cost Object parameters:

| Parameter name | Type    | Description                                                                                                                                                                           |
| -------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| currency       | String  | Currency                                                                                                                                                                              |
| foreign_price  | number  | customer selling price                                                                                                                                                                |
| cdr_type       | Integer | cdr type, 1 (Message), 4 (Marketing Message), 5 (Notification Message), 6 (Verification Message), 7 (Service Message), 8 (Free Message), 9 (International Verification), 10 (MM Lite) |
| message_id     | String  | wa message id                                                                                                                                                                         |
| direction      | Integer | direction, 1 (downward), 2 (upward)                                                                                                                                                   |

- contact Object parameters:

  | Parameter name | Type   | Description                                                                                                                      |
  | -------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------- |
  | profile        | Object |                                                                                                                                  |
  | wa_id          | String | User's phone number [After the user adopts anonymization, this field may have no value]                                          |
  | user_id        | String | Will be set to the BSUID of the WhatsApp user.                                                                                   |
  | parent_user_id | String | If you have enabled parent BSUID, this property is set to the user's parent BSUID. Otherwise, the attribute is omitted entirely. |

- profile Object parameters:

  | Parameter name | Type   | Description                                                                                                                                                                                                   |
  | -------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | name           | String | The value will be set to the WhatsApp user's display name.                                                                                                                                                    |
  | username       | String | Set to the WhatsApp user's anonymous account if the user has anonymization enabled. For `sent` status message webhooks or if the user has not enabled anonymization, this attribute will be omitted entirely. |

### Supplementary instructions for anonymization related fields

<img width="875" height="332" alt="image" src="https://github.com/user-attachments/assets/c73ac662-5893-420d-a998-5b26f02e238e" />

### Response example

#### The message has been sent sent

```json
{
  "app_id": "48",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "contacts": [
    {
      "profile": {
        "name": "test user name"
      },
      "wa_id": "16315551111",
      "user_id": "US.13491208655302741918",
      "parent_user_id": "US.ENT.506847293015824"
    }
  ],
  "statuses": [
    {
      "conversation": {
        "expiration_timestamp": "1750644366",
        "id": "f9df70c0f6ec5413e57ff99d51792e41",
        "origin": {
          "type": "marketing"
        }
      },
      "costs": [
        {
          "cdr_type": 4,
          "currency": "CNY",
          "direction": 1,
          "foreign_price": 11,
          "message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjA2RDk1OThCMkJGQ0FFRDJERQA="
        }
      ],
      "id": "wamid.b6caa84cad3c401090640edf0eff7fa3",
      "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjA2RDk1OThCMkJGQ0FFRDJERQA=",
      "pricing": {
        "billable": true,
        "category": "marketing",
        "pricing_model": "PMP",
        "type": "regular"
      },
      "recipient_id": "16315551111",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "sent",
      "timestamp": "1750644366"
    }
  ],
  "wabaId": "xxx"
}
```

#### The message has been delivered delivered

```json
{
  "app_id": "48",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "contacts": [
    {
      "profile": {
        "name": "test user name"
      },
      "wa_id": "xxx",
      "user_id": "US.13491208655302741918",
      "parent_user_id": "US.ENT.506847293015824"
    }
  ],
  "statuses": [
    {
      "conversation": {
        "id": "e0eea618562a40f99211ea617241b784",
        "origin": {
          "type": "marketing"
        }
      },
      "id": "wamid.b3316b3b6d7c4dfd8f1a077aa8787140",
      "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjgwQ0Q4NTk1Q0I4RkZDMjlEMAA=",
      "pricing": {
        "billable": true,
        "category": "marketing",
        "pricing_model": "PMP",
        "type": "regular"
      },
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "delivered",
      "timestamp": "1750644491"
    }
  ],
  "wabaId": "xxx"
}
```

#### Message has been read read

```json
{
  "app_id": "725",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "contacts": [
    {
      "profile": {
        "name": "test user name"
      },
      "wa_id": "xxx",
      "user_id": "US.13491208655302741918",
      "parent_user_id": "US.ENT.506847293015824"
    }
  ],
  "statuses": [
    {
      "id": "wamid.HBgMOTIzMzEwMTU3ODg0FQIAERgSMDhCOEYzRjA5MUYyRDBGQTY0AA==",
      "meta_message_id": "wamid.HBgMOTIzMzEwMTU3ODg0FQIAERgSMDhCOEYzRjA5MUYyRDBGQTY0AA==",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "read",
      "timestamp": "1773993327"
    }
  ],
  "wabaId": "xxx"
}
```

#### Group chat sent receipt

```json
{
  "app_id": "6825",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "statuses": [
    {
      "id": "wamid.4df8bb1a98f4447b8b122310e4122148",
      "meta_message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
      "pricing": {
        "billable": true,
        "category": "group_marketing",
        "pricing_model": "PMP",
        "type": "regular"
      },
      "recipient_id": "Y2FwaV9ncm91cDxxxMjAzNjM0Mjg3ODMwODUyODMZD",
      "recipient_type": "group",
      "status": "sent",
      "timestamp": "1787042170"
    }
  ],
  "wabaId": "xxx"
}
```

#### Group chat delivered receipt

```json
{
  "app_id": "6825",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "user_id": "CN.xxx",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "statuses": [
    {
      "conversation": {
        "id": "7f61ad1b07b84a99deec36b69e28b61b",
        "origin": {
          "type": "group_marketing"
        }
      },
      "costs": [
        {
          "cdr_type": 4,
          "currency": "CNY",
          "direction": 1,
          "foreign_price": 11,
          "message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
          "price": 1.5444
        }
      ],
      "id": "wamid.4df8bb1a98f4447b8b122310e4122148",
      "meta_message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
      "pricing": {
        "billable": true,
        "category": "group_marketing",
        "pricing_model": "PMP",
        "type": "regular"
      },
      "recipient_id": "Y2FwaV9ncm91xxxjAzNjM0Mjg3ODMwODUyODMZD",
      "recipient_participant_id": "xxx",
      "recipient_participant_user_id": "CN.xxx",
      "recipient_type": "group",
      "status": "delivered",
      "timestamp": "1787042171"
    }
  ],
  "wabaId": "xxx"
}
```

#### Group chat read receipt

```json
{
  "app_id": "6825",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "user_id": "CN.xxx",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "statuses": [
    {
      "conversation": {
        "id": "7f61ad1b07b84a99deec36b69e28b61b",
        "origin": {
          "type": "group_marketing"
        }
      },
      "id": "wamid.4df8bb1a98f4447b8b122310e4122148",
      "meta_message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
      "pricing": {
        "billable": true,
        "category": "group_marketing",
        "pricing_model": "PMP",
        "type": "regular"
      },
      "recipient_id": "Y2FwaV9ncm91xxxAzNjM0Mjg3ODMwODUyODMZD",
      "recipient_participant_id": "xxx",
      "recipient_participant_user_id": "CN.xxx",
      "recipient_type": "group",
      "status": "read",
      "timestamp": "1787042321"
    }
  ],
  "wabaId": "xxx"
}
```

How to handle read and delivered message status webhooks
For a message status to be read, it must be at least delivered.
In some cases, such as when the user is in the chat when the message arrives, the message will be marked as delivered and read at approximately the same time. In this and other similar cases, the delivered webhook is not returned. This is because the fact that a message has been read implies that it has been delivered.
If a message generates billing, there should be at least one Webhook (sent or delivered or read) containing pricing information cost.

#### Message sending failed

##### Error code description

| code  | message                        | solution                                                                              |
| ----- | ------------------------------ | ------------------------------------------------------------------------------------- |
| 9001  | System business error          | Platform error, please contact relevant personnel for troubleshooting                 |
| 10000 | Meta Error                     | WhatsApp official sending error, see meta_code, title for details                     |
| 10001 | Wa Engine Error                | WhatsApp-Engine upstream error, please contact relevant personnel for troubleshooting |
| 10002 | Wa Engine Send Message Timeout | WhatsApp-Engine sent timeout, please contact the relevant personnel to troubleshoot   |

##### Failed to send message [Exception submitted to meta synchronization return]

```json
{
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "statuses": [
    {
      "errors": [
        {
          "code": 10000,
          "meta_code": 132001,
          "title": "Meta Error((#132001) Template name does not exist in the translation)"
        }
      ],
      "id": "wamid.e5d9f560d762417093b20632f959edaf",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754379719"
    }
  ],
  "wabaId": "xxx"
}
```

```json
{
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "statuses": [
    {
      "errors": [
        {
          "code": 10000,
          "meta_code": 132005,
          "title": "Meta Error((#132005) Translated text too long)"
        }
      ],
      "id": "wamid.20250805065001002957",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754347801"
    }
  ],
  "wabaId": "xxx"
}
```

```json
{
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "statuses": [
    {
      "errors": [
        {
          "code": 10000,
          "meta_code": 131009,
          "title": "Meta Error((#131009) Parameter value is not valid)"
        }
      ],
      "id": "wamid.aee91da808384646801081988e407f26",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754373435"
    }
  ],
  "wabaId": "xxx"
}
```

```json
{
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "statuses": [
    {
      "errors": [
        {
          "code": 10000,
          "meta_code": 100,
          "title": "Meta Error((#100) Invalid parameter)"
        }
      ],
      "id": "wamid.519617086f75439885db384697910fb9",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754379958"
    }
  ],
  "wabaId": "xxx"
}
```

```json
{
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "statuses": [
    {
      "errors": [
        {
          "code": 10000,
          "meta_code": 131056,
          "title": "Meta Error((#131056) (Business Account, Consumer Account) pair rate limit hit)"
        }
      ],
      "id": "wamid.6d848cd539254caf94feeae5baf186c0",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754379592"
    }
  ],
  "wabaId": "xxx"
}
```

##### Meta callback failed [Exception information returned asynchronously after successful submission to meta]

```json
{
  "app_id": "1109",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "statuses": [
    {
      "errors": [
        {
          "code": 131026,
          "title": "Message undeliverable"
        }
      ],
      "id": "wamid.9fd734dfdde54a14bcef35a907d36da5",
      "meta_message_id": "wamid.HBgNNjI4NTI1MDE2NTI1MxUCABEYEjFCNjQzNDc1NTA1NzY2QjVDMQA=",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754380417"
    }
  ],
  "wabaId": "xxx"
}
```

```json
{
  "app_id": "547",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "statuses": [
    {
      "errors": [
        {
          "code": 131053,
          "title": "Media upload error"
        }
      ],
      "id": "wamid.40ab29af312f4f8b8ba96c231d55a96e",
      "meta_message_id": "wamid.HBgLNDg2Njk5Njk4ODUVAgARGBJDQUNDQkQ2QTg4NjA1MEQxRUEA",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754379976"
    }
  ],
  "wabaId": "xxx"
}
```

```json
{
  "app_id": "456",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "statuses": [
    {
      "errors": [
        {
          "code": 131047,
          "href": "https://developers.facebook.com/docs/whatsapp/cloud-api/support/error-codes/",
          "title": "Re-engagement message"
        }
      ],
      "id": "wamid.084034bfd79e42d1b97dc387c4abbcd0",
      "meta_message_id": "wamid.HBgLNjAxOTg1NTg5OTMVAgARGBI4RDFFMTM0MEE0MkUwNDdFM0QA",
      "recipient_id": "xxx",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "failed",
      "timestamp": "1754380547"
    }
  ],
  "wabaId": "xxx"
}
```

#### Group chat message failed

```json
{
  "app_id": "6825",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "statuses": [
    {
      "errors": [
        {
          "code": 131047,
          "href": "https://developers.facebook.com/docs/whatsapp/cloud-api/support/error-codes/",
          "title": "Re-engagement message"
        }
      ],
      "id": "wamid.HBgSMTIwMzYzNDI2NzEyNzUyNDgyFQgAERgSQTUzNTAxNzk3NjYzRUU2ODU3AA==",
      "meta_message_id": "wamid.HBgSMTIwMzYzNDI2NzEyNzUyNDgyFQgAERgSQTUzNTAxNzk3NjYzRUU2ODU3AA==",
      "recipient_id": "Y2FwaV9ncxxxTI3NTI0ODIZD",
      "recipient_type": "group",
      "status": "failed",
      "timestamp": "1787223209"
    }
  ],
  "wabaId": "xxx"
}
```

## Message reply [upstream message user sends message to merchant]

For scenarios where WhatsApp users send messages to merchant numbers, provide push status of inbound messages.

### Response parameters

body parameters:

| Parameter name    | Type                  | Description                          |
| ----------------- | --------------------- | ------------------------------------ |
| contacts          | array[contact Object] | Provide contact information          |
| messages          | array[message Object] | inbound messages                     |
| business_phone    | String                | Business phone number                |
| messaging_product | String                | Message type, fixed value "whatsapp" |

- contact object parameters:

| Parameter name | Type   | Description                                                                                  |
| -------------- | ------ | -------------------------------------------------------------------------------------------- |
| profile        | Object | Profile object                                                                               |
| wa_id          | String | User's phone number [After the user adopts anonymization, this field may have no value]      |
| user_id        | String | Set to the user's BSUID.                                                                     |
| parent_user_id | String | Set as the user's parent BSUID if you have enabled parent BSUID. Otherwise, this is omitted. |

- profile object parameters:

| Parameter name | Type   | Description                                                                                                                                                              |
| -------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| name           | String | The value will be set to the WhatsApp user's display name.                                                                                                               |
| username       | String | Set to the WhatsApp user's anonymous account if the user has anonymization enabled. If the user has not enabled anonymization, this attribute will be omitted completely |

- message object parameter:

| Parameter name      | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| from                | String | User's phone number [After the user adopts anonymization, this field may have no value]                                                                                                                                                                                                                                                                                                                                                                          |
| from_user_id        | String | Set to the user's BSUID                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| from_parent_user_id | String | Set to the user's parent BSUID if you have enabled parent BSUID. Otherwise, this is omitted.                                                                                                                                                                                                                                                                                                                                                                     |
| id                  | String | Message ID, this ID can be used to mark the message as read                                                                                                                                                                                                                                                                                                                                                                                                      |
| timestamp           | String | Message receiving timestamp                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| type                | String | Supported message types<br>1. text<br>2. image<br>3. video<br>4. voice<br>5. audio<br>6. document<br>7. location<br>8. sticker<br> 9. interactive interactive message<br> 10. order order message<br>11. referral Customer messages attracted by advertisements<br>12. reaction mood message <br>13. button button <br> 14. reference context <br> 15. system system message <br> 16. edit edit message <br> 17. revoke delete message <br> 18. contacts contact |
| context             | Object | Only exists if the user replies or interacts with one of your messages                                                                                                                                                                                                                                                                                                                                                                                           |
| cost                | Object | Cost information                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| group_id            | String | group id                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

- cost object parameters:

| Parameter name | Type    | Description                                                                                            |
| -------------- | ------- | ------------------------------------------------------------------------------------------------------ |
| currency       | String  | Currency                                                                                               |
| foreign_price  | number  | customer selling price                                                                                 |
| cdr_type       | Integer | cdr type, 4 marketing 5 notification 6 verification 7 service 8 advertising promotion these five types |
| message_id     | String  | wa message id                                                                                          |
| direction      | Integer | direction, 1 (downward), 2 (upward)                                                                    |

- Message type

1. Text message parameters:

| Parameter name | Type   | Description                                                                                                       |
| -------------- | ------ | ----------------------------------------------------------------------------------------------------------------- |
| text           | Object | [Refer to response example](#text message response example) Text message content, there is a value when type=text |

- text object parameter:

| Parameter name | Type   | Description  |
| -------------- | ------ | ------------ |
| body           | String | message text |

---

2. Picture message parameters:

| Parameter name | Type       | Description                                                                                                          |
| -------------- | ---------- | -------------------------------------------------------------------------------------------------------------------- |
| image          | JsonObject | [Refer to response example](#image message response example) Image message content, there is a value when type=image |

- image object parameters:

| Parameter name | Type   | Description                                                                                                                                          |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | String | The id of the media storage, which can be used to obtain the media link. The audio and video content number in the Webhook will expire after 7 days. |
| caption        | String | Description of the image                                                                                                                             |
| mime_type      | String | MiME type of media file                                                                                                                              |
| sha256         | String | Verification signature of media file                                                                                                                 |
| link           | String | URL of the media file, valid for 48 hours                                                                                                            |

---

3. Video message parameters:

| Parameter name | Type       | Description                                                                                                     |
| -------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| video          | JsonObject | [Refer to response example](#video message response example) Video message content, has a value when type=video |

- video object parameters:

| Parameter name | Type   | Description                                                                                                                                          |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | String | The id of the media storage, which can be used to obtain the media link. The audio and video content number in the Webhook will expire after 7 days. |
| caption        | String | Description of the video                                                                                                                             |
| mime_type      | String | MiME type of media file                                                                                                                              |
| sha256         | String | Verification signature of media file                                                                                                                 |
| link           | String | URL of the media file, valid for 48 hours                                                                                                            |

---

4. Voice message parameters:

| Parameter name | Type       | Description                                                                                                   |
| -------------- | ---------- | ------------------------------------------------------------------------------------------------------------- |
| voice          | JsonObject | [Refer to response example](#voice message response example) Voice message content, has value when type=voice |

- voice object parameters:

| Parameter name | Type   | Description                                                                                                                                          |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | String | The id of the media storage, which can be used to obtain the media link. The audio and video content number in the Webhook will expire after 7 days. |
| mime_type      | String | MiME type of media file                                                                                                                              |
| sha256         | String | Verification signature of media file                                                                                                                 |
| link           | String | URL of the media file, valid for 48 hours                                                                                                            |

---

5. Audio message parameters:

| Parameter name | Type       | Description                                                                                                     |
| -------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| audio          | JsonObject | [Refer to response example](#Audio message response example) Audio message content, has a value when type=audio |

- audio object parameters:

| Parameter name | Type   | Description                                                                                                                                          |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | String | The id of the media storage, which can be used to obtain the media link. The audio and video content number in the Webhook will expire after 7 days. |
| mime_type      | String | MiME type of media file                                                                                                                              |
| sha256         | String | Verification signature of media file                                                                                                                 |
| link           | String | URL of the media file, valid for 48 hours                                                                                                            |

---

6. Document message parameters:

| Parameter name | Type       | Description                                                                                                                    |
| -------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| document       | JsonObject | [Reference response example](#Document message response example) Document message content, there is a value when type=document |

- document object parameters:

| Parameter name | Type   | Description                                                                                                                                          |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | String | The id of the media storage, which can be used to obtain the media link. The audio and video content number in the Webhook will expire after 7 days. |
| mime_type      | String | MiME type of media file                                                                                                                              |
| sha256         | String | Verification signature of media file                                                                                                                 |
| filename       | String | Document file name                                                                                                                                   |

---

7. Location message parameters:

| Parameter name | Type       | Description                                                                                                                    |
| -------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| location       | JsonObject | [Reference response example](#Location message response example) Location message content, there is a value when type=location |

- location object parameter:

| Parameter name | Type   | Description                                  |
| -------------- | ------ | -------------------------------------------- |
| longitude      | String | Longitude information of the location        |
| latitude       | String | Dimension information of location            |
| name           | String | The name of the location                     |
| address        | String | Detailed address information of the location |

---

8. Sticker emoticon message parameters:

| Parameter name | Type       | Description                                                                                                                            |
| -------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| sticker        | JsonObject | [Reference response example](#sticker emoticon message response example) sticker emoticon message content, has value when type=sticker |

- sticker object parameters:

| Parameter name | Type   | Description                                                             |
| -------------- | ------ | ----------------------------------------------------------------------- |
| id             | String | The id of the media storage, which can be used to obtain the media link |
| link           | String | URL of the media file, valid for 48 hours                               |

---

9. Interactive message parameters:

| Parameter name | Type   | Description                                                                                                                                                                                     |
| -------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| interactive    | Object | [Reference response example 1](#Interactive message quick reply response example) <br>[Reference response example 2](#Interactive message list response example)<br>Value when type=interactive |

- interactive object parameters:

| Parameter name        | Type   | Description                                                                                   |
| --------------------- | ------ | --------------------------------------------------------------------------------------------- |
| type                  | String | button_reply (button reply)<br> list_reply (list reply)<br> nfm_reply (form submission)       |
| button_reply          | Object | Sent when the user clicks the button, an object with this property.                           |
| list_reply            | Object | Sent when the user selects an item from the list, an object with this property.               |
| nfm_reply             | Object | An object with this property when the user form is submitted.                                 |
| call_permission_reply | Object | When the user clicks on call permission to apply for feedback, an object with this attribute. |

- button_reply or list_reply object parameters:

| Parameter name | Type   | Description                                      |
| -------------- | ------ | ------------------------------------------------ |
| id             | String | button id                                        |
| title          | String | title                                            |
| description    | String | Option description, only available in list_reply |

- nfm_reply object parameters:

| Parameter name | Type   | Description                                                                            |
| -------------- | ------ | -------------------------------------------------------------------------------------- |
| name           | String | Fixed to flow                                                                          |
| body           | String | Copy after message submission                                                          |
| response_json  | String | json data of flow. The structure is either defined in flow JSON ([see Complete action] |

- call_permission_reply object parameters:

| Parameter name       | Type   | Description                                         |
| -------------------- | ------ | --------------------------------------------------- |
| expiration_timestamp | Long   | Call permission expiration timestamp                |
| response             | String | accept/reject accept/reject                         |
| response_source      | String | user_action/automatic User feedback/system feedback |

---

10. Order message parameters:

| Parameter name | Type   | Description                                                                             |
| -------------- | ------ | --------------------------------------------------------------------------------------- |
| order          | Object | [Reference response example](#Order message response example) <br>Value when type=order |

- order object parameters:

| Parameter name | Type          | Description                                                                         |
| -------------- | ------------- | ----------------------------------------------------------------------------------- |
| catalog_id     | String        | Catalog id                                                                          |
| text           | String        | Sent when the customer clicks the button, an object with this property.             |
| product_items  | Array[Object] | Sent when the customer selects an item from the list, an object with this property. |

- product_items object parameters:

| Parameter name      | Type   | Description                                      |
| ------------------- | ------ | ------------------------------------------------ |
| product_retailer_id | String | Unique identifier for the product in the catalog |
| quantity            | Number | item quantity                                    |
| item_price          | Number | Price of each item                               |
| currency            | String | Currency type                                    |

---

11. Advertising introduces customer message parameters:

| Parameter name | Type   | Description                                                                                                                                                                                                    |
| -------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| referral       | Object | [Message response example](#Message response example for ads introducing customers) <br> When a customer clicks on an ad and it redirects them to WhatsApp, <br> this object is included in the message object |

- referral object parameters:

| Parameter name | Type   | Description                                                                                                                                            |
| -------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| source_url     | String | Meta URL pointing to the ad or post that the customer clicked on. <br> Open this URL and you will see an advertisement from the customer's perspective |
| source_type    | String | Meta ID of the ad or post                                                                                                                              |
| headline       | String | The title used in the ad or post                                                                                                                       |
| body           | String | The body of the ad or post                                                                                                                             |
| media_type     | String | The type of media present in the ad or post; image or video                                                                                            |
| image_url      | String | Image URL when the media type is image                                                                                                                 |
| video_url      | String | Video URL when the media type is video                                                                                                                 |
| thumbnail_url  | String | Thumbnail URL when the media type is video                                                                                                             |
| ctwa_clid      | String | Click ID generated by Meta for ads clicked to WhatsApp                                                                                                 |

12. reaction message parameters:

| Parameter name | Type   | Required | Example value                                       | Description                                     |
| -------------- | ------ | -------- | --------------------------------------------------- | ----------------------------------------------- |
| reaction       | Object | No       | [Reference request example](# mood message example) | Mood message content, type=reaction is required |

- reaction object parameters:

| Parameter name  | Type   | Required | Example value | Description                                                                                   |
| --------------- | ------ | -------- | ------------- | --------------------------------------------------------------------------------------------- |
| meta_message_id | String | Yes      | -             | meta message id                                                                               |
| message_id      | String | Yes      | -             | Message reply id, for example: wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYEkVCQkE4NjdGRUE5RDgyQzg0RAA= |
| emoji           | String | Yes      | -             | Expression Example: "❤️"                                                                      |

13. button object parameters:

| Parameter name | Type   | Description              |
| -------------- | ------ | ------------------------ |
| text           | String | Button default text      |
| payload        | String | Invisible special string |

---

14. context reference message parameters:

| Parameter name | Type   | Description                                                                                                                                                                                                               |
| -------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| context        | Object | [Product Message Response Example](#Product Message Response Example) <br> [Quote Message Response Example](#Quote Message Response Example) <br>Only exists when the user replies or interacts with one of your messages |

- context object parameters:

| Parameter name       | Type    | Description                                                                               |
| -------------------- | ------- | ----------------------------------------------------------------------------------------- |
| from                 | String  | Quoted source number                                                                      |
| id                   | String  | message id                                                                                |
| meta_message_id      | String  | meta message id (may not exist)                                                           |
| forwarded            | Boolean | Set to true if the message received by the merchant has been forwarded                    |
| frequently_forwarded | Boolean | Set to true if the message received by the merchant has been forwarded more than 5 times. |
| referred_product     | Object  | This object is included when referring to the reply product message                       |

- referred_product object parameter:

| Parameter name      | Type   | Description                                      |
| ------------------- | ------ | ------------------------------------------------ |
| catalog_id          | String | Catalog id                                       |
| product_retailer_id | String | Unique identifier for the product in the catalog |

---

15. system object parameters:

| Parameter name          | Type   | Description                                                                                                                                                                                                                           |
| ----------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| body                    | String | Set to if the user has changed their business phone number User <WHATSAPP_USER_PROFILE_NAME> changed from <OLD_BSUID> to <NEW_BSUID>                                                                                                  |
| wa_id                   | String | User's phone number [After the user adopts anonymization, this field may have no value]                                                                                                                                               |
| user_id                 | String | Will be set to the user's new BSUID.                                                                                                                                                                                                  |
| parent_user_id          | String | If you have enabled parent BSUID, this property is set to the user's parent BSUID. Otherwise, the attribute is omitted completely                                                                                                     |
| previous_user_id        | String | Will be set to the BSUID the user had before the change. Changing your phone number also regenerates the BSUID, so you can associate your new identity with your existing identity. Omitted when the previous BSUID is not available. |
| previous_parent_user_id | String | If you enabled parent BSUID, this will be set to the parent BSUID the user had before the change. Otherwise, this attribute is omitted.                                                                                               |
| type                    | String | If a WhatsApp user has changed their phone number, this property will be set to user_changed_number. Its bsuid will also be changed. The attribute value is user_changed_user_id                                                      |

18. contacts Object parameters:

| Parameter name                                                                                              | Type          | Description                                                                                      |
| ----------------------------------------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------ |
| name                                                                                                        | Object        | Contact name information                                                                         |
| origin                                                                                                      | String        | Source contact_request — User shared contact details by tapping the REQUEST_CONTACT_INFO button. |
| other — The user shares contact information directly in the chat (not via the REQUEST_CONTACT_INFO button). |
| phones                                                                                                      | Array[Object] | Contact number information                                                                       |

nameObject

| Parameter name | Type   | Description         |
| -------------- | ------ | ------------------- |
| first_name     | String | Contact first name  |
| formatted_name | String | Full contact name   |
| last_name      | String | Contact last name   |
| middle_name    | String | Contact middle name |

phones Arrary[Object] Parameters:

| Parameter name | Type   | Description                                              |
| -------------- | ------ | -------------------------------------------------------- |
| phone          | String | Format number                                            |
| type           | String | Number type cell, mobile, main, iPhone, home, work, etc. |
| wa_id          | String | Number                                                   |

---

### Supplementary instructions for anonymization related fields

<img width="882" height="344" alt="image" src="https://github.com/user-attachments/assets/535df896-f61f-4fdb-ae31-8f9571393c6a" />

### Response example

#### Text message response example [user’s mobile phone number is available]

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
      "text": {
        "body": "Hello"
      },
      "timestamp": "1663053831",
      "type": "text",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Text message response example [User mobile phone number cannot be obtained]

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
      "text": {
        "body": "Hello"
      },
      "timestamp": "1663053831",
      "type": "text",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Image message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQk5kC-xMSoi3XpEwoF2ZkIg",
      "image": {
        "id": "2bc7102f-5491-40b1-a92f-338303eab9d3",
        "mime_type": "image/jpeg",
        "sha256": "0ed3d9d4db83ed7751314af5f2e9bf008edc49a101bebb9054a97f824cf2136b",
        "link": "https://dd.xx"
      },
      "timestamp": "1663053029",
      "type": "image",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQk5kC-xMSoi3XpEwoF2ZkIg",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Video message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQysyxXFholwoQ-lCwUTTWfw",
      "timestamp": "1663054466",
      "type": "video",
      "video": {
        "id": "bfc0619d-995e-49da-9869-e911a34c43b9",
        "mime_type": "video/mp4",
        "sha256": "e0ceec95f44fec6282ab02f947ee92dbe481dacf0478618a997580a822acc88b",
        "link": "https://dd.xx"
      },
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQysyxXFholwoQ-lCwUTTWfw",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Voice message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQyrJn0a5IBKlmHZqf_uAuFw",
      "timestamp": "1663055136",
      "type": "voice",
      "voice": {
        "id": "25fdf335-d846-4e6c-9aa8-35f25abc564c",
        "mime_type": "audio/ogg; codecs=opus",
        "sha256": "f321ac774459c50e376048d6f2c02fc2c14f13be85c5e52a67ec16a358b34de7",
        "link": "https://dd.xx"
      },
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQyrJn0a5IBKlmHZqf_uAuFw",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Audio message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "audio": {
        "id": "aab95384-fc19-4136-a330-97e1f8a4cb02",
        "mime_type": "audio/mpeg",
        "sha256": "9a73ab6362694fba48a5027c8443ceb34838009601ce480d85f08c600cf520f1",
        "link": "https://dd.xx"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQdSLi6R7UCDSsCqNkjrtczg",
      "timestamp": "1663053098",
      "type": "audio",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQdSLi6R7UCDSsCqNkjrtczg",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx819",
  "messaging_product": "whatsapp"
}
```

#### Document message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "document": {
        "caption": "null.txt",
        "filename": "null.txt",
        "id": "806bb2f3-d8cc-4477-8b4d-d89df862f6c0",
        "mime_type": "text/plain",
        "sha256": "90c7bd7c509aa1d68c09a67b9ba2d17022a6861681fbd75c8845ee48193e8646",
        "link": "https://dd.xx"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQGvyQjDNptdnjvjN0dkD90Q",
      "timestamp": "1663052759",
      "type": "document",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQGvyQjDNptdnjvjN0dkD90Q",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Location message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQO8HTCPOtJUZLNLRo2dPufw",
      "location": {
        "address": "Shenzhen City, Guangdong",
        "latitude": 22.550802897696343,
        "longitude": 113.93844723701477,
        "name": "KFC (Kentucky Fried Chicken)",
        "url": "http://www.kfc.com.cn"
      },
      "timestamp": "1663053163",
      "type": "location",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQO8HTCPOtJUZLNLRo2dPufw",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Example of sticker emoticon message response

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQ1kuKFSU5LfuDxSUPOjKIwA",
      "sticker": {
        "id": "1b0a4c77-c5e7-44fa-b2a3-b69941ed3c64",
        "metadata": {
          "emojis": ["☕", "🙂"],
          "is-first-party-sticker": 1,
          "sticker-pack-id": "whatsappcuppy"
        },
        "mime_type": "image/webp",
        "sha256": "98267fedaeac67a4cc6b5e18a2444249fba5b6363a690115139675d53a63b0ff",
        "link": "https://dd.xx"
      },
      "timestamp": "1663054803",
      "type": "sticker",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQ1kuKFSU5LfuDxSUPOjKIwA",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Interactive message quick reply response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBJDNDI1ODA3QzE0NkEwMUY1NjQA"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTc1OEVGOEFBQ0U4QkIwNzFCOQA=",
      "timestamp": "1701849537",
      "type": "interactive",
      "interactive": {
        "type": "button_reply",
        "button_reply": {
          "id": "2",
          "title": "Unwilling"
        }
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTc1OEVGOEFBQ0U4QkIwNzFCOQA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Interactive message list response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBI2NDFBRDA4NzcyOUU3NUJDODIA"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUVGMzA0MDM0QUZGRUJGOTRCMgA=",
      "timestamp": "1701850329",
      "type": "interactive",
      "interactive": {
        "type": "list_reply",
        "list_reply": {
          "id": "2",
          "title": "Beef Noodles",
          "description": "Braised beef noodles"
        }
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUVGMzA0MDM0QUZGRUJGOTRCMgA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Product message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGA9wcm9kdWN0X2lucXVpcnkA",
        "referred_product": {
          "catalog_id": "310639698193384",
          "product_retailer_id": "qnp7xflxk9"
        }
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTQ0MEI2Rjc4MURCM0VFOTQwMwA=",
      "timestamp": "1701846846",
      "type": "text",
      "text": {
        "body": "I want"
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTQ0MEI2Rjc4MURCM0VFOTQwMwA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Order message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTJEQ0M5MEM0OURFNjZDQjY0MQA=",
      "timestamp": "1701847162",
      "type": "order",
      "order": {
        "catalog_id": "310639698193384",
        "text": "",
        "product_items": [
          {
            "product_retailer_id": "h0v6snwgg6",
            "quantity": 1.0,
            "item_price": 124.0,
            "currency": "CNY"
          },
          {
            "product_retailer_id": "qnp7xflxk9",
            "quantity": 1.0,
            "item_price": 1000.0,
            "currency": "CNY"
          }
        ]
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTJEQ0M5MEM0OURFNjZDQjY0MQA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### flow form submission message response example

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBJFRjIzOTZGNDhBOTRCQTIzNjcA"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkxRUFCRTc2QjJBRTZBQ0ZEMwA=",
      "timestamp": "1701847428",
      "type": "interactive",
      "interactive": {
        "type": "nfm_reply",
        "nfm_reply": {
          "response_json": "{\"screen_0_RadioButtonsGroup_0\":\"0_10 points\",\"flow_token\":\"AQAAAAACS5FpgQ_cAAAAAD0QI3s\",\"screen_0_TextInput_1\":\"Positive review, satisfied\"}",
          "body": "Sent",
          "name": "flow"
        }
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkxRUFCRTc2QjJBRTZBQ0ZEMwA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Response example: customer message from an ad

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYIDM3REYzQUZEMzQ5MDY1RkYxQjg4NEY0NURBMjg3QUIxAA==",
      "timestamp": "1700222189",
      "type": "text",
      "text": {
        "body": "Hello, I would like to learn more. "
      },
      "referral": {
        "headline": "Chat with us",
        "source_type": "ad",
        "source_id": "120200744305620497",
        "source_url": "https://fb.me/6cf1tN8rT"
      },
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYIDM3REYzQUZEMzQ5MDY1RkYxQjg4NEY0NURBMjg3QUIxAA==",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Response example: quoted message

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.d148508dce0149c9aca912ea6fb6035d",
        "meta_message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBI3NEZGOTg5NDc5RkExRjg2RjUA"
      },
      "from": "85255311705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkwNDhEMDQ0MEY2QzA1NDE4OAA=",
      "timestamp": "1701856516",
      "type": "text",
      "text": {
        "body": "OK you"
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkwNDhEMDQ0MEY2QzA1NDE4OAA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Response example: message unsupported by the WhatsApp Business API account

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUY3OTA5Mzg5MDU2NDU5RDg4NgA=",
      "timestamp": "1701861490",
      "type": "unsupported",
      "errors": [
        {
          "code": 131051,
          "title": "Message type is currently not supported."
        }
      ],
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUY3OTA5Mzg5MDU2NDU5RDg4NgA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### Response example: reaction message

```json
{
  "messaging_product": "whatsapp",
  "contacts": [
    {
      "wa_id": "8617xxxx50819",
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "8617xxxx50819",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABISVASBMzBDMjVFNkIxRUFGMzAzNTREAA==",
      "timestamp": "1724118060",
      "type": "reaction",
      "reaction": {
        "message_id": "wamid.4092fc1a7877448f8ec8c8d2216dfdd4",
        "meta_message_id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABISVASBMzBDMjVFNkIxRUFGMzAzNTREAA=",
        "emoji": "👍"
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABISVASBMzBDMjVFNkIxRUFGMzAzNTREAA==",
        "direction": 2
      }
    }
  ],
  "metadata": {
    "display_phone_number": "8523xxxx859",
    "phone_number_id": "12487xxxxx14609"
  },
  "app_id": "48",
  "business_phone": "8523xxxx859",
  "merchant_phone": "8523xxxx859",
  "channel": 2
}
```

#### Response example: interactive call permission request feedback

```json
{
  "app_id": "48",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "xxx",
        "username": "@realsheenanelson"
      },
      "wa_id": "xxx",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "context": {
        "from": "xxx",
        "id": "wamid.3a5d01a5b5ce49279f3dcb9c3bd6341a",
        "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEkM3NUFFOUY4MDQ4Q0NCQUIzNQA="
      },
      "cost": {
        "cdr_type": 1,
        "currency": "USD",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABIYFDNBNUNEQjFBQURBRTk4OTY3REE5AA=="
      },
      "from": "xxx",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABIYFDNBNUNEQjFBQURBRTk4OTY3REE5AA==",
      "interactive": {
        "call_permission_reply": {
          "expiration_timestamp": 1756452996,
          "response": "accept",
          "response_source": "user_action"
        },
        "type": "call_permission_reply"
      },
      "timestamp": "1755848199",
      "type": "interactive"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

#### ctwa_clid

```json
{
  "app_id": "1247",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "xx"
      },
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "cost": {
        "cdr_type": 1,
        "currency": "CNY",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgLODUyOTA1NjE2NDcVAgASGCBBQ0JGMUI5NzVBQkE5MzY4NkVEMDM3Q0I2QTQ4NTU0OQA=",
        "price": 0
      },
      "from": "xxx",
      "id": "wamid.HBgLODUyOTA1NjE2NDcVAgASGCBBQ0JGMUI5NzVBQkE5MzY4NkVEMDM3Q0I2QTQ4NTU0OQA=",
      "referral": {
        "source_url": "https://fb.me/xxx",
        "source_id": "12023493xxx0049",
        "source_type": "ad",
        "body": "🔥",
        "headline": "Availability",
        "media_type": "image",
        "image_url": "https://xxx/xxx",
        "ctwa_clid": "Afd-zemhsx0OacUuxxx",
        "welcome_message": {
          "text": "Hello"
        }
      },
      "text": {
        "body": "Inquiry"
      },
      "timestamp": "1762334856",
      "type": "text"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

### System message: changing a business phone number triggers a system message receipt

Changing the phone number also regenerates the BSUID, so both system message types now report the previous value.

type=user_changed_user_id

```json
{
  "app_id": "224",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messages": [
    {
      "cost": {
        "cdr_type": 1,
        "currency": "USD",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgASGBQzQUFERjg0NDEzNDdFODU3MUMxMAA=",
        "price": 0
      },
      "from": "xxx",
      "id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgASGBQzQUFERjg0NDEzNDdFODU3MUMxMAA=",
      "system": {
        "body": "User Ooops changed from US.34534546553065465 to  US.13491208655302741918",
        "parent_user_id": "US.ENT.13491208342343918",
        "previous_parent_user_id": "US.ENT.1349434432340018",
        "type": "user_changed_user_id",
        "user_id": "US.13491208655302741918",
        "previous_user_id": "US.13491208465402741918",
        "wa_id": "xxx"
      },
      "timestamp": "1750030073",
      "type": "system"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

type=user_changed_number

```json
{
  "app_id": "224",
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messages": [
    {
      "cost": {
        "cdr_type": 1,
        "currency": "USD",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgMOTIzMDU1NTAxNzg2FQIAEhgKMTM0NzEyNjM2MQA=",
        "price": 0
      },
      "from": "923055501786",
      "from_user_id": "PK.27773938492239215",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgMOTIzMDU1NTAxNzg2FQIAEhgKMTM0NzEyNjM2MQA=",
      "system": {
        "body": "User A changed from 96650xxx930 to 96650xxx930",
        "type": "user_changed_number",
        "user_id": "SA.2118xxx38445",
        "parent_user_id": "US.ENT.13491208342343918",
        "previous_parent_user_id": "US.ENT.1349434432340018",
        "previous_user_id": "US.13491208465402741918",
        "wa_id": "96650xxx30"
      },
      "timestamp": "1784255642",
      "type": "system"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

### Deleted message

```json
{
  "app_id": "3205",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "xxx"
      },
      "user_id": "CN.1163458429160977",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "cost": {
        "cdr_type": 1,
        "currency": "EUR",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDQUM2REI2NjM5QUJCNjZCQ0IyQjBBNzM4OUM0QjBFAA==",
        "price": 0
      },
      "from": "xxx",
      "from_user_id": "CN.1163458429160977",
      "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDQUM2REI2NjM5QUJCNjZCQ0IyQjBBNzM4OUM0QjBFAA==",
      "revoke": {
        "original_message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDExNkEyNEIyQUVFRkNGRDUwNUU3RjU2ODQ1MjkxAA=="
      },
      "timestamp": "1776307550",
      "type": "revoke"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

### New edited message

```json
{
  "app_id": "3205",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "xxx"
      },
      "user_id": "CN.1163458429160977",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "cost": {
        "cdr_type": 1,
        "currency": "EUR",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDNTkyQUFBREU2MTFBRjM4QTQ3RDRFMzhBNjA0QUQ4AA==",
        "price": 0
      },
      "edit": {
        "original_message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDcyOUIzNUY4NjM2MkNCNTE1NjBCNUVGNDcxNERCAA==",
        "message": {
          "type": "text",
          "text": {
            "body": "Ruuu UU and"
          }
        }
      },
      "from": "xxx",
      "from_user_id": "CN.1163458429160977",
      "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDNTkyQUFBREU2MTFBRjM4QTQ3RDRFMzhBNjA0QUQ4AA==",
      "timestamp": "1776307591",
      "type": "edit"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

### Original message before editing

```json
{
  "app_id": "3205",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "xxx"
      },
      "user_id": "CN.1163458429160977",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "cost": {
        "cdr_type": 1,
        "currency": "EUR",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDcyOUIzNUY4NjM2MkNCNTE1NjBCNUVGNDcxNERCAA==",
        "price": 0
      },
      "from": "xxx",
      "from_user_id": "CN.1163458429160977",
      "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDcyOUIzNUY4NjM2MkNCNTE1NjBCNUVGNDcxNERCAA==",
      "text": {
        "body": "Ruuu"
      },
      "timestamp": "1776307568",
      "type": "text"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

### Inbound group chat message receipt

```json
{
  "app_id": "6825",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "Oops",
        "username": "OopsMy"
      },
      "user_id": "CN.xxx",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "cost": {
        "cdr_type": 1,
        "currency": "CNY",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAEhgUMkE0N0FENDg4QjU4QzAwQTE3RDUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
        "price": 0
      },
      "from": "xxx",
      "from_user_id": "CN.xxx",
      "group_id": "Y2FwaV9ncm91cDo4NTIzODUzMzg1OToxMjAzNjM0Mjg3ODMwODUyODMZD",
      "id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAEhgUMkE0N0FENDg4QjU4QzAwQTE3RDUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
      "text": {
        "body": "2333"
      },
      "timestamp": "1787138619",
      "type": "text"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

## Phone number quality updates

### The Cloud API supports up to 80 messages per second (mps) by default; eligible businesses can automatically upgrade to 1,000 mps.

### When a number is upgraded to higher throughput, a `phone_number_quality_update` webhook is triggered with `event` set to `THROUGHPUT_UPGRADE` and `max_daily_conversations_per_business` set to `TIER_UNLIMITED`.

```json
{
  "field": "phone_number_quality_update",
  "value": {
    "business_phone": "xxx",
    "current_limit": "TIER_UNLIMITED",
    "display_phone_number": "xxx",
    "event": "THROUGHPUT_UPGRADE",
    "time": 1779143350,
    "wabaId": "xxx"
  }
}
```

### Sharing contact information

- When a user shares contact information, either by selecting a `REQUEST_CONTACT_INFO` button or directly in a chat, a contacts webhook is triggered.
- `origin` is a new field indicating how the contact information was shared. Possible values:
- `contact_request`: The user selected a `REQUEST_CONTACT_INFO` button.
- `other`: The user shared contact information directly in the chat, without using the button.
- `vcard`: The user’s virtual contact card in vCard format.

#### User shares contact information by selecting a `REQUEST_CONTACT_INFO` button

[Send a contact information request template message or an interactive contact information request message.]

```json
{
  "app_id": "6825",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "xxx"
      },
      "user_id": "CN.748718174994326",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "contacts": [
        {
          "name": {
            "first_name": "xxx",
            "formatted_name": "xxx"
          },
          "origin": "contact_request",
          "phones": [
            {
              "phone": "xxx",
              "type": "mobile",
              "wa_id": "xxx"
            }
          ]
        }
      ],
      "cost": {
        "cdr_type": 1,
        "currency": "CNY",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgNODYxNzgxNjU0NTExORUCABIYIEFDN0I4MkIxNEJBNUFDOUIxOTIxRTJGNkU2NTI1Qzk0AA==",
        "price": 0
      },
      "from": "xxx",
      "from_user_id": "CN.748718174994326",
      "id": "wamid.HBgNODYxNzgxNjU0NTExORUCABIYIEFDN0I4MkIxNEJBNUFDOUIxOTIxRTJGNkU2NTI1Qzk0AA==",
      "timestamp": "1779325957",
      "type": "contacts"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

#### User shares contact information directly in a chat, without selecting `REQUEST_CONTACT_INFO`

```json
{
  "app_id": "547",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "Mohxxx xxx"
      },
      "user_id": "GB.3560462274116992",
      "wa_id": "xxx"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "contacts": [
        {
          "name": {
            "formatted_name": "Oranxxx"
          },
          "origin": "other",
          "phones": [
            {
              "phone": "+62 895-xxx-xxx",
              "type": "MOBILE",
              "wa_id": "xxx"
            }
          ],
          "vcard": "QkVHSU46VkNBUkQKVkVSU0lPTjozLjAKTjxxxxx"
        }
      ],
      "cost": {
        "cdr_type": 1,
        "currency": "USD",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgMNDQ3MzQ5MzIwNDk3FQIAEhggQUM5QzMzQUUxQTdEOEYwOEVENkI4OUM1MjZEQTM1NkQA",
        "price": 0
      },
      "from": "xxx",
      "from_user_id": "GB.3560462274116992",
      "id": "wamid.HBgMNDQ3MzQ5MzIwNDk3FQIAEhggQUM5QzMzQUUxQTdEOEYwOEVENkI4OUM1MjZEQTM1NkQA",
      "timestamp": "1779264041",
      "type": "contacts"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxxx"
  },
  "wabaId": "xxx"
}
```

## Template status updates

Possible `event` values for template status:
APPROVED — Indicates that the template has been approved and can now be sent in the template message.
ARCHIVED — Indicates that the template is archived because it is no longer used. Archived template reservations will be deleted after 28 days unless unarchived.
UNARCHIVED — Indicates that the template has been unarchived and restored to its previous state.
DELETED — Indicates that the template has been deleted.
DISABLED — Indicates that the template has been disabled due to user feedback.
FLAGGED — Indicates that the template has received negative feedback and is at risk of being banned.
IN_APPEAL — Indicates that the template is in the appeals process.
LIMIT_EXCEEDED — Indicates that the WhatsApp Business business account template has reached its template limit.
LOCKED — Indicates that the template is locked and cannot be edited.
PAUSED — Indicates that the template has been paused.
PENDING — Indicates that the template is undergoing template review.
REINSTATED — Indicates that the template is no longer marked or disabled and can be sent via template messages again.
PENDING_DELETION — Indicates that the template has been deleted via WhatsApp admin tool.
REJECTED — Indicates that the template has been rejected. You can edit a template to resubmit it for template review, or appeal a template that fails review.

### Template approved

```json
{
  "value": {
    "wabaId": "1049513xxxx7327",
    "event": "APPROVED",
    "time": 1713313467,
    "message_template_id": "1370101990353470",
    "message_template_name": "lostgreethungarian20",
    "message_template_language": "hu",
    "reason": "NONE"
  },
  "field": "message_template_status_update"
}
```

### Template rejected

```json
{
  "value": {
    "wabaId": "1049513xxxx7327",
    "event": "REJECTED",
    "time": 1713165587,
    "message_template_id": "1084366229523542",
    "message_template_name": "mulanfreeen",
    "message_template_language": "en",
    "reason": "INCORRECT_CATEGORY"
  },
  "field": "message_template_status_update"
}
```

### Template scheduled for disabling

```json
{
  "field": "message_template_status_update",
  "value": {
    "wabaId": "1049513xxxx7327",
    "event": "FLAGGED",
    "message_template_id": "TEMPLATE-ID",
    "message_template_name": "My message template",
    "message_template_language": "en-US",
    "reason": null,
    "disable_info": {
      "disable_date": "DATE"
    }
  }
}
```

### Template paused

```json
{
  "value": {
    "wabaId": "1049513xxxx7327",
    "event": "PAUSED",
    "message_template_id": 6048,
    "message_template_name": "welcome",
    "message_template_language": "en_US",
    "reason": "NONE",
    "other_info": {
      "title": "SECOND_PAUSE",
      "description": "Your WhatsApp message template has been paused for 6 hours until Aug 31 at 12:47 AM UTC because it continued to have issues."
    }
  },
  "field": "message_template_status_update"
}
```

### Template pending deletion

```json
{
  "value": {
    "wabaId": "1049513xxxx7327",
    "event": "PENDING_DELETION",
    "message_template_id": 1137,
    "message_template_name": "<MY_TEMPLATE_NAME>",
    "message_template_language": "en_US",
    "reason": "NONE"
  },
  "field": "message_template_status_update"
}
```

## Template quality changes

```json
{
  "value": {
    "time": 1730390145,
    "message_template_id": "301336xxxx511624",
    "message_template_name": "simon_def2",
    "message_template_language": "en_US",
    "previous_quality_score": "UNKNOWN",
    "new_quality_score": "YELLOW",
    "wabaId": "10903xxxxxx0925"
  },
  "field": "message_template_quality_update"
}
```

### Template category changes

```json
{
  "field": "template_category_update",
  "value": {
    "message_template_id": "138641***878",
    "message_template_language": "zh_CN",
    "message_template_name": "test_service_1",
    "new_category": "MARKETING",
    "time": 1745385279,
    "wabaId": "1386417***78"
  }
}
```

```json
{
  "field": "template_category_update",
  "value": {
    "message_template_id": "13864****7878",
    "message_template_language": "zh_CN",
    "message_template_name": "test_service_1",
    "new_category": "MARKETING",
    "previous_category": "UTILITY",
    "time": 1745385279,
    "wabaId": "13864****878"
  }
}
```

## WABA account updates

### Sandbox number upgraded to a verified account

```json
{
  "value": {
    "business_phone": "1669xxxx193",
    "wabaId": "1049513xxxx7327",
    "phone_number": "PHONE_NUMBER",
    "event": "VERIFIED_ACCOUNT"
  },
  "field": "account_update"
}
```

### WhatsApp business account banned

```json
{
  "value": {
    "business_phone": "1669xxxx193",
    "wabaId": "1049513xxxx7327",
    "event": "DISABLED_UPDATE",
    "ban_info": {
      "waba_ban_state": "REINSTATE",
      "waba_ban_date": "DATE"
    }
  },
  "field": "account_update"
}
```

### WhatsApp business account violated a policy

```json
{
  "value": {
    "business_phone": "1669xxxx193",
    "wabaId": "1049513xxxx7327",
    "event": "ACCOUNT_VIOLATION",
    "violation_info": {
      "violation_type": "VIOLATION_TYPE"
    }
  },
  "field": "account_update"
}
```

### WhatsApp business account restricted for a policy violation

-restriction_type "RESTRICTED_BIZ_INITIATED_MESSAGING" | "RESTRICTION_ON_ADD_PHONE_NUMBER_ACTION"| "RESTRICTED_CUSTOMER_INITIATED_MESSAGING"

```json
{
  "value": {
    "business_phone": "1669xxxx193",
    "wabaId": "1049513xxxx7327",
    "event": "ACCOUNT_RESTRICTION",
    "restriction_info": [
      {
        "restriction_type": "RESTRICTED_BIZ_INITIATED_MESSAGING",
        "expiration": "TIMESTAMP"
      }
    ]
  },
  "field": "account_update"
}
```

### WhatsApp business account review completed

```json
{
  "value": {
    "business_phone": "1669xxxx193",
    "wabaId": "1049513xxxx7327",
    "decision": "APPROVED"
  },
  "field": "account_review_update"
}
```

### WhatsApp business account deleted

```json
{
  "value": {
    "business_phone": "1669xxxx193",
    "wabaId": "1049513xxxx7327",
    "phone_number": "1669xxxx193",
    "event": "ACCOUNT_DELETED"
  },
  "field": "account_update"
}
```

### WhatsApp business account added to a partner

```json
{
  "field": "account_update",
  "value": {
    "business_phone": "xxx",
    "event": "PARTNER_ADDED",
    "time": 1772521398,
    "wabaId": "xxx",
    "waba_info": {
      "owner_business_id": "xxx",
      "waba_id": "xxx"
    }
  }
}
```

### WhatsApp business account removed from a partner (user initiated)

- The `disconnection_info` object indicates whether the disconnection was initiated by the customer or the system. It appears in `PARTNER_REMOVED` events only when available.
- Possible `initiated_by` values:

1. `SYSTEM`: The system initiated the disconnection, for example because a device was inactive or forcibly disconnected.
2. `USER`: The customer initiated the disconnection, for example by changing their phone number, registering again on a new device, deleting their WhatsApp account, or registering their business number with the consumer WhatsApp app.

- `reason` gives the cause of disconnection. It appears in `PARTNER_REMOVED` events only when the business uses both the WhatsApp Business App and the Cloud API (coexistence registration).
  Values can be:

1. `ACCOUNT_DISCONNECTED`: The account was disconnected because the system enforced a disconnection or the WhatsApp account was explicitly deleted. Either `USER` or `SYSTEM` can initiate it.
2. `BUSINESS_DOWNGRADE`: The business phone number was registered with the consumer WhatsApp app.
3. `CHANGE_NUMBER`: The phone number was changed.
4. `COMPANION_INACTIVITY`: The companion device was inactive for about 30 days.
5. `PRIMARY_INACTIVITY`: The primary device was inactive for about 14 days.
6. `USER_RE_REGISTERED`: The user registered again on a new device.

```json
{
  "field": "account_update",
  "value": {
    "business_phone": "xxx",
    "disconnection_info": {
      "reason": "ACCOUNT_DISCONNECTED",
      "initiated_by": "USER"
    },
    "event": "PARTNER_REMOVED",
    "time": 1779853772,
    "wabaId": "xxx",
    "waba_info": {
      "owner_business_id": "xxx",
      "waba_id": "xxx"
    }
  }
}
```

### WhatsApp business account removed from a partner (business number registered with the consumer WhatsApp app)

```json
{
  "field": "account_update",
  "value": {
    "business_phone": "xxx",
    "disconnection_info": {
      "reason": "BUSINESS_DOWNGRADE",
      "initiated_by": "USER"
    },
    "event": "PARTNER_REMOVED",
    "time": 1779981862,
    "wabaId": "xxx",
    "waba_info": {
      "owner_business_id": "xxx",
      "waba_id": "xxx"
    }
  }
}
```

### WhatsApp business account removed from a partner (primary device inactive for about 14 days)

```json
{
  "field": "account_update",
  "value": {
    "business_phone": "xxx",
    "disconnection_info": {
      "reason": "PRIMARY_INACTIVITY",
      "initiated_by": "SYSTEM"
    },
    "event": "PARTNER_REMOVED",
    "time": 1779839797,
    "wabaId": "xxx",
    "waba_info": {
      "owner_business_id": "xxx",
      "waba_id": "xxx"
    }
  }
}
```

### Account removed when the WhatsApp Business account is deactivated after changing devices or registering the phone number again

```json
{
  "field": "account_update",
  "value": {
    "business_phone": "xxx",
    "event": "ACCOUNT_OFFBOARDED",
    "time": 1779776412,
    "wabaId": "xxx"
  }
}
```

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

### Account linked again after changing devices or registering the phone number again

```json
{
  "field": "account_update",
  "value": {
    "business_phone": "xxx",
    "event": "ACCOUNT_RECONNECTED",
    "time": 1779776471,
    "wabaId": "xxx"
  }
}
```

### User opts back in to marketing messages

```json
{
  "value": {
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "contacts": [
      {
        "profile": {
          "name": "test user name"
        },
        "wa_id": "16315551111",
        "user_id": "US.13491208655302741918",
        "parent_user_id": "US.ENT.506847293015824"
      }
    ],
    "user_preferences": [
      {
        "wa_id": "xxx",
        "user_id": "US.13491208655302741918",
        "parent_user_id": "US.ENT.506847293015824",
        "detail": "User requested to resume marketing messages",
        "category": "marketing_messages",
        "value": "resume",
        "timestamp": 1753865209
      }
    ]
  },
  "field": "user_preferences"
}
```

### User opts out of marketing messages

```json
{
  "value": {
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "contacts": [
      {
        "profile": {
          "name": "test user name"
        },
        "wa_id": "16315551111",
        "user_id": "US.13491208655302741918",
        "parent_user_id": "US.ENT.506847293015824"
      }
    ],
    "user_preferences": [
      {
        "wa_id": "xxx",
        "user_id": "US.13491208655302741918",
        "parent_user_id": "US.ENT.506847293015824",
        "detail": "User requested to stop marketing messages",
        "category": "marketing_messages",
        "value": "stop",
        "timestamp": 1753407219
      }
    ]
  },
  "field": "user_preferences"
}
```

## flows

### FLOW_STATUS_CHANGE

```json
{
  "field": "flows",
  "value": {
    "business_phone": "xxx",
    "event": "FLOW_STATUS_CHANGE",
    "flow_id": "xxx",
    "message": "Flow zelin2 changed status from DRAFT to PUBLISHED",
    "new_status": "PUBLISHED",
    "old_status": "DRAFT",
    "time": 1754040220,
    "wabaId": "xxx"
  }
}
```

### flows ACTIVATED

```json
{
  "field": "flows",
  "value": {
    "alert_state": "ACTIVATED",
    "business_phone": "xxx",
    "event": "ENDPOINT_AVAILABILITY",
    "flow_id": "xxx",
    "message": "Flow endpoint availability was below 90% threshold in the last 60 minutes. Users are unable to open or use the flow.",
    "threshold": 90,
    "time": 1754335811,
    "wabaId": "xxx"
  }
}
```

### flows DEACTIVATED

```json
{
  "field": "flows",
  "value": {
    "alert_state": "DEACTIVATED",
    "business_phone": "xx",
    "event": "ENDPOINT_AVAILABILITY",
    "flow_id": "xxx",
    "message": "Flow endpoint availability successfully recovered. Users will now be able to open and use the flow.",
    "threshold": 90,
    "time": 1754306033,
    "wabaId": "xxx"
  }
}
```

## Call receipts

- `calls` object parameters:

| Parameter     | Type    | Description                                                        |
| ------------- | ------- | ------------------------------------------------------------------ |
| call_id       | String  | call_id                                                            |
| from          | String  | Caller number.                                                     |
| to            | String  | Callee number.                                                     |
| costs         | Objects | Cost information.                                                  |
| start_time    | String  | Call start timestamp.                                              |
| end_time      | String  | Call end timestamp.                                                |
| record        | String  | Recording file URL.                                                |
| call_duration | Integer | Call duration.                                                     |
| fee_duration  | Integer | Billable duration.                                                 |
| bill_type     | String  | Billing method, `6+6`.                                             |
| end_direction | Integer | Hanging-up party: `0` caller, `1` callee, `2` server, `3` unknown. |
| end_reason    | String  | Termination reason.                                                |

- costs object parameters:

| Parameter | Type    | Description                       |
| --------- | ------- | --------------------------------- |
| direction | Integer | `1` outbound, `0` inbound.        |
| currency  | String  | Currency.                         |
| price     | Double  | Amount in the specified currency. |

```json
{
  "app_id": 277,
  "business_phone": "xxx",
  "channel": 2,
  "merchant_phone": "xxx",
  "messaging_product": "whatsapp",
  "wabaId": "xxx",
  "calls": [
    {
      "call_id": "ae5b182f-f37b-123e-dcb0-42010a34f811",
      "from": "xxx",
      "to": "xxx",
      "costs": [
        {
          "direction": 1,
          "currency": "EUR",
          "price": 1.2948
        }
      ],
      "start_time": "1755153316",
      "end_time": "1755153319",
      "record": "https://xxx",
      "call_duration": 55,
      "fee_duration": 60,
      "bill_type": "6+6",
      "end_direction": 1,
      "end_reason": "Busy Here"
    }
  ]
}
```

### group_lifecycle_update

The group_lifecycle_update webhook is triggered when a group is created or deleted.

#### Group created successfully

```json
{
  "field": "group_lifecycle_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786954374,
        "group_id": "Y2FwaV9ncmxxxTA3MTc4NDI0MjgZD",
        "type": "group_create",
        "request_id": "6F46CB321E61EDA7F728BFE1FB335886",
        "subject": "Nxcloud & Nxai With Other",
        "description": "NXCLOUD provides cloud communication products and messaging channels for businesses, including SMS, WhatsApp Business, Viber, and Zalo. SMS can be used for verification codes, notifications, alerts, and marketing messages.",
        "invite_link": "https://chat.whatsapp.com/HTGKoVQxxx",
        "join_approval_mode": "auto_approve"
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Group creation failed

```json
{
  "field": "group_lifecycle_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1785487983,
        "type": "group_create",
        "request_id": "4C468D3D8B2F152408B012A36FB26D97",
        "subject": "New Nxai Nxcloud",
        "description": "NXCLOUD provides cloud communication products and messaging channels for businesses, including SMS, WhatsApp Business, Viber, and Zalo. SMS can be used for verification codes, notifications, alerts, and marketing messages.",
        "errors": [
          {
            "code": 131000,
            "title": "Something went wrong",
            "message": "(#131000) Something went wrong",
            "error_data": {
              "details": "Something went wrong."
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Group deleted successfully

```json
{
  "field": "group_lifecycle_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786947213,
        "group_id": "Y2FwaV9ncm91xxxxNDgZD",
        "type": "group_delete",
        "request_id": "C2483A87908C1436191026074771CC93"
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Group deletion failed

```json
{
  "field": "group_lifecycle_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786947213,
        "group_id": "Y2FwaV9ncm9xxxMzEzNzYxNDgZD",
        "type": "group_delete",
        "request_id": "C2483A87908C1436191026074771CC93",
        "errors": [
          {
            "code": 131000,
            "title": "Something went wrong",
            "message": "(#131000) Something went wrong",
            "error_data": {
              "details": "Something went wrong."
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

### group_participants_update

The group_participants_update webhook is triggered when a WhatsApp user joins a group via an invite link, requests to join a group, cancels a join request, or when one or more join requests are approved.

#### The user successfully joined the group through the invitation link

```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786954414,
        "group_id": "Y2FwaV9ncm91cDxxxMjgZD",
        "type": "group_participants_add",
        "reason": "invite_link",
        "added_participants": [
          {
            "user_id": "CN.xxx",
            "username": "xxx",
            "wa_id": "xxx"
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### User agrees to submit or cancel a join request

For join requests: GROUP_REQUEST_TYPE is set to group_join_request_created.
For cancel requests: GROUP_REQUEST_TYPE is set to group_join_request_revoked.

```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786948795,
        "group_id": "Y2FwaV9ncm91cDo4NTIxxxMzAwMjUZD",
        "type": "group_join_request_created",
        "join_request_id": "Q04uNzM2NjU3NTM2MjAwMzkwOjEyMDM2MzQxMDE1NDYzMDAyNQZDZD",
        "wa_id": "xxx",
        "user_id": "CN.xxx",
        "username": "xxx"
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Request to join has been approved

```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786954414,
        "group_id": "Y2FwaV9ncmxxxTA3MTc4NDI0MjgZD",
        "type": "group_participants_add",
        "reason": "invite_link",
        "added_participants": [
          {
            "user_id": "CN.xxx",
            "username": "xxx",
            "wa_id": "xxx"
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Group interactors removed successfully

```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786953042,
        "group_id": "Y2FwaV9ncm9xxxMTI3NTI0ODIZD",
        "type": "group_participants_remove",
        "request_id": "1642A058D69994DFC42814D01D5F10AE",
        "removed_participants": [
          {
            "input": "xxx",
            "user_id": "CN.xxx",
            "username": "xxx",
            "wa_id": "xxx"
          }
        ],
        "initiated_by": "business"
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Failed to remove some group members

```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786953050,
        "group_id": "Y2FwaV9ncm91xxxjM0MjY3MTI3NTI0ODIZD",
        "type": "group_participants_remove",
        "request_id": "73432246F2615D2EE43E59214BE7ECA6",
        "removed_participants": [
          {
            "input": "xxx",
            "user_id": "CN.xxx",
            "username": "xxx",
            "wa_id": "xxx"
          }
        ],
        "failed_participants": [
          {
            "input": "xxx",
            "errors": [
              {
                "code": 131212,
                "title": "Participant is not a part of the group.",
                "message": "(#131212) Participant is not a part of the group.",
                "error_data": {
                  "details": "Participant is not present in the group."
                }
              }
            ]
          }
        ],
        "initiated_by": "business",
        "errors": [
          {
            "code": 131201,
            "title": "Not all participant-level operations in the request succeeded.",
            "message": "(#131201) Not all participant-level operations in the request succeeded.",
            "error_data": {
              "details": "Failed to add some participants to the group"
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Group member removal failed

```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786953050,
        "group_id": "Y2FwaV9ncm91xxxjM0MjY3MTI3NTI0ODIZD",
        "type": "group_participants_remove",
        "request_id": "73432246F2615D2EE43E59214BE7ECA6",
        "failed_participants": [
          {
            "input": "xxx",
            "errors": [
              {
                "code": 131212,
                "title": "Participant is not a part of the group.",
                "message": "(#131212) Participant is not a part of the group.",
                "error_data": {
                  "details": "Participant is not present in the group."
                }
              }
            ]
          }
        ],
        "initiated_by": "business",
        "errors": [
          {
            "code": 131201,
            "title": "Not all participant-level operations in the request succeeded.",
            "message": "(#131201) Not all participant-level operations in the request succeeded.",
            "error_data": {
              "details": "Failed to add some participants to the group"
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Group members voluntarily exit

initiated_by = participant
This webhook will be sent when a group member leaves the group. The initiated_by field and only the wa_id in the removed_participants list will point to the member who left the group.

```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1787017472,
        "group_id": "Y2FwaV9ncm91cDxxxI0MjgZD",
        "type": "group_participants_remove",
        "removed_participants": [
          {
            "user_id": "CN.xxx",
            "username": "xxx",
            "wa_id": "xxx"
          }
        ],
        "initiated_by": "participant"
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

### group_settings_update

If a group you manage is temporarily disabled, you may receive a webhook notification. You may also receive a webhook if a suspended group you manage is released from temporary suspension.

#### Group settings updated successfully

- Update avatar

```json
{
  "field": "group_settings_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786954449,
        "group_id": "Y2FwaV9ncm91xxxDI0MjgZD",
        "type": "group_settings_update",
        "request_id": "7047903CDF6ACDA36B8E0BBDC4E0D4A7",
        "profile_picture": {
          "mime_type": "image/jpeg",
          "update_successful": true,
          "sha256": "odX9hAVc3IDn4wX+HmLImeG6gekgWdCTG9/OxNPFV+c="
        }
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

- Update group content and other information

```json
{
  "field": "group_settings_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786951856,
        "group_id": "Y2FwaV9ncm91xxxTQ2MzAwMjUZD",
        "type": "group_settings_update",
        "request_id": "E7488624BCAE18048B51F2630EB519B3",
        "group_subject": {
          "text": "NXCLOUD & NXAI PROJECT",
          "update_successful": true
        },
        "group_description": {
          "text": "Reach target consumers promptly and precisely through text, voice, video, files, and short links to promote company products or services, ensuring cost-effective customer acquisition.",
          "update_successful": true
        }
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### Group settings update partially failed

```json
{
  "field": "group_settings_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786951856,
        "group_id": "Y2FwaV9ncm91xxxTQ2MzAwMjUZD",
        "type": "group_settings_update",
        "request_id": "E7488624BCAE18048B51F2630EB519B3",
        "group_subject": {
          "text": "Test Subject",
          "update_successful": false,
          "errors": [
            {
              "code": "ERROR_CODE",
              "message": "ERROR_MESSAGE",
              "title": "ERROR_TITLE",
              "error_data": {
                "details": "ERROR_DETAILS"
              }
            }
          ]
        },
        "group_description": {
          "text": "Reach target consumers promptly and precisely through text, voice, video, files, and short links to promote company products or services, ensuring cost-effective customer acquisition.",
          "update_successful": true
        },
        "errors": [
          {
            "code": "ERROR_CODE",
            "message": "ERROR_MESSAGE",
            "title": "ERROR_TITLE",
            "error_data": {
              "details": "ERROR_DETAILS"
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

### group_status_update

#### Group temporarily disabled

"type": "group_suspend"

```json
{
  "field": "group_status_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": "1786951856",
        "type": "group_suspend",
        "group_id": "xxx"
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### The group's temporary suspension status has been lifted

"type": "group_suspend_cleared"

```json
{
  "field": "group_status_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": "1786951856",
        "type": "group_suspend_cleared",
        "group_id": "xxx"
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```
