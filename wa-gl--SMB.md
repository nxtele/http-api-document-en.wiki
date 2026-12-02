#SMB coexistence

## SMB

You can configure embedded registration to allow business customers to access using their existing WhatsApp Business app account and phone number. Customers who successfully connect after selecting this option will be able to use your app to message their customers at scale, while still messaging one-to-one through the WhatsApp Business app, with message history synced between the two apps.

1. Synchronize historical contact data of personal account smb_app_state_sync
2. Synchronize historical chat history between personal account and contacts
3. Messages sent by personal accounts through WhatsApp devices, message mirroring synchronization smb_message_echoes

### smb_app_state_sync

One or more WhatsApp contacts in the WhatsApp Business app that describe the business customer.

#### Trigger event:

- The solution provider synchronizes the WhatsApp contacts of a business customer who has accessed through the WhatsApp Business app phone number
- Add, edit or remove WhatsApp contacts for business customers using the WhatsApp Business app phone number, accessed by the solution provider

#### Response parameters

| Parameter name    | Type                         | Description                                                   |
| ----------------- | ---------------------------- | ------------------------------------------------------------- |
| field             | String                       | Event fixed value: `smb_app_state_sync`                       |
| value             | Object                       | event body                                                    |
| business_phone    | String                       | Business customer company phone number                        |
| messaging_product | String                       | Messaging product type, fixed value `whatsapp`                |
| metadata          | **Metadata Object**          | Number meta information                                       |
| state_sync        | array[**State Sync Object**] | Contact synchronization list                                  |
| wabaId            | String                       | Business customer’s WhatsApp Business business account number |

- Metadata Object parameters:

| Parameter name       | Type   | Description               |
| -------------------- | ------ | ------------------------- |
| display_phone_number | String | Displayed merchant number |
| phone_number_id      | String | Business phone number ID  |

- State Sync Object parameters:

| Parameter name | Type                      | Description                                         |
| -------------- | ------------------------- | --------------------------------------------------- |
| type           | String                    | Synchronization object type, currently `contact`    |
| contact        | **Contact Object**        | Contact information                                 |
| action         | String                    | Contact action: `add` (add/edit), `remove` (remove) |
| metadata       | **State Metadata Object** | Synchronization event meta information              |

- Contact Object parameters:

| Parameter name | Type   | Description                                                                |
| -------------- | ------ | -------------------------------------------------------------------------- |
| full_name      | String | Full name of contact                                                       |
| phone_number   | String | Contact phone number; the anonymization scenario may be missing            |
| user_id        | String | User BSUID                                                                 |
| parent_user_id | String | User parent BSUID; omitted if parent BSUID is not enabled                  |
| username       | String | User account in anonymization scenario; may be omitted when not anonymized |

- State Metadata Object parameters:

| Parameter name | Type   | Description                                                          |
| -------------- | ------ | -------------------------------------------------------------------- |
| timestamp      | String | Unix timestamp, indicating the time when the contact change occurred |

#### webhook

```json
{
  "field": "smb_app_state_sync",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "state_sync": [
      {
        "type": "contact",
        "contact": {
          "full_name": "xxx",
          "phone_number": "628786xxx78"
        },
        "action": "add",
        "metadata": {
          "timestamp": "1756977333478"
        }
      },
      {
        "type": "contact",
        "contact": {
          "full_name": "xxx",
          "username": "@testusername",
          "user_id": "US.13491208655302741918",
          "parent_user_id": "US.ENT.506847293015824"
        },
        "action": "add",
        "metadata": {
          "timestamp": "1756977333478"
        }
      },
      {
        "type": "contact",
        "contact": {
          "full_name": "\u202a+852xxx3859\u202c",
          "phone_number": "85238xxx859",
          "user_id": "US.13491208655302741918"
        },
        "action": "add",
        "metadata": {
          "timestamp": "1756977333478"
        }
      },
      {
        "type": "contact",
        "contact": {
          "full_name": "\u202a+551xxx65\u202c",
          "phone_number": "551xxxx2065",
          "user_id": "US.13491208655302741918",
          "parent_user_id": "US.ENT.506847293015824"
        },
        "action": "add",
        "metadata": {
          "timestamp": "1756977333478"
        }
      }
    ],
    "wabaId": "xxx"
  }
}
```

### history

Describe the WhatsApp Business app chat history of a merchant who has chosen to share chat history with the solution provider, or the merchant's decision to refuse to share the chat history.

#### Trigger event

- The solution provider synchronizes the WhatsApp Business app chat history of a business customer who has accessed through the WhatsApp Business app phone number and has agreed to share their chat history
- Solution provider synchronizes WhatsApp Business app chat history of a business customer who has accessed via WhatsApp Business app phone number but refuses to share their chat history

#### Chat record content

If the merchant has approved chat history sharing when the solution provider requests it, a series of history webhooks are triggered that describe all messages sent or received within 180 days since the merchant connected to the cloud API.

- Messages in group chats will not be included
- Media messages will not contain the material number; however, other history webhooks containing the media message material number will be sent separately, but only for media messages sent within 14 days of access

Note that for efficiency, a single webhook may describe thousands of messages, so we recommend that you first obtain its content and then process the content asynchronously.

- Shared message history
  If a merchant chooses to share its message history with you, a series of history webhooks are triggered that describe every message sent to or received from a WhatsApp user during a specified time period.
- Unshared message records
  If a merchant chooses not to share its message history with you, a history webhook with error code 2593109 is triggered. The case is as follows

#### Stages and Blocks

Webhook is divided into three historical stages, of which day 0 represents the time when merchants access the cloud API:

- Phase 0: Day 0 to Day 1
- Phase 1: Day 1 to Day 90
- Phase 2: Day 90 to Day 180

For each stage, the chat webhook may be sent in separate chunks, depending on the total number of messages in the conversation.

- You can use the `chunk_order` parameter value to order the chunks, since they may not be served in order.
- You can use the `phase` parameter value to monitor phase progress. A value of `2` indicates that the current phase is complete.
- You can use the `progress` parameter value to monitor overall progress. A value of `100` indicates that synchronization is complete.

If no chat history is available at a stage, the corresponding webhook will not be sent.

#### Response parameters

| Parameter name    | Type                      | Description                                       |
| ----------------- | ------------------------- | ------------------------------------------------- |
| field             | String                    | Event fixed value: `history`                      |
| value             | Object                    | event body                                        |
| business_phone    | String                    | Business customer company phone number            |
| messaging_product | String                    | Messaging product type, fixed value `whatsapp`    |
| metadata          | **Metadata Object**       | Number meta information                           |
| history           | array[**History Object**] | History synchronization block list                |
| messages          | array[**Message Object**] | Message list in media space compensation scenario |
| wabaId            | String                    | Business customer WABA ID                         |

- Metadata Object parameters:

| Parameter name       | Type   | Description               |
| -------------------- | ------ | ------------------------- |
| display_phone_number | String | Displayed merchant number |
| phone_number_id      | String | Business phone number ID  |

- History Object parameters:

| Parameter name | Type                        | Description                                                                                      |
| -------------- | --------------------------- | ------------------------------------------------------------------------------------------------ |
| metadata       | **History Metadata Object** | History block metadata                                                                           |
| threads        | array[**Thread Object**]    | Session thread list                                                                              |
| errors         | array[**Error Object**]     | History synchronization failure information (for example, the merchant refuses to share history) |

- History Metadata Object parameters:

| Parameter name | Type    | Description                                                            |
| -------------- | ------- | ---------------------------------------------------------------------- |
| phase          | Integer | Synchronization phase: `0` (day 0-1), `1` (day 1-90), `2` (day 90-180) |
| chunk_order    | Integer | Chunk sequence number within the stage                                 |
| progress       | Integer | Overall synchronization progress percentage (0-100)                    |

- Thread Object parameters:

| Parameter name | Type                      | Description                                                     |
| -------------- | ------------------------- | --------------------------------------------------------------- |
| id             | String                    | Contact phone number; may be missing in anonymization scenarios |
| messages       | array[**Message Object**] | List of messages under this conversation                        |
| context        | array[**Context Object**] | context object                                                  |

- Thread Message Object parameters:

| Parameter name | Type   | Description         |
| -------------- | ------ | ------------------- |
| id             | String | WhatsApp message ID |
| timestamp      | String | Unix timestamp      |

String <br>
| from | String | Sender number; anonymization scenario may be missing |
| text/image/interactive/errors | Object/array | The message body corresponding to `type` |
| history_context | **History Context Object** | Historical context information (direction and status) |
| context | **Context Object** | Reference to the message context (returned if exists) |
| from_user_id | String | Sender BSUID |
| from_parent_user_id | String | Sender parent BSUID |

- Thread Context Object parameters:

| Parameter name | Type   | Description                                                     |
| -------------- | ------ | --------------------------------------------------------------- |
| wa_id          | String | Contact phone number; may be missing in anonymization scenarios |
| user_id        | String | User BSUID                                                      |
| parent_user_id | String | User parent BSUID                                               |
| username       | String | Anonymized account                                              |

- History Context Object parameters:

| Parameter name | Type    | Description                                                               |
| -------------- | ------- | ------------------------------------------------------------------------- |
| status         | String  | Message status: `DELIVERED`, `ERROR`, `PENDING`, `PLAYED`, `READ`, `SENT` |
| from_me        | boolean | Whether sent by the merchant                                              |

- Error Object parameters:

| Parameter name | Type    | Description                          |
| -------------- | ------- | ------------------------------------ |
| code           | Integer | error code                           |
| title          | String  | Error title                          |
| message        | String  | Error message                        |
| error_data     | Object  | Error extended information (details) |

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

---

10. Quote message parameters:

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

11. reaction message parameters:

| Parameter name | Type   | Required | Example value                                       | Description                                     |
| -------------- | ------ | -------- | --------------------------------------------------- | ----------------------------------------------- |
| reaction       | Object | No       | [Reference request example](# mood message example) | Mood message content, type=reaction is required |

- reaction object parameters:

| Parameter name  | Type   | Required | Example value | Description                                                                                   |
| --------------- | ------ | -------- | ------------- | --------------------------------------------------------------------------------------------- |
| meta_message_id | String | Yes      | -             | meta message id                                                                               |
| message_id      | String | Yes      | -             | Message reply id, for example: wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYEkVCQkE4NjdGRUE5RDgyQzg0RAA= |
| emoji           | String | Yes      | -             | Expression Example: "❤️"                                                                      |

12. button object parameters:

| Parameter name | Type   | Description              |
| -------------- | ------ | ------------------------ |
| text           | String | Button default text      |
| payload        | String | Invisible special string |

#### webhook

```json
{
  "field": "history",
  "value": {
    "business_phone": "xxx",
    "history": [
      {
        "metadata": {
          "phase": 0,
          "chunk_order": 1,
          "progress": 100
        },
        "threads": [
          {
            "id": "447xxx736",
            "messages": [
              {
                "from": "447xxx736",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgMNDQ3NzEwMTczNzM2FQIAEhgSRDExQTYyMjc0RjVDNTlBOENBAA==",
                "timestamp": "1756977261",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgMNDQ3NzEwMTczNzM2FQIAEhgSMMDMyNTU5RTlGQjY5NEIxQUI2AA==",
                "timestamp": "1756956364",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgMNDQ3NzEwMTczNzM2FQIAEhgSQTE4QTg0MTU2MkQ1QzlDQThEAA==",
                "timestamp": "1756889400",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgMNDQ3NzEwMTczNzM2FQIAEhgSNDY2MUE2RjdGQTYzMTAyMDI4AA==",
                "timestamp": "1756709184",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "447xxx736",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgMNDQ3NzEwMTczNzM2FQIAEhgSRjk1QkJFREU4OURBMzlFMEFBAA==",
                "timestamp": "1756709077",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "447xxx736",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgMNDQ3NzEwMTczNzM2FQIAEhgSNTQyMzRDNUZCMTNFNkQyM0Q1AA==",
                "timestamp": "1754298556",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "447xxx736",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgMNDQ3NzEwMTczNzM2FQIAEhgSMjczNzMyM0ZEOUVFQkZDREE4AA==",
                "timestamp": "1754298423",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              }
            ]
          },
          {
            "messages": [
              {
                "from": "86133xxx446",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABIYFDNBNkIwNDdFRDNCRTNGODQyM0JDAA==",
                "timestamp": "1756958075",
                "text": {
                  "body": "364"
                },
                "type": "text",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "551xxx066",
                "from_user_id": "US.13491208655302741918",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYEjlDQkQyMDgyNDRDM0VDQ0RGMgA=",
                "timestamp": "1756718044",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "read",
                  "from_me": true
                }
              },
              {
                "from": "551xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFjNFQjBBMEMwMDc3MDY2MTE3OTZBM0EA",
                "timestamp": "1756717440",
                "text": {
                  "body": "1234567890"
                },
                "type": "text",
                "history_context": {
                  "status": "read",
                  "from_me": true
                }
              },
              {
                "from": "8613xxx446",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABIYFDNBRTM4NDU0RDZFNDVERENFM0Y4AA==",
                "timestamp": "1756717325",
                "text": {
                  "body": "3q"
                },
                "type": "text",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "5512xxx66",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBOUMyQURGMDk3Q0I1RTBFNzBDAA==",
                "timestamp": "1756716515",
                "text": {
                  "body": "Hello hi"
                },
                "type": "text",
                "history_context": {
                  "status": "read",
                  "from_me": true
                }
              },
              {
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABIYFDNBMThEOUZEQjFBOTkwMUE3MzhDAA==",
                "timestamp": "1756714179",
                "text": {
                  "body": "Happy beginning"
                },
                "type": "text",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYEjI1NUNFQTRBNkIwMkE4QkY3RQA=",
                "timestamp": "1756710767",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "read",
                  "from_me": true
                }
              },
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBQjAwNzI3QkVCOTFEOTUyMTVDAA==",
                "timestamp": "1756709332",
                "text": {
                  "body": "Canglong"
                },
                "type": "text",
                "history_context": {
                  "status": "read",
                  "from_me": true
                }
              },
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBREI5MjY5RTgwNkQ1QTI2RThFAA==",
                "timestamp": "1752719536",
                "text": {
                  "body": "123456789"
                },
                "type": "text",
                "history_context": {
                  "status": "delivered",
                  "from_me": true
                }
              }
            ]
          },
          {
            "id": "628xxx678",
            "messages": [
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYIEI2RDgyNUVENTcxMTExMjUyRUJDOUQ1NURFNjgzRjgxAA==",
                "timestamp": "1755764541",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending",
                  "from_me": true
                }
              }
            ]
          },
          {
            "id": "5512xxx065",
            "messages": [
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBRTMxMTdBOTRFQTFERkEwNTE0AA==",
                "timestamp": "1752853979",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "delivered",
                  "from_me": true
                }
              }
            ]
          },
          {
            "id": "852xxx859",
            "messages": [
              {
                "from": "852xxx859",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgLODUyMzg1MzM4NTkVAgASGBIxNjQ4MUZFODZEMzhEMTcwRDkA",
                "timestamp": "1752719539",
                "text": {
                  "body": "simon123"
                },
                "type": "text",
                "history_context": {
                  "status": "pending"
                }
              }
            ]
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

```json
{
  "field": "history",
  "value": {
    "business_phone": "xxx",
    "history": [
      {
        "metadata": {
          "phase": 1,
          "chunk_order": 1,
          "progress": 100
        },
        "threads": [
          {
            "id": "6287xxx678",
            "messages": [
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYIEJDM0RGMzQyMUU1NkE4Q0FEMEExNEU5OTU3NEIzRURCAA==",
                "timestamp": "1755764476",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending",
                  "from_me": true
                }
              },
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYIDNCQUQ4RDZFNzFCM0JGRTk2NEQ2NDgyQkNGN0MwRkIwAA==",
                "timestamp": "1755754947",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending",
                  "from_me": true
                }
              },
              {
                "context": {
                  "from": "6287xxx678",
                  "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABIYEjBCMEExMjExMDY1MzQ3NkM0MgA="
                },
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBNDAyRjg2MzE0ODQ0QTY5MDA5AA==",
                "timestamp": "1755748593",
                "type": "interactive",
                "interactive": {
                  "type": "call_permission_reply",
                  "call_permission_reply": {
                    "response": "accept",
                    "expiration_timestamp": 1756353390,
                    "response_source": "user_action"
                  }
                },
                "history_context": {
                  "status": "delivered",
                  "from_me": true
                }
              },
              {
                "from": "6287xxx678",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNjI4Nzg2ODU3MjY3OBUCABIYEjBCMEExMjExMDY1MzQ3NkM0MgA=",
                "timestamp": "1755748586",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "5512xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBQkU4NERGN0EwQTBERTVEQzc5AA==",
                "timestamp": "1755748580",
                "text": {
                  "body": "1"
                },
                "type": "text",
                "history_context": {
                  "status": "delivered",
                  "from_me": true
                }
              }
            ]
          },
          {
            "id": "5512xxx065",
            "messages": [
              {
                "from": "5512xxx065",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NRUCABIYEjM2MTkzQ0MzRDMwMUI1NTJCNAA=",
                "timestamp": "1752830864",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "551xxx066",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBQjk2RjdGNkVEMzBGMjZGRDcyAA==",
                "timestamp": "1752809278",
                "text": {
                  "body": "Hello"
                },
                "type": "text",
                "history_context": {
                  "status": "delivered",
                  "from_me": true
                }
              }
            ]
          },
          {
            "id": "852xxx59",
            "messages": [
              {
                "from": "8523xxx59",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgLODUyMzg1MzM4NTkVAgASGBJBMEU5NDlBQkE1NTJENjZGRDQA",
                "timestamp": "1752719505",
                "errors": [
                  {
                    "code": 131051,
                    "title": "Message type unknown",
                    "message": "Message type unknown",
                    "error_data": {
                      "details": "Unsupported message received"
                    }
                  }
                ],
                "type": "errors",
                "history_context": {
                  "status": "pending"
                }
              },
              {
                "from": "551xxx066",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgNNTUxMjkyMDAyMjA2NhUCABEYFDNBNTVEQ0RBOTMwNDI5REYyRDIyAA==",
                "timestamp": "1752719502",
                "text": {
                  "body": "123456"
                },
                "type": "text",
                "history_context": {
                  "status": "delivered",
                  "from_me": true
                }
              }
            ]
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

```json
{
  "field": "history",
  "value": {
    "business_phone": "xxx",
    "history": [
      {
        "metadata": {
          "phase": 2,
          "chunk_order": 1,
          "progress": 100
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

The following webhook example shows two conversations: one includes text and video messages sent to a WhatsApp user and that user's replies; the other includes a text message thanking another WhatsApp user for placing an order.
The media content in the first conversation is omitted here; a second webhook is triggered to describe that media content.

```json
{
  "field": "history",
  "value": {
    "business_phone": "15557522905",
    "history": [
      {
        "metadata": {
          "phase": 0,
          "chunk_order": 1,
          "progress": 55
        },
        "threads": [
          {
            "id": "16505551234",
            "messages": [
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgLMTY0NjcwNDM1OTUVAgARGBIyNDlBOEI5QUQ4NDc0N0FCNjMA",
                "timestamp": "1739230955",
                "type": "text",
                "text": {
                  "body": "Here's the info you requested!"
                },
                "history_context": {
                  "status": "READ"
                }
              },
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.QyNUEHBgLMTY0NjcwNDM1OTUVAgARGBI1Rj3NEYxMzAzMzQ5MkEA",
                "timestamp": "1739230970",
                "type": "media_placeholder",
                "history_context": {
                  "status": "PLAYED"
                }
              },
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.N0FCNjMAHBgLMTY0NjcwNDM1OTUVAgARGBIyNDlBOEI5QUQ4NDc0",
                "timestamp": "1739230970",
                "type": "text",
                "text": {
                  "body": "Thanks!"
                },
                "history_context": {
                  "status": "READ"
                }
              }
            ]
          },
          {
            "id": "12125557890",
            "messages": [
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.BIyNDlBOEI5N0FCNjMAHBgLMTY0NjcwNDM1OTUVAgARGQUQ4NDc0",
                "timestamp": "1739230970",
                "type": "text",
                "text": {
                  "body": "Thanks for your order! As a thank you, use code THANKS30 to get 30% of your next order."
                },
                "history_context": {
                  "status": "DELIVERED"
                }
              }
            ]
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

Use the following fields to distinguish message direction:

| Field            | Direction                  | Description                                                      |
| ---------------- | -------------------------- | ---------------------------------------------------------------- |
| messages[]       | Inbound (user → business)  | Messages sent by users to the business.                          |
| message_echoes[] | Outbound (business → user) | Messages sent by the business through the WhatsApp Business App. |

The following webhook example includes both `messages[]` and `message_echoes[]`.

```json
{
  "field": "history",
  "value": {
    "business_phone": "15557522905",
    "history": [
      {
        "metadata": {
          "phase": 0,
          "chunk_order": 1,
          "progress": 55
        },
        "threads": [
          {
            "id": "16505551234",
            "messages": [
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.HBgLMTY0NjcwNDM1OTUVAgARGBIyNDlBOEI5QUQ4NDc0N0FCNjMA",
                "timestamp": "1739230955",
                "type": "text",
                "text": {
                  "body": "Here's the info you requested!"
                },
                "history_context": {
                  "status": "READ"
                }
              },
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.QyNUEHBgLMTY0NjcwNDM1OTUVAgARGBI1Rj3NEYxMzAzMzQ5MkEA",
                "timestamp": "1739230970",
                "type": "media_placeholder",
                "history_context": {
                  "status": "PLAYED"
                }
              },
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.N0FCNjMAHBgLMTY0NjcwNDM1OTUVAgARGBIyNDlBOEI5QUQ4NDc0",
                "timestamp": "1739230970",
                "type": "text",
                "text": {
                  "body": "Thanks!"
                },
                "history_context": {
                  "status": "READ"
                }
              }
            ],
            "message_echoes": [
              {
                "from": "xxx",
                "to": "xxx",
                "id": "wamid.HBgNODYxODk1NTQxMDc4NBUCABEYIEE1NzE3NTA2QTc1NTlFMTBCQUFDNDU3NThFRUU3QzQ5AA==",
                "timestamp": "1775134736",
                "type": "text",
                "text": {
                  "body": "Here's the info you requested!"
                }
              }
            ]
          },
          {
            "id": "12125557890",
            "messages": [
              {
                "from": "xxx",
                "from_user_id": "US.13491208655302741918",
                "from_parent_user_id": "US.ENT.506847293015824",
                "id": "wamid.BIyNDlBOEI5N0FCNjMAHBgLMTY0NjcwNDM1OTUVAgARGQUQ4NDc0",
                "timestamp": "1739230970",
                "type": "text",
                "text": {
                  "body": "Thanks for your order! As a thank you, use code THANKS30 to get 30% of your next order."
                },
                "history_context": {
                  "status": "DELIVERED"
                }
              }
            ]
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

The following webhook example describes media content sent by a user to the business.

```json
{
  "field": "history",
  "value": {
    "business_phone": "xxx",
    "messages": [
      {
        "from": "xxx",
        "from_user_id": "US.13491208655302741918",
        "from_parent_user_id": "US.ENT.506847293015824",
        "id": "wamid.QyNUEHBgLMTY0NjcwNDM1OTUVAgARGBI1Rj3NEYxMzAzMzQ5MkEA",
        "image": {
          "caption": "Black Prince echeveria",
          "id": "24230790383178626",
          "mime_type": "image/jpeg",
          "sha256": "3f9d94d399fa61c191bc1d4ca71375a035cd9b9f5b1128e1f0963a415c16b0cc"
        },
        "timestamp": "1738796547",
        "type": "image"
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

The following webhook example describes media content sent by the business to a user.

```json
{
  "field": "history",
  "value": {
    "business_phone": "xxx",
    "message_echoes": [
      {
        "from": "xxx",
        "to": "xxx",
        "id": "wamid.HBgNODYxODk1NTQxMDc4NBUCABEYIEE1NzE3NTA2QTc1NTlFMTBCQUFDNDU3NThFRUU3QzQ5AA==",
        "timestamp": "1775134736",
        "type": "image",
        "image": {
          "mime_type": "image/jpeg",
          "sha256": "KGwn+TefxWcXlTzpvwAFZSKs0SBnUVabAhSw5H9Z4ao=",
          "id": "1432671975257295"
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

#### Chat history sharing was declined

```json
{
  "field": "history",
  "value": {
    "business_phone": "xxx",
    "history": [
      {
        "errors": [
          {
            "code": 2593109,
            "title": "History sync is turned off by the business from the WhatsApp Business App",
            "message": "History sync is turned off by the business from the WhatsApp Business App",
            "error_data": {
              "details": "History sharing is turned off by the business."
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

### smb_message_echoes

Describes messages sent by a business through the WhatsApp Business App or a supported companion device to a WhatsApp user.

#### Trigger event

- The business sends a message to a WhatsApp user through the WhatsApp Business App or a supported companion device.

#### Response parameters

| Parameter         | Type                           | Description                                 |
| ----------------- | ------------------------------ | ------------------------------------------- |
| field             | String                         | Fixed event value: `smb_message_echoes`.    |
| value             | Object                         | Event payload.                              |
| business_phone    | String                         | Business phone number.                      |
| messaging_product | String                         | Messaging product; fixed value `whatsapp`.  |
| metadata          | **Metadata Object**            | Phone number metadata.                      |
| message_echoes    | array[**Message Echo Object**] | Messages mirrored from the business device. |
| contacts          | array[**Contact Object**]      | Contact data.                               |
| wabaId            | String                         | Business WABA ID.                           |

- Metadata Object parameters:

| Parameter            | Type   | Description                      |
| -------------------- | ------ | -------------------------------- |
| display_phone_number | String | Displayed business phone number. |
| phone_number_id      | String | Business phone number ID.        |

- Message Echo Object parameters:

| Parameter              | Type   | Description                                                                |
| ---------------------- | ------ | -------------------------------------------------------------------------- |
| from                   | String | Business sender number.                                                    |
| to                     | String | Recipient number; may be absent when anonymization is enabled.             |
| to_user_id             | String | User BSUID.                                                                |
| to_parent_user_id      | String | User parent BSUID.                                                         |
| id                     | String | WhatsApp message ID.                                                       |
| timestamp              | String | Unix timestamp.                                                            |
| type                   | String | Message type, such as `text`, `interactive`, `image`, `revoke`, or `edit`. |
| text/image/interactive | Object | Message body corresponding to `type`.                                      |

- Contact Object parameters:

| Parameter      | Type   | Description                                                    |
| -------------- | ------ | -------------------------------------------------------------- |
| profile        | Object | Profile object.                                                |
| wa_id          | String | Recipient number; may be absent when anonymization is enabled. |
| user_id        | String | User BSUID.                                                    |
| parent_user_id | String | User parent BSUID.                                             |

- Profile Object parameters:

| Parameter | Type   | Description                                                          |
| --------- | ------ | -------------------------------------------------------------------- |
| name      | String | Display name of the WhatsApp user.                                   |
| username  | String | Anonymous account of the WhatsApp user, if anonymization is enabled. |

```json
{
  "field": "smb_message_echoes",
  "value": {
    "business_phone": "xxx",
    "message_echoes": [
      {
        "from": "xxx",
        "to": "8613xxx446",
        "to_user_id": "uUS.13491208655302741918",
        "to_parent_user_id": "US.11815799212886844830",
        "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYFDNBQ0Q5Qjg3OUZBQkZERTQ4NDIxAA==",
        "timestamp": "1756977414",
        "text": {
          "body": "Testing test"
        },
        "type": "text"
      }
    ],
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
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

### Message deleted by the business account

```json
{
  "field": "smb_message_echoes",
  "value": {
    "business_phone": "xxx",
    "contacts": [
      {
        "user_id": "CN.1163458429160977",
        "wa_id": "xxx"
      }
    ],
    "message_echoes": [
      {
        "from": "xxx",
        "to": "xxx",
        "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABEYFDJBMTM5ODk5MzhDMTA4NzNCMDlBAA==",
        "timestamp": "1776306632",
        "type": "revoke",
        "revoke": {
          "original_message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABEYFDJBQUMyRERCQzcxNDg5QzYzQzhGAA=="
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

### Message edited by the business account

```json
{
  "field": "smb_message_echoes",
  "value": {
    "business_phone": "xxx",
    "contacts": [
      {
        "user_id": "CN.1163458429160977",
        "wa_id": "xxx"
      }
    ],
    "message_echoes": [
      {
        "from": "xxx",
        "to": "xxx",
        "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABEYFDJBQjMyN0JBNTVCRTI5QUU1NURBAA==",
        "timestamp": "1776307126",
        "type": "edit",
        "edit": {
          "original_message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABEYFDJBODQzOEREMjI5MDk1RjFGRThFAA==",
          "message": {
            "type": "text",
            "text": {
              "body": "Happy beginning"
            }
          }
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

### Original message sent by the business account (the edited message is shown above)

```json
{
  "field": "smb_message_echoes",
  "value": {
    "business_phone": "xxx",
    "contacts": [
      {
        "user_id": "CN.1163458429160977",
        "wa_id": "xxx"
      }
    ],
    "message_echoes": [
      {
        "from": "xxx",
        "to": "xxx",
        "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABEYFDJBODQzOEREMjI5MDk1RjFGRThFAA==",
        "timestamp": "1776307114",
        "text": {
          "body": "Happy"
        },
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
}
```

### Delivery receipt for a business app message sent to a user (see the status webhook for field meanings)

```json
{
  "app_id": "6761",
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
      "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYFDNBQ0Q5Qjg3OUZBQkZERTQ4NDIxAA==",
      "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYFDNBQ0Q5Qjg3OUZBQkZERTQ4NDIxAA==",
      "recipient_id": "8613xxx446",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "delivered",
      "timestamp": "1756977415"
    }
  ],
  "wabaId": "xxx"
}
```

### Read receipt for a business app message sent to a user (see the status webhook for field meanings)

```json
{
  "app_id": "6761",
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
      "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYFDNBQ0Q5Qjg3OUZBQkZERTQ4NDIxAA==",
      "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYFDNBQ0Q5Qjg3OUZBQkZERTQ4NDIxAA==",
      "recipient_id": "861xxx446",
      "recipient_user_id": "US.13491208655302741918",
      "parent_recipient_user_id": "US.ENT.506847293015824",
      "status": "read",
      "timestamp": "1756978757"
    }
  ],
  "wabaId": "xxx"
}
```

### Additional note: error code 131051

Error code `131051` during history synchronization is expected. It means the history payload contains an unsupported message type.

**Recommendation:**

- Handle this error gracefully: log it and skip the unsupported message instead of treating the entire sync as failed.

### Summary recommendations

- **Deduplicate by `wamid`:** Use `wamid` as the unique identifier across webhook payloads.
- **Do not rely on webhook delivery order:** Sort by timestamp.
- **Match media:** Link media content to messages by `wamid`.
- **Process contacts idempotently:** Deduplicate contacts by phone number.
- **Handle error 131051:** Log and skip unsupported message types.

## Questions and answers

### 1. Can `messages[]` and `message_echoes[]` appear together in a history webhook?

**Answer: Yes, they can appear together.**

Their distinction is based on **message direction**, regardless of whether the message contains media.

**Definitions:**

- `messages[]`: Inbound messages (user → business).
- `message_echoes[]`: Outbound messages (business → user, sent through the WhatsApp Business App).

**Key points:**

- A history webhook payload can include both fields, whether the messages contain media or not.
- If a conversation includes inbound and outbound messages, one history chunk can contain both `messages[]` and `message_echoes[]`.
- Media messages appear as `media_placeholder` in either field; a separate media webhook carries the actual content.

**Recommendations:**

- Process both `messages[]` and `message_echoes[]` when parsing a history webhook.
- Determine message direction from the field name.
- Use `wamid` to link each `media_placeholder` with its later media webhook.

---

### 2. Delivery order of `smb_message_echoes`, `history`, and `smb_app_state_sync`

**There is no guaranteed delivery order.**

**Key points:**

- The `smb_message_echoes`, `history`, and `smb_app_state_sync` webhooks are processed and delivered independently.
- Arrival order across webhook types is nondeterministic.
- Within a history webhook, reconstruct order using these fields:

  - `phase` (phase).
  - `chunk_order` (chunk order).

**Recommendations:**

- Use `timestamp` and `wamid` for global chronological ordering.
- Use `phase` and `chunk_order` to reconstruct order within the history webhook.

---

### Sequence Diagram

<img width="635" height="787" alt="WhatsApp SMB message processing sequence diagram" src="https://github.com/user-attachments/assets/61e8a101-4731-4943-917d-7b41d2c0003b" />
