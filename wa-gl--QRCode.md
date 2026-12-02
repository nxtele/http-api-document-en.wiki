# QR code management

Using the QR Code Management API, your business can create and manage WhatsApp QR codes that users can scan to send scheduled messages to your business number. WhatsApp QR codes and short links create a digital doorstep for merchants, helping them maintain connections with existing customers and connect with new ones. This way, customers can start a conversation by simply using their mobile device's camera to scan a QR code or enter a short link, without having to enter a phone number.

## How it works

WhatsApp QR code workflow:

- Merchants can create a QR code with a preset message, which when scanned by the user will automatically open a WhatsApp conversation and populate the message.
- Each QR code has a unique code identifier and corresponding deep link (deep_link_url).
- Merchants can update the default message content of the QR code at any time.
- Supports obtaining individual QR code details or list query.
- QR codes no longer needed can be deleted.

## Limitations

- The number of QR codes and short links associated with a WABA phone number cannot exceed 2,000.
- Scan the QR code to initiate a pre-filled message (up to 140 characters of text).
- The prefilled message (prefilled_message) is a required parameter.
- After the QR code is created, the code value cannot be modified, but the preset message can be updated.
- Deleted QR codes cannot be restored.

## Function

This API contains 5 interfaces:

```
//Create QR Code
/api/wa/createQrCode

// Get QR Code
/api/wa/getQrCode

//Update QR Code
/api/wa/updateQrCode

// Delete QR Code
/api/wa/deleteQrCode

// List QR Codes
/api/wa/listQrCodes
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
| action             | String   | Yes          | mt                               | WhatsApp business operation, fixed value "mt"                                                                                               |
| sign               | String   | Yes          | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)                   |

## Create QR code

Use this endpoint to create a new WhatsApp QR code that the user can scan to send a canned message.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/createQrCode`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value | Description                                                                                               |
| ----------------- | ------ | -------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | xxx           | Apply appkey                                                                                              |
| messaging_product | String | Yes      | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String | Yes      | xxx           | The WhatsApp number of the merchant, which needs to include the country code.                             |
| prefilled_message | String | Yes      | Cyber Monday  | Prefilled message content after the user scans the QR code                                                |
| generate_qr_image | String | No       | SVG           | Preferred image format: `SVG` or `PNG`                                                                    |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "prefilled_message": "Cyber Monday",
  "generate_qr_image": "SVG"
}
```

### Response results

| Parameters     | Description                  |
| -------------- | ---------------------------- |
| `code`         | Status code, 0 means success |
| `message`      | response message             |
| `data`_object_ | Return data                  |

#### data object

| `code`              | The unique identifier of the QR code                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------- |
| `prefilled_message` | Prefilled message content                                                                          |
| `deep_link_url`     | The deep link corresponding to the QR code. Users can open the conversation through this link      |
| `qr_image_url`      | QR code image address [Be careful to save, this value will not be returned in the query interface] |

### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "prefilled_message": "Cyber Monday",
    "code": "XWSX6W323G5HJ1",
    "deep_link_url": "https://wa.me/message/XWSX6W323G5HJ1",
    "qr_image_url": "https://scontent-hkg4-1.xx.fbcdn.net/m1/v/t6/An_itZzcZpwq7DikZr4GKSObhCgJt1SymdZSti1STsAzKTkfxXjlE 9pAMzOhexcnQqR-eJoB5B2JHOMQa2-eSHKsmIFev_Qw-9z0CZJ-sMA2oBqQnThAmRTr1E7i_Y-cmh7IthT3Ez9D?edm=ADZZtP0E AAAA&_nc_gid=c9-Wvukne06Ui-BIJbp0EA&_nc_oc=AdkmH_3P7Q3VMw0ylWkx1GuMoWmDNaxp1q1HtxUcXELmCokjqh-bsEPXm 086bdFgZwc&ccb=10-5&oh=00_Afs66uP2TqtYWdSHbL7QyXz1OT4thCAOjyFHCCUDgmbCtw&oe=69CA0455&_nc_sid=5a413f"
  },
  "message": "success"
}
```

###Exception response example

```json
{
  "code": 0,
  "data": {
    "error": {
      "code": 100.0,
      "message": "(#100) The parameter prefilled_message is required.",
      "type": "OAuthException",
      "fbtrace_id": "A4zvp8rZeQFGiXlLwTPttn_"
    }
  },
  "message": "success"
}
```

## Update QR code

Use this endpoint to update the preset message content of an existing QR code.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/updateQrCode`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value     | Description                                                                                               |
| ----------------- | ------ | -------- | ----------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | xxx               | Apply appkey                                                                                              |
| messaging_product | String | Yes      | whatsapp          | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String | Yes      | xxx               | The WhatsApp number of the merchant, which needs to include the country code.                             |
| code              | String | Yes      | HUBPIKSFQEXLJ1MMM | The unique identifier of the QR code to be updated                                                        |
| prefilled_message | String | Yes      | Cyber Tuesday     | Updated prefilled message content                                                                         |
| generate_qr_image | String | No       | SVG               | Preferred image format: `SVG` or `PNG`                                                                    |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "code": "XWSX6W323G5HJ1",
  "prefilled_message": "Cyber Tuesday",
  "generate_qr_image": "SVG"
}
```

### Response results

| Parameters     | Description                  |
| -------------- | ---------------------------- |
| `code`         | Status code, 0 means success |
| `message`      | response message             |
| `data`_object_ | Return data                  |

#### data object

| `code`              | The unique identifier of the QR code                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------- |
| `prefilled_message` | Updated prefilled message content                                                                  |
| `deep_link_url`     | The deep link corresponding to the QR code                                                         |
| `qr_image_url`      | QR code image address [Be careful to save, this value will not be returned in the query interface] |

### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "prefilled_message": "Cyber Tuesday",
    "code": "XWSX6W323G5HJ1",
    "deep_link_url": "https://wa.me/message/XWSX6W323G5HJ1",
    "qr_image_url": "https://scontent-hkg4-1.xx.fbcdn.net/m1/v/t6/An_itZzcZpwq7DikZr4GKSObhCgJt1SymdZSti1STsAzKTkfxXjlE 9pAMzOhexcnQqR-eJoB5B2JHOMQa2-eSHKsmIFev_Qw-9z0CZJ-sMA2oBqQnThAmRTr1E7i_Y-cmh7IthT3Ez9D?edm=ADZZtP0E AAAA&_nc_gid=DL4P4JEUtW-FQwl9cF0LBQ&_nc_oc=AdkmH_3P7Q3VMw0ylWkx1GuMoWmDNaxp1q1HtxUcXELmCokjqh-bsEPXm 086bdFgZwc&ccb=10-5&oh=00_Afs3l_W2F0c-SRph9XezDylC1bpRORrsFQ1nXLYrZxqJ-w&oe=69CA0455&_nc_sid=5a413f"
  },
  "message": "success"
}
```

## Delete QR code

Use this endpoint to delete the specified QR code. The QR code will no longer be usable after deletion.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/deleteQrCode`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value     | Description                                                                                               |
| ----------------- | ------ | -------- | ----------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | xxx               | Apply appkey                                                                                              |
| messaging_product | String | Yes      | whatsapp          | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String | Yes      | xxx               | The WhatsApp number of the merchant, which needs to include the country code.                             |
| code              | String | Yes      | HUBPIKSFQEXLJ1MMM | The unique identifier of the QR code to be deleted                                                        |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "code": "HUBPIKSFQEXLJ1MMM"
}
```

### Response results

| Parameters     | Description                                      |
| -------------- | ------------------------------------------------ |
| `code`         | Status code, 0 means success                     |
| `message`      | response message                                 |
| `data`_object_ | Return data                                      |
| `success`      | Boolean value, true means deletion is successful |

### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "success": true
  },
  "message": "success"
}
```

###Exception response example [QR code does not exist]

```json
{
  "code": 9001,
  "data": null,
  "message": "System business error"
}
```

## Get a single QR code

Use this endpoint to get the details of a specified QR code.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/getQrCode`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value     | Description                                                                                               |
| ----------------- | ------ | -------- | ----------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | xxx               | Apply appkey                                                                                              |
| messaging_product | String | Yes      | whatsapp          | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String | Yes      | xxx               | Merchant’s WhatsApp number, country code required                                                         |
| code              | String | Yes      | HUBPIKSFQEXLJ1MMM | The unique identifier of the QR code to be queried                                                        |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "code": "XWSX6W323G5HJ1"
}
```

### Response results

| Parameters     | Description                  |
| -------------- | ---------------------------- |
| `code`         | Status code, 0 means success |
| `message`      | response message             |
| `data`_object_ | Return data                  |

#### data object

| `data`_array_       | QR code information array                  |
| ------------------- | ------------------------------------------ |
| `code`              | The unique identifier of the QR code       |
| `prefilled_message` | Prefilled message content                  |
| `deep_link_url`     | The deep link corresponding to the QR code |

### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "prefilled_message": "Cyber Tuesday",
        "code": "XWSX6W323G5HJ1",
        "deep_link_url": "https://wa.me/message/XWSX6W323G5HJ1"
      }
    ]
  },
  "message": "success"
}
```

### Exception response example [QR code does not exist]

```json
{
  "code": 0,
  "data": {
    "data": []
  },
  "message": "success"
}
```

## Get the QR code list

Use this endpoint to obtain a list of all QR codes under the merchant number, and supports paged query.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/listQrCodes`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type    | Required | Example value | Description                                                                                                 |
| ----------------- | ------- | -------- | ------------- | ----------------------------------------------------------------------------------------------------------- |
| appkey            | String  | Yes      | xxx           | Apply appkey                                                                                                |
| messaging_product | String  | Yes      | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"   |
| business_phone    | String  | Yes      | xxx           | The WhatsApp number of the merchant, which needs to include the country code.                               |
| limit             | Integer | No       | 3             | The upper limit of the number of QR codes returned per page                                                 |
| after             | String  | No       |               | Cursor, used to obtain the next page of data, obtained from paging.cursors.after of the previous response   |
| before            | String  | No       |               | Cursor, used to obtain the previous page data, obtained from paging.cursors.before of the previous response |

### Request example 1 (paged query)

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "limit": 3
}
```

### Response results

| Parameters          | Description                                              |
| ------------------- | -------------------------------------------------------- |
| `code`              | Status code, 0 means success                             |
| `message`           | response message                                         |
| `data`_object_      | Return data                                              |
| `data`_array_       | QR code information array                                |
| `code`              | The unique identifier of the QR code                     |
| `prefilled_message` | Prefilled message content                                |
| `deep_link_url`     | The deep link corresponding to the QR code               |
| `paging`_object_    | Paging information (only returned if there is more data) |
| `next`              | The full URL of the next page                            |
| `cursors.after`     | Next page cursor                                         |
| `cursors.before`    | Previous page cursor                                     |

#### data object

| `data`_array_    | QR code information array                                |
| ---------------- | -------------------------------------------------------- |
| `paging`_object_ | Paging information (only returned if there is more data) |

#### data array

| `code`              | The unique identifier of the QR code       |
| ------------------- | ------------------------------------------ |
| `prefilled_message` | Prefilled message content                  |
| `deep_link_url`     | The deep link corresponding to the QR code |

#### paging object

| `next`           | The full URL of the next page |
| ---------------- | ----------------------------- |
| `cursors.after`  | Next page cursor              |
| `cursors.before` | Previous page cursor          |

### Response example 1 (paginated query)

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "prefilled_message": "Cyber Monday",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      },
      {
        "prefilled_message": "Hi, Yunying",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      },
      {
        "prefilled_message": "My teammate is waiting for me",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      }
    ],
    "paging": {
      "next": "https://graph.facebook.com/v20.0/124871750714609/message_qrdls?limit=3&after=MTcwNTQ2MDQ5OCxRWlZAHTUJGREVTVTJLMQZDZD",
      "cursors": {
        "after": "MTcwNTQ2MDQ5OCxRWlZAHTUJGREVTVTJLMQZDZD"
      }
    }
  },
  "message": "success"
}
```

### Request example 2 (query all)

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

### Response example 2 (query all)

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "prefilled_message": "Cyber Monday",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      },
      {
        "prefilled_message": "Hi, Yunying",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      },
      {
        "prefilled_message": "My teammate is waiting for me",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      },
      {
        "prefilled_message": "Hi, I want to order.",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      },
      {
        "prefilled_message": "Hi Luckin coffee",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      },
      {
        "prefilled_message": "Hi, I want to order",
        "code": "xxx",
        "deep_link_url": "https://wa.me/message/xxx"
      }
    ]
  },
  "message": "success"
}
```
