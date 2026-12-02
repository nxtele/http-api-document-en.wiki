#Block user

The Block User API allows your business to block malicious attackers from contacting you.

## How it works

When you block a WhatsApp user, here's what happens:

- Blocked users cannot contact your business or see whether you are online.
- Your business cannot send messages to blocked users. If you send a message, an error occurs.
- You cannot use this API to block another WhatsApp Business user

Not all phone numbers can be successfully blocked, so each error on the API corresponds to a single phone number.

Operations performed on the blocked user API are synchronous operations.

## Limitations

- You can only block people who have sent messages to your business in the past 24 hours.
- The blacklist limit is 64000

## Function

This API contains 3 interfaces:

```
// Block WhatsApp user numbers
/api/wa/createBlockUsers

// Unblock WhatsApp user numbers
/api/wa/deleteBlockUsers

// Get list of blocked WhatsApp user numbers
/api/wa/getBlockUsers
```

## Authentication mechanism

For authentication rules, please refer to the address: [API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request parameters

### header parameters:

| **Parameter name** | **Type** | **Required** | **Example value**                | **Description**                                                                                                                             |
| ------------------ | -------- | ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| accessKey          | String   | Yes          | fme2na3kdi3ki                    | User ID                                                                                                                                     |
| ts                 | String   | Yes          | 1655710885431                    | The timestamp of the current request (in milliseconds). The maximum time error allowed by the Niuxin server for user requests is 60 seconds |
| bizType            | String   | Yes          | 2                                | WhatsApp business type, fixed value "2"                                                                                                     |
| action             | String   | Yes          | mt                               | WhatsApp business operation, taking the fixed value "mt"                                                                                    |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

## Block user

Use this endpoint to block all WhatsApp user phone numbers in the list.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/createBlockUsers`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type        | Required | Example value | Description                                                                                               |
| ----------------- | ----------- | -------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String      | Yes      | pem28kje      | Apply appkey                                                                                              |
| messaging_product | String      | Yes      | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String      | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795            |
| block_users       | User Object | Yes      |               | List of users to block. Each element contains a `user` field                                              |

#### User

| Parameter name | Type   | Required | Example value | Description                                          |
| -------------- | ------ | -------- | ------------- | ---------------------------------------------------- |
| user           | String | Yes      | 861xxx        | Mobile phone number or WhatsApp number to be blocked |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "852xxx",
  "block_users": [
    {
      "user": "86133xxx"
    },
    {
      "user": "86144xxx"
    }
  ]
}
```

### Response results

| Parameters              | Description                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `block_users` _object_  | Contains two lists: `added-users` - the list of successfully blocked users. `failed_users` - List of users that failed to be blocked. |
| `added_users` _object_  | List of successfully blocked users. A value containing two strings: `input`                                                           |
| `failed_users` _object_ | The list of failed users containing the values of two strings: `input`                                                                |

#### Response example 1 SUCCESS

```json
{
  "code": 0,
  "data": {
    "block_users": {
      "added_users": [
        {
          "input": "86133xxx",
          "wa_id": "86133xxx"
        },
        {
          "input": "86144xxx",
          "wa_id": "86144xxx"
        }
      ]
    },
    "messaging_product": "whatsapp"
  },
  "message": "Request successful"
}
```

#### Response example 2 MIXED SUCCESS/FAILURE

```json
{
  "code": 0,
  "data": {
    "block_users": {
      "failed_users": [
        {
          "input": "861xxx",
          "errors": [
            {
              "code": 131047,
              "message": "Re-engagement check failed",
              "error_data": {
                "details": "Failed to block due to re-engagement check failed"
              }
            }
          ]
        }
      ],
      "added_users": [
        {
          "input": "8613xxx",
          "wa_id": "8613xxx"
        }
      ]
    },
    "messaging_product": "whatsapp"
  },
  "message": "Request successful"
}
```

## Unblock user

Use this endpoint to unblock all WhatsApp user phone numbers in the list.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/deleteBlockUsers`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type            | Required | Example value | Description                                                                                               |
| ----------------- | --------------- | -------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String          | Yes      | pem28kje      | Apply appkey                                                                                              |
| messaging_product | String          | Yes      | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String          | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795            |
| block_users       | **User Object** | Yes      |               | List of users to block. Each element contains a `user` field                                              |

#### User

| Parameter name | Type   | Required | Example value | Description                                          |
| -------------- | ------ | -------- | ------------- | ---------------------------------------------------- |
| user           | String | Yes      | 861xxx        | Mobile phone number or WhatsApp number to be blocked |

### Request example

```json
{
  "appkey": "8eoKFyos",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "block_users": [
    {
      "user": "xxx"
    }
  ]
}
```

### Response results

| Parameters               | Description                                                                   |
| ------------------------ | ----------------------------------------------------------------------------- |
| `block_users` _object_   | Contains: `removed-users` - A list of successfully unblocked users.           |
| `removed_users` _object_ | List of successfully unblocked users. A value containing two strings: `input` |

### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "block_users": {
      "removed_users": [
        {
          "input": "xxx",
          "wa_id": "xxx"
        }
      ]
    },
    "messaging_product": "whatsapp"
  },
  "message": "Request successful"
}
```

## Get all blocked mobile phone numbers

Use this endpoint to get all blocked mobile numbers on your WhatsApp Business phone number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/getBlockUsers`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required      | Example value | Description                                                                                               |
| ----------------- | ------ | ------------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes           | pem28kje      | Apply appkey                                                                                              |
| messaging_product | String | Yes           | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String | Required/None |               |                                                                                                           |
|                   |        | Required/None |               | The maximum number of blocked users that can be obtained in the request.                                  |
| after             | String | Required/None |               | This is the cursor pointing to the end of the page of data that has been returned.                        |
| before            | String | Required/None |               | This is the cursor pointing to the beginning of the page of data that has been returned.                  |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "852xxx"
}
```

### Response results

| Parameters       | Description    |
| ---------------- | -------------- |
| `data`_object_   | **wa_id**      |
| `paging`_object_ | paging results |

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "messaging_product": "whatsapp",
        "wa_id": "xxx"
      },
      {
        "messaging_product": "whatsapp",
        "wa_id": "xxx"
      }
    ],
    "paging": {
      "cursors": {
        "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3NTM4NDc1MzgxOTk5NzAifQZDZD",
        "after": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3NTM4NDc1MzgxOTk5NzAifQZDZD"
      }
    }
  },
  "message": "Request successful"
}
```
