# WhatsApp Group Management API Interconnection Document

WhatsApp Groups Management
WhatsApp Groups capability is used to create and manage small group chats and send messages to already created groups. The group adopts an invitation system. Only after the user joins the group through the invitation link can the business number send messages to the group.

## Applicable conditions

- The business number must be connected to WhatsApp mt API.
- The business number requires Official Business Account (OBA) qualification.
- Group capabilities require subscribing to the corresponding Groups Webhook event.

## Limitations

- Each group has a maximum of 8 participants, and the business number itself does not occupy 1 participant quota.
- Maximum number of groups that can be created: 10,000 per business phone number
- Adding members directly through the API is not supported. Only invitation links can be generated and users can actively join.
- Group voice or video calls are not supported.
- Disabled messages, viewing media once, and hiding member lists are not supported.
- Editing or deleting messages sent to groups is not supported.
- Group messages are billed according to WhatsApp message billing rules, and group pricing is not set separately.

## webhook events

Group related events require separate subscription. Common events are as follows:

| Event name                | Description                              |
| ------------------------- | ---------------------------------------- |
| group_lifecycle_update    | Group creation or deletion results       |
| group_participants_update | Group members join, leave or are removed |
| group_settings_update     | Group settings changes                   |
| group_status_update       | Group status change                      |

## 1. Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

### 1.1 Header parameters

| Parameter name | Type   | Required | Example value                      | Description                                                                              |
| -------------- | ------ | -------- | ---------------------------------- | ---------------------------------------------------------------------------------------- |
| `accessKey`    | String | Yes      | `fme2na3kdi3ki`                    | User ID                                                                                  |
| `ts`           | String | Yes      | `1655710885431`                    | Current request timestamp, milliseconds; the server allows a maximum error of 60 seconds |
| `bizType`      | String | Yes      | `2`                                | WhatsApp business type, fixed value `2`                                                  |
| `action`       | String | Yes      | `mt`                               | WhatsApp universal business operation name; the current group interface uses `mt`        |
| `sign`         | String | Yes      | `6e9506557d1f289501d333ee2c365826` | API input parameter signature                                                            |
| `algorithm`    | String | No       | `md5`                              | Signature algorithm; default `md5` is not passed, `sha256` is also supported             |

### 1.2 Public Body parameters

Except for `updateGroupPhoto` which uses `multipart/form-data`, the rest of the interface body must contain the following public parameters.

| Parameter name      | Type   | Required | Example value   | Description                                     |
| ------------------- | ------ | -------- | --------------- | ----------------------------------------------- |
| `appkey`            | String | Yes      | `xxx`           | Apply appkey                                    |
| `business_phone`    | String | Yes      | `8613800000000` | Merchant WhatsApp number, country code required |
| `messaging_product` | String | Yes      | `whatsapp`      | Fixed value `whatsapp`                          |

### 1.3 Signature instructions

The original signature text is spliced in the following order:

```text
accessKey={accessKey}&action={action}&bizType={bizType}&ts={ts}&body={request body JSON string}&accessSecret={accessSecret}
```

If it is `multipart/form-data`, the original signature text will not be spliced into `body`:

```text
accessKey={accessKey}&action={action}&bizType={bizType}&ts={ts}&accessSecret={accessSecret}
```

## 2. Common response format

When the interface is called successfully, it usually returns:

```json
{
  "code": 0,
  "message": "Success",
  "traceId": "xxx",
  "data": {}
}
```

Field description:

| Parameters | Description                                                                        |
| ---------- | ---------------------------------------------------------------------------------- |
| `code`     | Status code, `0` means the gateway/backend request has been successfully processed |
| `message`  | response message                                                                   |
| `traceId`  | Link ID to facilitate troubleshooting                                              |
| `data`     | Return data                                                                        |

Note:

1. `code == 0` does not necessarily mean that the business processing is successful.
2. If fields such as `data.error`, `data.errors`, and `data.failed_join_requests` are not empty, they need to be processed as business failures.

## 3. Interface list

| Function                          | URL                                 | Content-Type          |
| --------------------------------- | ----------------------------------- | --------------------- |
| Create a group                    | `/api/wa/group/createGroup`         | `application/json`    |
| Get group joining application     | `/api/wa/group/getJoinRequests`     | `application/json`    |
| Approve group joining application | `/api/wa/group/approveJoinRequests` | `application/json`    |
| Reject group joining request      | `/api/wa/group/rejectJoinRequests`  | `application/json`    |
| Get group invitation link         | `/api/wa/group/getInviteLink`       | `application/json`    |
| Reset group invitation link       | `/api/wa/group/resetInviteLink`     | `application/json`    |
| Delete group                      | `/api/wa/group/deleteGroup`         | `application/json`    |
| Remove group members              | `/api/wa/group/removeParticipants`  | `application/json`    |
| Get group information             | `/api/wa/group/getGroupInfo`        | `application/json`    |
| Get the list of active groups     | `/api/wa/group/getActiveGroups`     | `application/json`    |
| Update group settings             | `/api/wa/group/updateGroupSettings` | `application/json`    |
| Update group avatar               | `/api/wa/group/updateGroupPhoto`    | `multipart/form-data` |
| Pin/unpin group messages          | `/api/wa/group/pin`                 | `application/json`    |

## 4. Create a group

Create a new group and generate a group invitation link.
Open groups are invitation-only, which means potential group members ultimately control whether they want to join the group.
When you create a group, a unique invitation link is generated that you can share with potential group interactors. This link includes information about the group so users can make an informed decision about joining the group.
When a user joins the group, the webhook is triggered, indicating that you can now send messages to the group.
And trigger group_lifecycle_update webhook receipt

- URL: `https://api2.nxcloud.com/api/wa/group/createGroup`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name       | Type   | Required | Example value          | Description                                                                                                                             |
| -------------------- | ------ | -------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `appkey`             | String | Yes      | `xxx`                  | Apply appkey                                                                                                                            |
| `business_phone`     | String | Yes      | `8613800000000`        | Business WhatsApp number                                                                                                                |
| `messaging_product`  | String | Yes      | `whatsapp`             | Fixed value                                                                                                                             |
| `subject`            | String | Yes      | `New Purchase Inquiry` | Group subject, maximum 128 characters, whitespace will be trimmed                                                                       |
| `description`        | String | No       | `Group description`    | Group description, maximum 2048 characters                                                                                              |
| `join_approval_mode` | String | No       | `auto_approve`         | Group approval mode: `auto_approve` automatic approval; `approval_required` requires approval; default automatic approval if not passed |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "subject": "New Purchase Inquiry",
  "description": "Group description",
  "join_approval_mode": "auto_approve"
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type   | Sample value                     | Description                                                                                                                                                                  |
| ----------------- | ------ | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| messaging_product | String | whatsapp                         | Fixed value whatsapp                                                                                                                                                         |
| request_id        | String | F64D8A6CBAD17268A68982D831E6DC9F | The request id for this group creation, which can eventually be associated with the group_lifecycle_update webhook through this value, and the group creation result receipt |

### Response data example

```json
{
  "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
  },
  "message": "Success"
}
```

## 5. Get group membership application

Get the list of pending applications for groups with join approval enabled.

- URL: `https://api2.nxcloud.com/api/wa/group/getJoinRequests`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type    | Required | Example value      | Description                |
| ------------------- | ------- | -------- | ------------------ | -------------------------- |
| `appkey`            | String  | Yes      | `xxx`              | Apply appkey               |
| `business_phone`    | String  | Yes      | `8613800000000`    | Business WhatsApp number   |
| `messaging_product` | String  | Yes      | `whatsapp`         | Fixed value                |
| `group_id`          | String  | Yes      | `Y2FwaV9ncm91c...` | Group ID                   |
| `limit`             | Integer | No       | `25`               | Number of pagination items |
| `before`            | String  | No       | `cursor`           | Previous page cursor       |
| `after`             | String  | No       | `cursor`           | Next page cursor           |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name | Type          | Sample value | Description                |
| -------------- | ------------- | ------------ | -------------------------- |
| data           | Array[Object] |              | Pending application object |
| paging         | Object        |              | Paging Cursor              |

#### data Array[Object]

| Parameter name     | Type   | Sample value | Description                       |
| ------------------ | ------ | ------------ | --------------------------------- |
| creation_timestamp | Long   |              | Creation time of request to join  |
| wa_id              | String |              | User's mobile phone number        |
| user_id            | String |              | User's anonymized id              |
| join_request_id    | String |              | Request id to join the group chat |
| username           | String |              | username of the user              |

#### paging Object

| Parameter name | Type   | Sample value | Description                           |
| -------------- | ------ | ------------ | ------------------------------------- |
| cursors        | Object |              | Cursor object data                    |
| next           | String |              | next is not empty to page backward    |
| previous       | String |              | previous is not empty to page forward |

#### Cursors Object

| Parameter name | Type   | Sample value | Description                  |
| -------------- | ------ | ------------ | ---------------------------- |
| before         | String |              | Cursor value (previous page) |
| after          | String |              | Cursor value (next page)     |

### Response data example

```json
{
  "traceId": "1769b7adbe4b45c19ab299f43e7de80a",
  "code": 0,
  "data": {
    "data": [
      {
        "creation_timestamp": 1787106653,
        "wa_id": "86133xxx",
        "user_id": "CN.736657536200390",
        "join_request_id": "OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD",
        "username": "OopsMy"
      }
    ],
    "paging": {
      "cursors": {
        "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3ODcxMDU3MTkzOTY5MTE5MjMifQZDZD",
        "after": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3ODcxMDU3MTkzOTY5MTE5MjMifQZDZD"
      }
    }
  },
  "message": "Success"
}
```

## 6. Approve group membership application

- URL: `https://api2.nxcloud.com/api/wa/group/approveJoinRequests`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type          | Required | Example value                        | Description                                     |
| ------------------- | ------------- | -------- | ------------------------------------ | ----------------------------------------------- |
| `appkey`            | String        | Yes      | `xxx`                                | Apply appkey                                    |
| `business_phone`    | String        | Yes      | `8613800000000`                      | Business WhatsApp number                        |
| `messaging_product` | String        | Yes      | `whatsapp`                           | Fixed value                                     |
| `group_id`          | String        | Yes      | `Y2FwaV9ncm91c...`                   | Group ID                                        |
| `join_requests`     | Array<String> | Yes      | `["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]` | Join request ID to be approved, batch supported |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "join_requests": ["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name         | Type          | Sample value | Description                                           |
| ---------------------- | ------------- | ------------ | ----------------------------------------------------- |
| approved_join_requests | Array[String] |              | Request object that passed the application processing |
| failed_join_requests   | Array[Object] |              | Request objects that failed to apply for processing   |
| error                  | Object        |              | Error details                                         |

#### failed_join_requests Object

| Parameter name  | Type   | Sample value | Description                                 |
| --------------- | ------ | ------------ | ------------------------------------------- |
| join_request_id | String |              | Join request ID that failed to be processed |
| error           | Object |              | Error details                               |

#### error Object

| Parameter name | Type    | Sample value | Description                 |
| -------------- | ------- | ------------ | --------------------------- |
| code           | Integer |              | Error code                  |
| message        | String  |              | Error reason                |
| error_data     | Object  |              | Error specific cause object |

#### error_data Object

| Parameter name | Type   | Sample value | Description         |
| -------------- | ------ | ------------ | ------------------- |
| details        | String |              | Error cause details |

### Response data example [success]

```json
{
  "traceId": "f32365fae33445ce93a868a3f73b8fe8",
  "code": 0,
  "data": {
    "approved_join_requests": ["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]
  },
  "message": "Success"
}
```

### Response data example [failure]

```json
{
  "traceId": "f32365fae33445ce93a868a3f73b8fe8",
  "code": 400,
  "data": {
    "error": {
      "code": 100.0,
      "message": "(#100) Invalid parameter",
      "type": "OAuthException",
      "fbtrace_id": "Atjb_axXaWK4Ks5z9zhGGf7",
      "error_data": {
        "messaging_product": "whatsapp",
        "details": "Invalid PhoneNumber for waAccountId: and domain: s.whatsapp.net"
      }
    }
  },
  "message": "Request POST url is failed"
}
```

## 7. Reject group membership application

- URL: `https://api2.nxcloud.com/api/wa/group/rejectJoinRequests`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type          | Required | Example value                        | Description                                              |
| ------------------- | ------------- | -------- | ------------------------------------ | -------------------------------------------------------- |
| `appkey`            | String        | Yes      | `xxx`                                | Apply appkey                                             |
| `business_phone`    | String        | Yes      | `8613800000000`                      | Business WhatsApp number                                 |
| `messaging_product` | String        | Yes      | `whatsapp`                           | Fixed value                                              |
| `group_id`          | String        | Yes      | `Y2FwaV9ncm91c...`                   | Group ID                                                 |
| `join_requests`     | Array<String> | Yes      | `["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]` | The ID of the join request to be rejected, batch support |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "join_requests": ["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name         | Type          | Sample value | Description                                         |
| ---------------------- | ------------- | ------------ | --------------------------------------------------- |
| rejected_join_requests | Array[String] |              | List of rejected request IDs                        |
| failed_join_requests   | Array[Object] |              | Request objects that failed to apply for processing |
| error                  | Object        |              | Error details                                       |

#### failed_join_requests Object

| Parameter name  | Type   | Sample value | Description                                 |
| --------------- | ------ | ------------ | ------------------------------------------- |
| join_request_id | String |              | Join request ID that failed to be processed |
| error           | Object |              | Error details                               |

#### error Object

| Parameter name | Type    | Sample value | Description                 |
| -------------- | ------- | ------------ | --------------------------- |
| code           | Integer |              | Error code                  |
| message        | String  |              | Error reason                |
| error_data     | Object  |              | Error specific cause object |

#### error_data Object

| Parameter name | Type   | Sample value | Description         |
| -------------- | ------ | ------------ | ------------------- |
| details        | String |              | Error cause details |

### Response data example [success]

```json
{
  "traceId": "f32365fae33445ce93a868a3f73b8fe8",
  "code": 0,
  "data": {
    "rejected_join_requests": ["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]
  },
  "message": "Success"
}
```

### Response data example [failure]

```json
{
  "traceId": "f32365fae33445ce93a868a3f73b8fe8",
  "code": 400,
  "data": {
    "error": {
      "code": 100.0,
      "message": "(#100) Invalid parameter",
      "type": "OAuthException",
      "fbtrace_id": "Atjb_axXaWK4Ks5z9zhGGf7",
      "error_data": {
        "messaging_product": "whatsapp",
        "details": "Invalid PhoneNumber for waAccountId: and domain: s.whatsapp.net"
      }
    }
  },
  "message": "Request POST url is failed"
}
```

## 8. Get group invitation link

When you create a group, a group invitation link is automatically generated. Please use this endpoint to get

- URL: `https://api2.nxcloud.com/api/wa/group/getInviteLink`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type   | Required | Example value      | Description              |
| ------------------- | ------ | -------- | ------------------ | ------------------------ |
| `appkey`            | String | Yes      | `xxx`              | Apply appkey             |
| `business_phone`    | String | Yes      | `8613800000000`    | Business WhatsApp number |
| `messaging_product` | String | Yes      | `whatsapp`         | Fixed value              |
| `group_id`          | String | Yes      | `Y2FwaV9ncm91c...` | Group ID                 |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type   | Sample value | Description                                                                                                                 |
| ----------------- | ------ | ------------ | --------------------------------------------------------------------------------------------------------------------------- |
| messaging_product | String |              | Fixed value                                                                                                                 |
| invite_link       | String |              | Group invitation link, nvite_link always starts with https://chat.whatsapp.com/ prefix. The only variable part is <LINK_ID> |

### Response data example

```json
{
  "traceId": "4527ad54c82346f4a9b058a8bb44e6e5",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "invite_link": "https://chat.whatsapp.com/LW2gTR9FLwLDXxxx"
  },
  "message": "Success"
}
```

## 9. Reset group invitation link

After resetting the invitation link, all previous invitation links will become invalid.

- URL: `https://api2.nxcloud.com/api/wa/group/resetInviteLink`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type   | Required | Example value      | Description              |
| ------------------- | ------ | -------- | ------------------ | ------------------------ |
| `appkey`            | String | Yes      | `xxx`              | Apply appkey             |
| `business_phone`    | String | Yes      | `8613800000000`    | Business WhatsApp number |
| `messaging_product` | String | Yes      | `whatsapp`         | Fixed value              |
| `group_id`          | String | Yes      | `Y2FwaV9ncm91c...` | Group ID                 |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type   | Sample value | Description                                                                                                                 |
| ----------------- | ------ | ------------ | --------------------------------------------------------------------------------------------------------------------------- |
| messaging_product | String |              | Fixed value                                                                                                                 |
| invite_link       | String |              | Group invitation link, nvite_link always starts with https://chat.whatsapp.com/ prefix. The only variable part is <LINK_ID> |

### Response data example

```json
{
  "traceId": "4527ad54c82346f4a9b058a8bb44e6e5",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "invite_link": "https://chat.whatsapp.com/LW2gxxxFLwLDXxxx"
  },
  "message": "Success"
}
```

## 10. Delete group

Delete the group and remove all members, including the business itself.

- URL: `https://api2.nxcloud.com/api/wa/group/deleteGroup`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type   | Required | Example value      | Description              |
| ------------------- | ------ | -------- | ------------------ | ------------------------ |
| `appkey`            | String | Yes      | `xxx`              | Apply appkey             |
| `business_phone`    | String | Yes      | `8613800000000`    | Business WhatsApp number |
| `messaging_product` | String | Yes      | `whatsapp`         | Fixed value              |
| `group_id`          | String | Yes      | `Y2FwaV9ncm91c...` | Group ID                 |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type   | Sample value                     | Description                                                                                                                                                               |
| ----------------- | ------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| messaging_product | String | whatsapp                         | Fixed value whatsapp                                                                                                                                                      |
| request_id        | String | F64D8A6CBAD17268A68982D831E6DC9F | The request id for deleting the group this time. This value can eventually be associated with the group_lifecycle_update webhook, and the group's deletion result receipt |

### Response data example

```json
{
  "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
  },
  "message": "Success"
}
```

## 11. Remove group members

Remove participants from the group. The removed member can no longer join the group via the invitation link. And trigger group_participants_update receipt

- URL: `https://api2.nxcloud.com/api/wa/group/removeParticipants`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type          | Required | Example value      | Description                                                 |
| ------------------- | ------------- | -------- | ------------------ | ----------------------------------------------------------- |
| `appkey`            | String        | Yes      | `xxx`              | Apply appkey                                                |
| `business_phone`    | String        | Yes      | `8613800000000`    | Business WhatsApp number                                    |
| `messaging_product` | String        | Yes      | `whatsapp`         | Fixed value                                                 |
| `group_id`          | String        | Yes      | `Y2FwaV9ncm91c...` | Group ID                                                    |
| `participants`      | Array[Object] | Yes      |                    | Members to be removed, maximum 8; the array cannot be empty |

#### participants Object

| Parameter name | Type   | Sample value | Description |
| -------------- | ------ | ------------ | ----------- | ----------------------------------- |
| user           | String |              | 8643243xxx  | User mobile phone number or user_id |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "participants": [
    {
      "user": "17865347866"
    }
  ]
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type   | Sample value                     | Description                                                                                                                                                  |
| ----------------- | ------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| messaging_product | String | whatsapp                         | Fixed value whatsapp                                                                                                                                         |
| request_id        | String | F64D8A6CBAD17268A68982D831E6DC9F | The request id to remove group members this time, group_participants_update webhook association correspondence, the result receipt of removing group members |

### Response data example

```json
{
  "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
  },
  "message": "Success"
}
```

## 12. Get group information

- URL: `https://api2.nxcloud.com/api/wa/group/getGroupInfo`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type   | Required | Example value      | Description              |
| ------------------- | ------ | -------- | ------------------ | ------------------------ |
| `appkey`            | String | Yes      | `xxx`              | Apply appkey             |
| `business_phone`    | String | Yes      | `8613800000000`    | Business WhatsApp number |
| `messaging_product` | String | Yes      | `whatsapp`         | Fixed value              |
| `group_id`          | String | Yes      | `Y2FwaV9ncm91c...` | Group ID                 |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name          | Type          | Sample value | Description                                                                                                                                                                                                                                                                                                                          |
| ----------------------- | ------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id                      | String        |              | Group ID                                                                                                                                                                                                                                                                                                                             |
| subject                 | String        |              | Group title                                                                                                                                                                                                                                                                                                                          |
| join_approval_mode      | String        | auto_approve | Indicates whether the WhatsApp user who clicks the invitation link needs to be approved to join the group. Values ​​can be: approval_required — Indicates that the WhatsApp user must be approved via a join request in order to access the group. auto_approve — Indicates that WhatsApp users can join the group without approval. |
| description             | String        |              | Group description (if set when created)                                                                                                                                                                                                                                                                                              |
| suspended               | Boolean       |              | Returns true if the group has been temporarily suspended by WhatsApp.                                                                                                                                                                                                                                                                |
| creation_timestamp      | Long          |              | The UNIX timestamp (in seconds) of the time the group was created.                                                                                                                                                                                                                                                                   |
| total_participant_count | Integer       |              | The total number of interactors in the group (excluding merchants).                                                                                                                                                                                                                                                                  |
| participants            | Array[Object] |              | Interactors in the group                                                                                                                                                                                                                                                                                                             |

#### participants Object

| Parameter name | Type   | Sample value | Description                 |
| -------------- | ------ | ------------ | --------------------------- |
| wa_id          | String |              | Mobile phone number/user_id |
| username       | String |              | username                    |

### Response data example

```json
{
  "traceId": "3119afe059d84210b0aac6f7df2fd698",
  "code": 0,
  "data": {
    "total_participant_count": 1,
    "subject": "Nxcloud & Nxai Together Each",
    "messaging_product": "whatsapp",
    "creation_timestamp": 17870336869,
    "description": "NXCLOUD provides cloud communication products and messaging channels for businesses, including SMS, WhatsApp Business, Viber, and Zalo. SMS can be used for verification codes, notifications, alerts, and marketing messages.",
    "id": "Y2FwaV9ncm91cxxxMwODUyODMZD",
    "suspended": false,
    "participants": [
      {
        "wa_id": "xxx",
        "username": "xxx"
      }
    ],
    "join_approval_mode": "auto_approve"
  },
  "message": "Success"
}
```

## 13. Get active group list

Get list of active groups

- URL: `https://api2.nxcloud.com/api/wa/group/getActiveGroups`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type    | Required | Example value   | Description                 |
| ------------------- | ------- | -------- | --------------- | --------------------------- |
| `appkey`            | String  | Yes      | `xxx`           | Apply appkey                |
| `business_phone`    | String  | Yes      | `8613800000000` | Business WhatsApp number    |
| `messaging_product` | String  | Yes      | `whatsapp`      | Fixed value                 |
| `limit`             | Integer | No       | `25`            | Number of pagination items; |
| `before`            | String  | No       |                 | Previous page cursor        |
| `after`             | String  | No       |                 | Next page cursor            |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "limit": 20
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name | Type          | Sample value | Description                |
| -------------- | ------------- | ------------ | -------------------------- |
| data           | Array[Object] |              | Pending application object |
| paging         | Object        |              | Paging Cursor              |

#### data Array[Object]

| Parameter name     | Type   | Sample value | Description                    |
| ------------------ | ------ | ------------ | ------------------------------ |
| creation_timestamp | Long   |              | The creation time of the group |
| subject            | String |              | Group title                    |
| id                 | String |              | group id                       |

#### paging Object

| Parameter name | Type   | Sample value | Description                           |
| -------------- | ------ | ------------ | ------------------------------------- |
| cursors        | Object |              | Cursor object data                    |
| next           | String |              | next is not empty to page backward    |
| previous       | String |              | previous is not empty to page forward |

#### Cursors Object

| Parameter name | Type   | Sample value | Description                  |
| -------------- | ------ | ------------ | ---------------------------- |
| before         | String |              | Cursor value (previous page) |
| after          | String |              | Cursor value (next page)     |

### Response data example

```json
{
  "traceId": "344a65cdf7a8427d8a48ac636bbd9fa1",
  "code": 0,
  "data": {
    "data": [
      {
        "subject": "Nxcloud & Nxai Together Each",
        "creation_timestamp": 17870336869,
        "id": "Y2FwaV9ncm91cDxxxjg3ODMwODUyODMZD"
      },
      {
        "subject": "Nxcloud & Nxai Together",
        "creation_timestamp": 1787032579,
        "id": "Y2FwaV9ncm91cDo4NTIzxxxNTYxMTQxMjAZD"
      },
      {
        "subject": "Nxcloud & Nxai With Other",
        "creation_timestamp": 17869543739,
        "id": "Y2FwaV9ncm91cDo4NTxxxTA3MTc4NDI0MjgZD"
      }
    ],
    "paging": {
      "cursors": {
        "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3ODcxMTU1MDIwOTY3MTcwNjkifQZDZD",
        "after": "eyJvZAmZAzZAXQiOjgsInZAlcnNpb25JZACI6IjE3ODcxMTU1MDIwOTY3MTcwNjkifQZDZD"
      }
    }
  },
  "message": "Success"
}
```

## 14. Update group settings

The system will trigger the group_settings_update Webhook
Update group theme and description. Please use `updateGroupPhoto` for group avatar.

- URL: `https://api2.nxcloud.com/api/wa/group/updateGroupSettings`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type   | Required | Example value       | Description                                                               |
| ------------------- | ------ | -------- | ------------------- | ------------------------------------------------------------------------- |
| `appkey`            | String | Yes      | `xxx`               | Apply appkey                                                              |
| `business_phone`    | String | Yes      | `8613800000000`     | Business WhatsApp number                                                  |
| `messaging_product` | String | Yes      | `whatsapp`          | Fixed value                                                               |
| `group_id`          | String | Yes      | `Y2FwaV9ncm91c...`  | Group ID                                                                  |
| `subject`           | String | No       | `Watch Enthusiasts` | New group subject, maximum 128 characters; cannot be empty when passed in |
| `description`       | String | No       | `Group description` | New group description, maximum 2048 characters                            |

### Request example

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "subject": "Watch Enthusiasts",
  "description": "Join our community to discuss the latest timepieces."
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type   | Sample value                     | Description                                                                                                                                                          |
| ----------------- | ------ | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| messaging_product | String | whatsapp                         | Fixed value whatsapp                                                                                                                                                 |
| request_id        | String | F64D8A6CBAD17268A68982D831E6DC9F | The request id to update the group settings this time, the group_settings_update webhook association correspondence, the result receipt of the update group settings |

### Response data example

```json
{
  "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
  },
  "message": "Success"
}
```

## 15. Update group avatar

Upload group avatar. Picture requirements:

- MIME type only supports `image/jpeg`
- Max 5MB
- A square shape is recommended, that is, the height and width are the same
- Minimum size 192 × 192

- URL: `https://api2.nxcloud.com/api/wa/group/updateGroupPhoto`
- Method: `POST`
- Content-Type: `multipart/form-data`

### Form parameters

| Parameter name      | Type   | Required | Example value      | Description                  |
| ------------------- | ------ | -------- | ------------------ | ---------------------------- |
| `appkey`            | String | Yes      | `xxx`              | Apply appkey                 |
| `business_phone`    | String | Yes      | `8613800000000`    | Business WhatsApp number     |
| `messaging_product` | String | Yes      | `whatsapp`         | Fixed value                  |
| `group_id`          | String | Yes      | `Y2FwaV9ncm91c...` | Group ID                     |
| `file`              | File   | Yes      | `photo.jpg`        | JPEG image file, maximum 5MB |

### cURL example

```bash
curl --location 'https://api2.nxcloud.com/api/wa/group/updateGroupPhoto' \
  --header 'accessKey: xxx' \
  --header 'ts: 1655710885431' \
  --header 'bizType: 2' \
  --header 'action: mt' \
  --header 'sign: xxx' \
  --form 'appkey="xxx"' \
  --form 'business_phone="8613800000000"' \
  --form 'messaging_product="whatsapp"' \
  --form 'group_id="Y2FwaV9ncm91c..."' \
  --form 'file=@"/path/to/photo.jpg"'
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type   | Sample value                     | Description                                                                                                                                                          |
| ----------------- | ------ | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| messaging_product | String | whatsapp                         | Fixed value whatsapp                                                                                                                                                 |
| request_id        | String | F64D8A6CBAD17268A68982D831E6DC9F | The request id to update the group settings this time, the group_settings_update webhook association correspondence, the result receipt of the update group settings |

### Response data example

```json
{
  "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
  },
  "message": "Success"
}
```

## 16. Pin/unpin group messages

Pin or unpin specific messages in the group.
Pinned messages are displayed in chronological order of their parent messages, with the latest message first. If there are three pinned messages when a new pin request is initiated, the earliest pinned message will be automatically unpinned.
Limit

- When calling the API, only one message can be pinned at a time.
- Only group admins can pin or unpin messages.
- There is a maximum of 3 pinned messages at any time.

- URL: `https://api2.nxcloud.com/api/wa/group/pin`
- Method: `POST`
- Content-Type: `application/json`

### Body parameters

| Parameter name      | Type   | Required | Example value      | Description                                                    |
| ------------------- | ------ | -------- | ------------------ | -------------------------------------------------------------- |
| `appkey`            | String | Yes      | `xxx`              | Apply appkey                                                   |
| `business_phone`    | String | Yes      | `8613800000000`    | Business WhatsApp number                                       |
| `messaging_product` | String | Yes      | `whatsapp`         | Fixed value                                                    |
| `recipient_type`    | String | Yes      | `group`            | Recipient type, group messages are fixedly transmitted `group` |
| `to`                | String | Yes      | `Y2FwaV9ncm91c...` | Group ID                                                       |
| `type`              | String | Yes      | `pin`              | Message type, fixed transmission `pin`                         |
| `pin`               | Object | Yes      |                    | Pin/unpin message parameters                                   |

#### pin Object

| Parameter name    | Type    | Required | Example value  | Description                                                                                                  |
| ----------------- | ------- | -------- | -------------- | ------------------------------------------------------------------------------------------------------------ |
| `type`            | String  | Yes      | `pin`          | The type of pin operation, passing `pin` means sticking to the top; passing `unpin` means canceling the pin; |
| `message_id`      | String  | Yes      | `wamid.HBg...` | The ID of the WhatsApp message that needs to be pinned or unpinned                                           |
| `expiration_days` | Integer | No       | `2`            | When PIN_OPERATION is pin, this is the required item top time (in days). Can be from 1 to 30 days.           |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "recipient_type": "group",
  "to": "Y2FwaV9ncm91cDoxxxDMwODUyODMZD",
  "type": "pin",
  "pin": {
    "type": "pin",
    "message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
    "expiration_days": 2
  }
}
```

### Response results

| Parameter name | Type    | Sample value | Description |
| -------------- | ------- | ------------ | ----------- |
| code           | Integer | 0            |             |
| message        | String  | Success      |             |
| data           | Object  |              |             |

#### data Object

| Parameter name    | Type          | Sample value | Description          |
| ----------------- | ------------- | ------------ | -------------------- |
| messaging_product | String        | whatsapp     | Fixed value whatsapp |
| messages          | Array[Object] |              | message result       |

#### messages Object

| Parameter name | Type   | Sample value | Description |
| -------------- | ------ | ------------ | ----------- |
| id             | String | whatsapp     | message id  |

### Response example

```json
{
  "traceId": "474ad924f237447fb4d408a16c3e60d6",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "messages": [
      {
        "id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSOTlDODE3OTg2RDBDRUMxMEQ5AA=="
      }
    ]
  },
  "message": "Success"
}
```

## 17. Response code description

| code        | message                                             | description                                                                                                                           |
| ----------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `0`         | `success` / `Success`                               | The request has been accepted; if `data.error`, `errors`, `failed_*` is not empty, it still needs to be handled as a business failure |
| `-1`        | `failure`                                           | System exception                                                                                                                      |
| `1000~100X` | Authentication issues                               | Missing header, wrong signature, wrong timestamp, etc.                                                                                |
| `9000`      | Parameter exception                                 | Parameter is missing or in wrong format                                                                                               |
| `9001`      | System business error                               | Business processing exception                                                                                                         |
| `9002`      | Wrong business phone number                         | Please confirm whether `business_phone` is valid                                                                                      |
| `10003`     | This WhatsApp number is not bound to an application | Please complete the binding of the application and number first                                                                       |

## 18. Notes on docking

1. All JSON interfaces pass in parameters through body
2. `business_phone` is the business WhatsApp number.
3. `group_id` is the group ID returned by the Meta Groups API, which is required when single group operations are involved.
4. Except for public authentication and necessary parameters, business fields are transparently transmitted using Map method.
5. Group creation, deletion, member change, setting change and other operations will trigger the corresponding group webhook. The specific fields are subject to the downstream webhook configuration.
6. Suggested conditions for success determination on the business side:
   - HTTP request successful;
   - `code == 0`;
   - `data.error`, `data.errors`, `failed_join_requests` and other failed fields are empty.

## 19. send group message

Please refer to the documentation for specific field meanings.
https://www.nxcloud.com/document/whats-app/WhatsApp-API-mt

Only supports

1. Text message
   2.Media news
2. Text message template
3. Media message templates

Unsupported message types:

1. Call
2. Limited time message
3. Identity verification
   4.Interactive messages

#### Text message

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "group",
  "to": "Y2FwaV9ncm91xxxg3ODMwODUyODMZD",
  "type": "text",
  "text": {
    "preview_url": true,
    "body": "This is another destination option: https://www.nxcloud.com"
  }
}
```

#### Template message

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "group",
  "to": "Y2FwaV9ncm91cxxxODMwODUyODMZD",
  "type": "template",
  "template": {
    "name": "chooi_maxis",
    "language": {
      "policy": "deterministic",
      "code": "en"
    },
    "components": []
  }
}
```

#### Send the group chat application link to the individual

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "text",
  "text": {
    "preview_url": true,
    "body": "You are invited to join our WhatsApp group. Tap the button below to join: https://chat.whatsapp.com/xxx"
  }
}
```

#### Create a group chat invitation template

If you want to use template messages to send group chat invitations, you can first select a group chat invitation template through the template library. For template library interface, please refer to: [template library](https://github.com/nxtele/http-api-document-en/wiki/wa-gl--template-library), source code reference: [template-library.md](./template-library.md).

The current group chat invitation template supports the following template library names:

| library_template_name        | category  | variable                                  | description                                        |
| ---------------------------- | --------- | ----------------------------------------- | -------------------------------------------------- |
| `group_invite_link`          | `UTILITY` | `{{1}}`, `{{2}}`, `{{3}}`, `{{group_id}}` | Standard group chat invitation template            |
| `group_invite_link_concise`  | `UTILITY` | `{{1}}`, `{{2}}`, `{{group_id}}`          | Simple version of group chat invitation template   |
| `group_invite_link_detailed` | `UTILITY` | `{{1}}`, `{{2}}`, `{{3}}`, `{{group_id}}` | Detailed version of group chat invitation template |

After selecting a template in the template library, call the create template interface:

- URL: `https://api2.nxcloud.com/api/wa/createTemplate`
- Method: `POST`
- Content-Type: `application/json`

The following example creates a standard group chat invitation template:

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "name": "group_create_invite",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "group_invite_link"
}
```

Description:

1. `name` is the name of the template after creation. This value is used when sending template messages.
2. `library_template_name` is the name of the template library. You can use `create_template_body_param_input.library_template_name` returned by the template library interface.
3. The group chat invitation template currently only needs to submit `library_template_name`, and there is no need to submit `library_template_body_param_inputs`, `library_template_body_inputs`, `library_template_button_inputs`.

#### Use the group chat invitation template to send messages to individuals

After the template is created and approved, the message sending interface can be called to send the group chat joining application message to the individual. Here `group_id` is the group ID of the created group. After sending, the user can join or apply to join the group chat through the group entrance in the template message.

- URL: `https://api2.nxcloud.com/api/wa/mt`
- Method: `POST`
- Content-Type: `application/json`

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "xxx",
  "type": "template",
  "template": {
    "name": "group_create_invite",
    "language": {
      "policy": "deterministic",
      "code": "en_US"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "David"
          },
          {
            "type": "text",
            "text": "live demo service"
          },
          {
            "type": "text",
            "text": "ABC consultation"
          },
          {
            "type": "group_id",
            "group_id": "Y2FwaV9ncm91cDo4NTIzODUzMzg1OToxMjAzNjM0MzA1NjYyNDc1MDMZD"
          }
        ]
      }
    ]
  }
}
```

Parameter correspondence:

| Template variables | Send parameters                        | Sample values                                               |
| ------------------ | -------------------------------------- | ----------------------------------------------------------- |
| `{{1}}`            | `components[0].parameters[0].text`     | `David`                                                     |
| `{{2}}`            | `components[0].parameters[1].text`     | `live demo service`                                         |
| `{{3}}`            | `components[0].parameters[2].text`     | `ABC consultation`                                          |
| `{{group_id}}`     | `components[0].parameters[3].group_id` | `Y2FwaV9ncm91cDo4NTIzODUzMzg1OToxMjAzNjM0MzA1NjYyNDc1MDMZD` |

## 20. webhook

Please refer to the documentation for specific field meanings.
https://www.nxcloud.com/document/whats-app/webhook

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

### Group message status Webhook

When sending a message to a group, you will receive status webhooks when the message has been sent, delivered, and read. Instead of sending multiple webhooks for each status update, WhatsApp may send an aggregated webhook.

#### sent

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

#### delivered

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

#### read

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

#### failed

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

### Group uplink message

Specific groups can be distinguished by group_id

```json
{
  "app_id": "6825",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "Ooxxx",
        "username": "Ooxxx"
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
        "message_id": "wamid.HBgSMTIwMzYzNDMxMzg3ODQyMzM0FQgAEhgUM0IzRUZCNzc0MEI5OTczQjFENEUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
        "price": 0
      },
      "from": "xxx",
      "from_user_id": "CN.xxx",
      "group_id": "Y2FwaV9xxxxMjAzNjM0MzEzODc4NDIzMzQZD",
      "id": "wamid.HBgSMTIwMzYzNDMxMzg3ODQyMzM0FQgAEhgUM0IzRUZCNzc0MEI5OTczQjFENEUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
      "text": {
        "body": "898989"
      },
      "timestamp": "1787649080",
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

## 21. Interaction sequence diagram

> The following sequence diagram is based on this document and shows the complete interaction process of the group from creation, group addition, message sending to deletion, as well as the joining application approval process. The asynchronous interface is associated with the corresponding Webhook receipt through `request_id`.

### 21.1 Group life cycle sequence diagram

<div style="margin: 16px 0 32px; padding: 16px; overflow-x: auto; background: #fff; border: 1px solid #e5e7eb; border-radius: 8px;">
  <img src="/images/group%20cycle.png" alt="Group life cycle sequence diagram" style="display: block; width: 100%; min-width: 720px; max-width: 980px; height: auto; margin: 0 auto;" />
</div>

### 21.2 Group membership application approval sequence diagram

<div style="margin: 16px 0 32px; padding: 16px; overflow-x: auto; background: #fff; border: 1px solid #e5e7eb; border-radius: 8px;">
  <img src="/images/group%20maintain.png" alt="Group application approval sequence diagram" style="display: block; width: 100%; min-width: 720px; max-width: 980px; height: auto; margin: 0 auto;" />
</div>

### 21.3 Group message status flow diagram

<div style="margin: 16px 0 32px; padding: 16px; overflow-x: auto; background: #fff; border: 1px solid #e5e7eb; border-radius: 8px;">
  <img src="/images/group%20message.png" alt="Group message status flow chart" style="display: block; width: 100%; min-width: 720px; max-width: 980px; height: auto; margin: 0 auto;" />
</div>
