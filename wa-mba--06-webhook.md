# 06 Webhook Receipt

This document describes WhatsApp `standby` Webhook receipts in the Meta Business Agent scenario.
While the Meta Business Agent or other sender on this number is handling the session, the business system acts as a passive listener, receiving live session events through the `standby` field.

Reference document: [WhatsApp Webhooks - standby]()

## 1. Usage scenarios

When Meta Business Agent is enabled, the same WhatsApp Business Phone Number will be shared by multiple senders.
For any consumer session, only one sender is currently the active handler, and the other senders are in standby state.

When the business system is in standby state, the system still needs to receive webhooks in order to:

- Maintain full session context: Business systems can synchronize consumer messages, Agent replies, and status receipts even when messages are processed by Meta Business Agents.
- Support manual takeover: When the business system obtains session control through Thread Control, customer service or business processes can continue processing based on the complete context.
- Monitor Agent behavior: The business system can record the content sent by the Meta Business Agent on behalf of the merchant.
- Tracking delivery results: The business system can observe the `sent`, `delivered`, `read` and other statuses of Agent outbound messages.

`standby` Webhook is to listen for events. After receiving this event, the business system usually only synchronizes, records, analyzes or triggers internal notifications. It should not automatically reply to the user just because it receives `standby.messages`. When you need to take over a session, you should first obtain active processing rights through the session control capability.

## 2. Event type

| Trigger scenario                                                                          | Event meaning            | Field path                     |
| ----------------------------------------------------------------------------------------- | ------------------------ | ------------------------------ |
| A WhatsApp user sends a message and the business system is not the current active handler | Inbound standby messages | `value.standby.messages`       |
| Meta Business Agent or other sender sending messages to WhatsApp users                    | Outbound message echoes  | `value.standby.message_echoes` |
| Message status updates sent by Meta Business Agent or other senders                       | Message status receipts  | `value.standby.statuses`       |
| Session control is transferred                                                            | Control change receipt   | `value.control_taken`          |

Field judgment suggestions:

- Prioritize event type identification through `field=standby`.
- In `value.standby`, the processing is divided into three types of arrays: `messages`, `message_echoes` and `statuses`.
- A callback payload may contain only one type of array; processing logic should not assume that all three arrays exist simultaneously.

## 3. Universal load structure

`standby` receipts use the standard outer structure of WhatsApp webhooks.

Common fields:

| Field name                          | Field type    | Field meaning                                                                    |
| ----------------------------------- | ------------- | -------------------------------------------------------------------------------- |
| field                               | string        | Webhook subscription field. standby receipts are fixed to `standby`.             |
| value.messaging_product             | string        | Messaging product type, WhatsApp scenario is `whatsapp`.                         |
| value.business_phone                | string        | Merchant WhatsApp number, platform-side extension field.                         |
| value.metadata.display_phone_number | string        | WhatsApp Business Phone Number Display number.                                   |
| value.metadata.phone_number_id      | string        | WhatsApp Business Phone Number ID.                                               |
| value.wabaId                        | string        | WhatsApp Business Account ID, platform-side extension field.                     |
| value.standby.contacts              | array<object> | Contact information. May appear in inbound messages and status receipts.         |
| value.standby.messages              | array<object> | Consumer inbound messages.                                                       |
| value.standby.message_echoes        | array<object> | Copies of outbound messages from senders other than the current business system. |
| value.standby.statuses              | array<object> | Outbound message status receipt.                                                 |

Contact fields:

| Field name   | Field type | Field meaning                                                         |
| ------------ | ---------- | --------------------------------------------------------------------- |
| profile.name | string     | WhatsApp user profile name.                                           |
| wa_id        | string     | WhatsApp user number identifier.                                      |
| user_id      | string     | WhatsApp user ID. May be returned when user ID capability is enabled. |

## 4. Inbound standby messages

When a WhatsApp user sends a message and the Meta Business Agent is the active handler, the business system receives `standby.messages`. This event indicates "what the user said", but does not mean that the business system can currently reply directly.

Message fields:

| Field name   | Field type | Field meaning                                                                                                       |
| ------------ | ---------- | ------------------------------------------------------------------------------------------------------------------- |
| id           | string     | WhatsApp message ID. Recommended as one of the idempotent primary keys.                                             |
| from         | string     | WhatsApp user number identifier.                                                                                    |
| from_user_id | string     | WhatsApp user ID. May be returned when user ID capability is enabled.                                               |
| timestamp    | string     | Message timestamp, Unix second level string.                                                                        |
| type         | string     | Message type, such as text, image, document, audio, video, location, contacts, interactive, button, reaction., etc. |
| text.body    | string     | Text message content, appears when `type=text`.                                                                     |
| interactive  | object     | Interactive message content, appears when `type=interactive`.                                                       |
| context      | object     | The context message of the reply or click, which may appear in interactive messages.                                |

### 4.1 Text inbound messages

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "profile": {
            "name": "xxx"
          },
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "messages": [
        {
          "from": "xxx",
          "from_user_id": "CN.xxx",
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABIYFjNFQjBENzRFNDc1QUY4MTlFQUQxQzEA",
          "timestamp": "1787885367",
          "text": {
            "body": "What products can you recommend?"
          },
          "type": "text"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 4.2 Interactive inbound messages

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "profile": {
            "name": "xxx"
          },
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "messages": [
        {
          "context": {
            "from": "xxx",
            "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjdCREY2RkE0RURGQTQ4QkEyRAA="
          },
          "from": "xxx",
          "from_user_id": "CN.xxx",
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABIYFjNFQjA0NjAwODg1MEI0RTk2QkVEQjMA",
          "timestamp": "1787886897",
          "type": "interactive",
          "interactive": {
            "type": "list_reply",
            "list_reply": {
              "id": "biz_ai_list_pantry_cat",
              "title": "Cloud Solutions",
              "description": "One-stop CPaaS and SaaS connectivity for enterprises."
            }
          }
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

## 5. Outbound message return

The business system receives `standby.message_echoes` when the Meta Business Agent or other sender on this number sends a message to the consumer. The content returned is a copy of the parameters submitted to the messaging API when sending, not the final rendered display content by the WhatsApp client.

Return fields:

| Field name                       | Field type | Field meaning                                                                                                                         |
| -------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| id                               | string     | WhatsApp message ID. Can be used to associate subsequent `statuses.id`.                                                               |
| timestamp                        | string     | Send timestamp, Unix second level string.                                                                                             |
| message.to                       | string     | Recipient WhatsApp user number ID.                                                                                                    |
| message.recipient                | string     | Recipient user ID. May be returned when user ID capability is enabled.                                                                |
| message.recipient_type           | string     | The recipient type, usually `individual`.                                                                                             |
| message.type                     | string     | Message type, such as text, template, image, document, audio, video, location, contacts, interactive, button, reaction., etc.         |
| message.biz_opaque_callback_data | string     | The business transparent transmission data carried when sending the message, which will be returned in the subsequent status receipt. |
| message.text                     | object     | Text message parameter, appears when `message.type=text`.                                                                             |
| message.interactive              | object     | Interactive message parameter, appears when `message.type=interactive`.                                                               |

### 5.1 Text outbound messages

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "message_echoes": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "timestamp": "1787885377",
          "message": {
            "to": "xxx",
            "recipient": "CN.xxx",
            "type": "text",
            "recipient_type": "individual",
            "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}",
            "text": {
              "body": "We can provide you with the following major global cloud communication products:\n* *SMS text message*: suitable for sending verification codes, notification reminders and marketing text messages.\n* *WhatsApp Business*: supports two-way interaction, template messages and automated customer service, very suitable for increasing user engagement.\n* *Viber and Zalo*: Helps companies reach specific regional markets (such as Southeast Asia and Eastern Europe) to achieve targeted marketing. \nThese products are ideal for user verification, transaction notifications and global customer service. Are you interested in a specific communication channel, or would you like to know the access rules for a specific country? ",
              "preview_url": "true"
            }
          }
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 5.2 Interactive list outbound messages

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "message_echoes": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjdCREY2RkE0RURGQTQ4QkEyRAA=",
          "timestamp": "1787886892",
          "message": {
            "to": "xxx",
            "recipient": "CN.xxx",
            "type": "interactive",
            "recipient_type": "individual",
            "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}",
            "interactive": {
              "type": "list",
              "body": {
                "text": "Browse NXCLOUD Communication Solutions"
              },
              "action": {
                "button": "View Options",
                "sections": [
                  {
                    "rows": [
                      {
                        "id": "biz_ai_list_coffee_cat",
                        "title": "Messaging Channels",
                        "description": "SMS, WhatsApp Business, Viber, and Zalo for global outreach."
                      },
                      {
                        "id": "biz_ai_list_pantry_cat",
                        "title": "Cloud Solutions",
                        "description": "One-stop CPaaS and SaaS connectivity for enterprises."
                      },
                      {
                        "id": "biz_ai_list_snack_cat",
                        "title": "Customer Engagement",
                        "description": "Tools for verification, support, and marketing campaigns."
                      }
                    ]
                  }
                ]
              }
            }
          }
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

## 6. Status receipt

Business systems receive `standby.statuses` when the status of messages sent by Meta Business Agent or other senders changes. Common statuses include `sent`, `delivered`, `read`.

Status field:

| Field name               | Field type | Field meaning                                                          |
| ------------------------ | ---------- | ---------------------------------------------------------------------- |
| id                       | string     | WhatsApp message ID, corresponding to `message_echoes.id`.             |
| status                   | string     | Message status, such as `sent`, `delivered`, `read`.                   |
| timestamp                | string     | Status occurrence timestamp, Unix second level string.                 |
| recipient_id             | string     | Recipient WhatsApp user number ID.                                     |
| recipient_user_id        | string     | Recipient user ID. May be returned when user ID capability is enabled. |
| biz_opaque_callback_data | string     | Business transparent transmission data carried when sending a message. |

### 6.1 sent

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "statuses": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "status": "sent",
          "timestamp": "1787885377",
          "recipient_id": "xxx",
          "recipient_user_id": "CN.xxx",
          "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 6.2 delivered

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "statuses": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "status": "delivered",
          "timestamp": "1787885378",
          "recipient_id": "xxx",
          "recipient_user_id": "CN.xxx",
          "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 6.3 read

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "statuses": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "status": "read",
          "timestamp": "1787885378",
          "recipient_id": "xxx",
          "recipient_user_id": "CN.xxx",
          "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

## 7. messaging_handovers control change receipt

When session control is transferred, the party losing control receives the `messaging_handovers` webhook.
This event is used to notify the business system that the current session has been taken over by another sender. For example, the business system obtains control from Meta Business Agent after sending a message, or releases control back to Meta Business Agent through Thread Control after manual processing is completed.

According to the session routing rules in the getting started guide:

- When the Meta Business Agent holds control, user messages go into the `standby` field.
- When the business system holds control, user messages enter the `messages` field.
- When control changes, the party losing control is notified through the `messaging_handovers` field.

Change of control fields:

| Field name                           | Field type | Field meaning                                                                            |
| ------------------------------------ | ---------- | ---------------------------------------------------------------------------------------- |
| field                                | string     | Webhook subscription field. Control change receipts are fixed to `messaging_handovers`.  |
| value.messaging_product              | string     | Messaging product type, WhatsApp scenario is `whatsapp`.                                 |
| value.business_phone                 | string     | Business WhatsApp number.                                                                |
| value.type                           | string     | Control change type, the current example is `control_taken`.                             |
| value.control_taken.metadata         | string     | Thread Control or the metadata string transparently transmitted in the take-over action. |
| value.recipient.display_phone_number | string     | Recipient WhatsApp Business Phone Number Display number.                                 |
| value.recipient.phone_number_id      | string     | Recipient WhatsApp Business Phone Number ID.                                             |
| value.sender.phone_number            | string     | The WhatsApp user number that triggered the change of control.                           |
| value.wabaId                         | string     | WhatsApp Business Account ID.                                                            |

### 7.1 Marketing messages trigger takeover

```json
{
  "field": "messaging_handovers",
  "value": {
    "business_phone": "xxx",
    "control_taken": {
      "metadata": "{\"reason\":\"MARKETING_MESSAGE\"}"
    },
    "messaging_product": "whatsapp",
    "recipient": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "sender": {
      "phone_number": "xxx"
    },
    "type": "control_taken",
    "wabaId": "xxx"
  }
}
```

### 7.2 Trigger takeover when there is no active controller

```json
{
  "field": "messaging_handovers",
  "value": {
    "business_phone": "xxx",
    "control_taken": {
      "metadata": "{\"reason\":\"NO_ACTIVE_CONTROLLER\"}"
    },
    "messaging_product": "whatsapp",
    "recipient": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "sender": {
      "phone_number": "xxx"
    },
    "type": "control_taken",
    "wabaId": "xxx"
  }
}
```

## 8. Access processing requirements

The receiving end is recommended to implement according to the following rules:

- Idempotent processing: use `phone_number_id`, event type, `messages.id` / `message_echoes.id` / `statuses.id`, `type`, `sender.phone_number` combination to remove duplicates.
- Fast response: The Webhook interface should return a successful response as soon as possible after receiving the event, and complex processing should enter the asynchronous queue.
- Fault-tolerant parsing: `contacts`, `messages`, `message_echoes`, `statuses`, `control_taken` should all be treated as optional fields.
- Session Archiving: Write user inbound messages, Agent outbound postbacks, status receipts, and control changes to the same session timeline.
- Control right verification: Only when the business system is the active handler will it proactively reply to the user; standby events are only listened to by default.
- Handover state update: After receiving `messaging_handovers`, the internal session control state should be refreshed to avoid continuing to route user messages according to the old state.
- Transparent data association: Prioritize using `biz_opaque_callback_data` and `control_taken.metadata` to associate platform internal messages, channels, sources or business documents.

## 9. Acceptance suggestions

Joint debugging should cover at least the following scenarios:

| Scenario                                                            | Expected results                                                                                                                         |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| The Agent holds control and the user sends text                     | The business system receives `standby.messages` and does not automatically reply.                                                        |
| Agent sends a text message                                          | The business system receives `standby.message_echoes` and can record the message content.                                                |
| Agent sends the interactive list, and the user clicks on the option | The business system first receives `standby.message_echoes`, and then receives `interactive.list_reply` in `standby.messages`.           |
| Agent message delivered and read                                    | The business system receives `standby.statuses` and can use `id` to associate outbound messages.                                         |
| Session control is taken over by another sender                     | The party that lost control receives `messaging_handovers` and updates the internal session state according to `control_taken.metadata`. |
| Repeated delivery of the same event                                 | The business system is idempotent and does not trigger business actions repeatedly.                                                      |
