# 02 Access

This document describes the open API of the Meta Business Agent access phase, including TOS protocol address, number qualification verification, agent activation, agent settings and customer service whitelist management. The caller needs to locate the customer app and merchant WhatsApp Business number through the public request fields.

## Authentication mechanism

For authentication rules, please refer to: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

### Header parameters

| Parameter name | Type   | Required | Example value                      | Description                                                                                                 |
| -------------- | ------ | -------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| accessKey      | String | Yes      | `fme2na3kdi3ki`                    | User identity.                                                                                              |
| ts             | String | Yes      | `1655710885431`                    | The current request timestamp, in milliseconds; the maximum time error allowed by the server is 60 seconds. |
| bizType        | String | Yes      | `2`                                | WhatsApp business type, fixed transmission `2`.                                                             |
| action         | String | Yes      | `mt`                               | WhatsApp business operation, fixedly passed `mt`.                                                           |
| sign           | String | Yes      | `6e9506557d1f289501d333ee2c365826` | API input parameter signature, please see the API interface calling convention for the algorithm.           |

## Unified return fields

| Field name | Field type        | Field meaning                                                                                                                |
| ---------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| code       | integer           | Platform unified response code, `0` means the request is successful.                                                         |
| data       | object/array/null | Specific business data. The "parameter fields" of each interface in this document describe the internal structure of `data`. |
| message    | string            | The platform responds to messages uniformly, and successful examples are unified as `success`.                               |

Error object field (used when Meta original interface `StandardError` is transparently transmitted to `data`):

| Field name | Field type | Field meaning                                                                                  |
| ---------- | ---------- | ---------------------------------------------------------------------------------------------- |
| title      | string     | Error title, used to summarize the error type.                                                 |
| detail     | string     | Error details, usually including specific illegal parameters or failure reasons.               |
| type       | string     | Optional. Error type URI or classification identifier.                                         |
| status     | integer    | Optional. Meta original interface HTTP status code, such as `400`, `401`, `404`, `429`, `500`. |

Common request fields:

| Field name        | Field type | Field meaning                                                                                                                        |
| ----------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| appkey            | String     | Client WhatsApp application ID. The server uses this to identify the calling application and its configuration.                      |
| messaging_product | String     | Messaging product type. Meta Business Agent currently transmits `whatsapp`.                                                          |
| business_phone    | String     | Merchant WhatsApp number, with country code; used to locate the WhatsApp Business Phone Number to which Meta Business Agent belongs. |
| agent_id          | string     | Optional. Agent configuration ID; used to specify query or update an agent settings entity.                                          |
| entry_id          | string     | Whitelist record ID; used when deleting the whitelist.                                                                               |

## 1. TOS protocol address

| Item                  | Content                           |
| --------------------- | --------------------------------- |
| Interface Description | Get TOS Agreement Signing Address |
| API interface         | `POST /api/wa/ai/tos`             |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |

Return example:

```json
{
  "code": 0,
  "data": {
    "url": "https://business.facebook.com/latest/whatsapp_manager/business_ai?business_id=3306449316346035&asset_id=254612204393627"
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name | Field type | Field meaning                  |
| ---------- | ---------- | ------------------------------ |
| url        | string     | TOS agreement signing address. |

## 2. Agent qualifications

| Item                  | Content                                         |
| --------------------- | ----------------------------------------------- |
| Interface description | Verify whether the number can activate AI Agent |
| API interface         | `POST /api/wa/ai/eligibility`                   |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |

Return example:

```json
{
  "code": 0,
  "data": {
    "is_eligible": true
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name  | Field type | Field meaning                                                    |
| ----------- | ---------- | ---------------------------------------------------------------- |
| is_eligible | boolean    | Whether the number is qualified to activate Meta Business Agent. |

## 3. Agent access

| Item                  | Content                      |
| --------------------- | ---------------------------- |
| Interface Description | Activate AI Agent            |
| API interface         | `POST /api/wa/ai/onboarding` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "channel": "whatsapp"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                                                   |
| ----------------- | ---------- | ------------------------------------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                                                 |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`.                              |
| business_phone    | String     | Merchant WhatsApp number, country code required.                                |
| channel           | string     | The channel to open the AI Agent. WhatsApp scene fixed transmission `whatsapp`. |

Return example:

```json
{
  "code": 0,
  "data": {
    "agent_id": "pfbid07fLH9zgR2XRFM3686tB3DZDXjZRyHPHZxropdVZtWHwgFP8rCpXC75KzPg4PJ5X6gC9Uro3GjrWDznZGUi96jcDymd3X5JaYbvS3nl"
  },
  "message": "success"
}
```

Outgoing parameter fields:

| Field name | Field type | Field meaning                                                       |
| ---------- | ---------- | ------------------------------------------------------------------- |
| agent_id   | string     | Agent setting entity ID, used to specify agent configuration later. |

## 4. Agent settings

### 4.1 Query agent settings

| Item                  | Content                       |
| --------------------- | ----------------------------- |
| Interface description | Query agent settings          |
| API interface         | `POST /api/wa/ai/getSettings` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                                                                          |
| ----------------- | ---------- | ------------------------------------------------------------------------------------------------------ |
| appkey            | String     | Client WhatsApp application ID.                                                                        |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`.                                                     |
| business_phone    | String     | Merchant WhatsApp number, country code required.                                                       |
| agent_id          | string     | Optional. Specify the agent configuration ID; if empty, return all settings under the current channel. |

Return example:

```json
{
  "code": 0,
  "data": [
    {
      "followup": {
        "enabled": true,
        "followup_interval_in_seconds": 3600.0
      },
      "never_say_phrases": [],
      "agent_id": "pfbid07fLH9zgR2XRFM3686tB3DZDXjZRyHPHZxropdVZtWHwgFP8rCpXC75KzPg4PJ5X6gC9Uro3GjrWDznZGUi96jcDymd3X5JaYbvS3nl",
      "rollout": {
        "enabled": false
      },
      "channel": "whatsapp",
      "ai_audience": "EVERYONE",
      "handoff": {
        "message_selection": "DEFAULT",
        "message": "",
        "enabled": true
      }
    }
  ],
  "message": "success"
}
```

Outgoing parameter fields:

| Field name                            | Field type    | Field meaning                                                                                                                                                                            |
| ------------------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| agent_id                              | string        | Agent configuration unique ID.                                                                                                                                                           |
| channel                               | string        | Configure the applicable channel, the WhatsApp scenario is `whatsapp`.                                                                                                                   |
| rollout                               | object        | Agent enablement configuration.                                                                                                                                                          |
| rollout.enabled                       | boolean       | Whether to enable AI Agent.                                                                                                                                                              |
| handoff                               | object/null   | Switch to manual configuration; empty means not configured.                                                                                                                              |
| handoff.enabled                       | boolean       | Whether to release session control after sending a manual message.                                                                                                                       |
| handoff.message                       | string        | The message displayed to consumers when handoff is taken.                                                                                                                                |
| handoff.message_selection             | string        | Switch to manual message source, optional `DEFAULT`, `AGENT`, `CUSTOM`.                                                                                                                  |
| followup                              | object/null   | Follow-up configuration after the user has not responded for a long time; empty means not configured.                                                                                    |
| followup.enabled                      | boolean       | Whether to enable follow-up messages.                                                                                                                                                    |
| followup.followup_interval_in_seconds | integer       | How long to send a follow-up message after the user does not respond, in seconds; optional `0`, `300`, `900`, `1800`, `3600`, `7200`, `28800`, `86400`, `0` means follow-up is disabled. |
| followup.message                      | string        | Follow up message content.                                                                                                                                                               |
| ai_audience                           | string        | AI response audience, optional `EVERYONE`, `ALLOWLISTED_ONLY`.                                                                                                                           |
| never_say_phrases                     | array<string> | Actual return extension fields. The exact phrase that the AI ​​agent cannot include in the reply.                                                                                        |

### 4.2 Update agent settings

| Item                  | Content                          |
| --------------------- | -------------------------------- |
| Interface description | Update agent settings            |
| API interface         | `POST /api/wa/ai/updateSettings` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "followup": {
    "enabled": true,
    "followup_interval_in_seconds": 3600.0
  },
  "never_say_phrases": [],
  "agent_id": "pfbid07fLH9zgR2XRFM3686tB3DZDXjZRyHPHZxropdVZtWHwgFP8rCpXC75KzPg4PJ5X6gC9Uro3GjrWDznZGUi96jcDymd3X5JaYbvS3nl",
  "rollout": {
    "enabled": true
  },
  "channel": "whatsapp",
  "ai_audience": "EVERYONE"
}
```

Input parameter fields:

| Field name                            | Field type    | Field meaning                                                                                                                                                                                   |
| ------------------------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey                                | String        | Client WhatsApp application ID.                                                                                                                                                                 |
| messaging_product                     | String        | Messaging product type, fixedly passed `whatsapp`.                                                                                                                                              |
| business_phone                        | String        | Merchant WhatsApp number, country code required.                                                                                                                                                |
| agent_id                              | string        | Optional. Specifies the agent configuration ID to be updated; if not provided, the backend will position it according to the current channel.                                                   |
| rollout                               | object        | Agent enablement configuration.                                                                                                                                                                 |
| rollout.enabled                       | boolean       | Whether to enable AI Agent.                                                                                                                                                                     |
| handoff                               | object        | Switch to manual configuration.                                                                                                                                                                 |
| handoff.enabled                       | boolean       | Whether to release session control after transferring to manual; `true` means that the agent releases the control after sending the manual message, `false` means not to release.               |
| handoff.message                       | string        | Convert to manual prompt.                                                                                                                                                                       |
| handoff.message_selection             | string        | Switch to manual message source, optional `DEFAULT`, `AGENT`, `CUSTOM`; `DEFAULT` uses standard prompts, `AGENT` is generated by AI per session, and `CUSTOM` uses business custom copywriting. |
| followup                              | object        | Follow up message configuration.                                                                                                                                                                |
| followup.enabled                      | boolean       | Whether to enable follow-up.                                                                                                                                                                    |
| followup.followup_interval_in_seconds | integer       | Follow-up interval in seconds; optional `0`, `300`, `900`, `1800`, `3600`, `7200`, `28800`, `86400`, `0` means follow-up is disabled.                                                           |
| followup.message                      | string        | Follow up message content.                                                                                                                                                                      |
| ai_audience                           | string        | AI response audience, optional `EVERYONE`, `ALLOWLISTED_ONLY`; `EVERYONE` means all consumers, `ALLOWLISTED_ONLY` means only responding to whitelist consumers.                                 |
| never_say_phrases                     | array<string> | Exact phrases that the AI Agent cannot include in the reply; pass the complete replacement list when submitting, omitting it means unchanged, and an empty array means clearing it.             |

Return example:

```json
{
  "code": 0,
  "data": {
    "followup": {
      "enabled": true,
      "followup_interval_in_seconds": 3600.0
    },
    "never_say_phrases": [],
    "agent_id": "pfbid07fLH9zgR2XRFM3686tB3DZDXjZRyHPHZxropdVZtWHwgFP8rCpXC75KzPg4PJ5X6gC9Uro3GjrWDznZGUi96jcDymd3X5JaYbvS3nl",
    "rollout": {
      "enabled": true
    },
    "channel": "whatsapp",
    "ai_audience": "EVERYONE"
  },
  "message": "success"
}
```

Outgoing parameter field: Same as the outgoing parameter field of "Query Agent Settings".

## 5. Customer service whitelist

### 5.1 Obtain customer service whitelist

| Item                  | Content                           |
| --------------------- | --------------------------------- |
| Interface description | Obtain customer service whitelist |
| API interface         | `POST /api/wa/ai/listAllowlist`   |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |

Return example:

```json
{
  "code": 0,
  "data": [
    {
      "consumer_phone_number": "+628211685326",
      "id": "pfbid02DwY2aLau1j4bvTFWJ4vnuHLSu2T6gyGubZeHSriu79NAk3DyFgbnSmLhtftkErH3SRA1ZSK4x3tdsbDLgMr67Zz3y8YJxNnDu5y8ql"
    },
    {
      "consumer_phone_number": "+8615806046254",
      "id": "pfbid0ec3ub7JK27BCzGsNQGAh5bhKqzdiVNdTmQN6RcUsohvbGp1DuKUTynrGR6BwHHLb4P9TZbpaMhUe88ask5wnycm2GegwPgAZ1kBjLl"
    },
    {
      "consumer_phone_number": "+8613320237446",
      "id": "pfbid0wWc36GMt7saPE84kuq9Se6PkoVoaauyH1pqq8bUF35gVCEbYN2Y3zxf9Qgn1DdFgmBcNLXrsoeja8vtCar5kA2nT9WHv8MrME8bLzl"
    }
  ],
  "message": "success"
}
```

Outgoing parameter fields:

| Field name            | Field type | Field meaning                           |
| --------------------- | ---------- | --------------------------------------- |
| id                    | string     | The unique ID of the whitelist record.  |
| consumer_phone_number | string     | Consumer WhatsApp number, E.164 format. |

### 5.2 Add customer service whitelist

| Item                  | Content                        |
| --------------------- | ------------------------------ |
| Interface description | Add customer service whitelist |
| API interface         | `POST /api/wa/ai/addAllowlist` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "consumer_phone_number": "+8618679953358"
}
```

Input parameter fields:

| Field name            | Field type | Field meaning                                                |
| --------------------- | ---------- | ------------------------------------------------------------ |
| appkey                | String     | Client WhatsApp application ID.                              |
| messaging_product     | String     | Messaging product type, fixedly passed `whatsapp`.           |
| business_phone        | String     | Merchant WhatsApp number, country code required.             |
| consumer_phone_number | string     | Consumer WhatsApp number to be whitelisted, in E.164 format. |

Return example:

```json
{
  "code": 0,
  "data": {
    "consumer_phone_number": "+8618679953358",
    "id": "pfbid0cvuyQBmNJkNr1XoC5ZJs4dXM8RubfdrZYxz4sb12ztDR9d341xpTDrMfdPsAB79AXx4EpxkeGRaVPoftiFZAFRyF3mkTXroff2SqPl"
  },
  "message": "success"
}
```

Outgoing parameter field: Same as the outgoing parameter field in "Get customer service whitelist".

### 5.3 Delete customer service whitelist

| Item                  | Content                           |
| --------------------- | --------------------------------- |
| Interface description | Delete customer service whitelist |
| API interface         | `POST /api/wa/ai/deleteAllowlist` |

Request example:

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "entry_id": "pfbid0cvuyQBmNJkNr1XoC5ZJs4dXM8RubfdrZYxz4sb12ztDR9d341xpTDrMfdPsAB79AXx4EpxkeGRaVPoftiFZAFRyF3mkTXroff2SqPl"
}
```

Input parameter fields:

| Field name        | Field type | Field meaning                                      |
| ----------------- | ---------- | -------------------------------------------------- |
| appkey            | String     | Client WhatsApp application ID.                    |
| messaging_product | String     | Messaging product type, fixedly passed `whatsapp`. |
| business_phone    | String     | Merchant WhatsApp number, country code required.   |
| entry_id          | string     | ID of the whitelist record to be deleted.          |

Return example:

```json
{
  "code": 0,
  "data": null,
  "message": "success"
}
```
