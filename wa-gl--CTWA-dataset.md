#CTWA dataset management

With datasets, you can:

- **View customer updates based on business needs, ignoring sources. **You can use a single dataset number to represent your website, app, offline, and messaging event data instead of having a separate number for each integration. This way you can monitor events and manage settings all in one place.
- **Reduce the need to build and maintain multiple API integration tools. ** Historically, the Conversions API has been used to directly connect your website data to Meta, while the separate App Events API, Offline Conversions API, and Message Events API have been used to directly connect your mobile app, offline, and messaging data. Now, if you create a dataset and bind it to your app, you can use the Conversion API to directly connect your website, mobile app, offline, and messaging data. This way, you only have to manage one API integration tool that integrates with Meta.

## Function

This API contains 3 interfaces:

```
//Create data set
/api/wa/createDataset

// Get the data set
/api/wa/getDataset

//Report data set events
/api/wa/eventsByPhone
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

## Create dataset

Use this endpoint to create a dataset of numbers, if the WhatsApp Business business account already has a `dataset_id` associated with it, it will return that number.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/createDataset`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value | Description                                                                                    |
| ----------------- | ------ | -------- | ------------- | ---------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | pem28kje      | Apply appkey                                                                                   |
| messaging_product | String | Yes      | whatsapp      | Value must be "whatsapp"                                                                       |
| business_phone    | String | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795 |
| dataset_name      | String | No       |               | The name of the dataset                                                                        |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "852xxx",
  "dataset_name": "capi_dataset"
}
```

### Response results

| Parameters | Description           |
| ---------- | --------------------- |
| `id`       | dataset_id dataset id |

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "id": "263073281065xxx"
  },
  "message": "Request successful"
}
```

#### Response example FAIL

```json
{
  "code": 9002,
  "data": null,
  "message": "Phone number error"
}
```

## Get the data set

Use this endpoint to get the dataset.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/getDataset`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value | Description                                                                                               |
| ----------------- | ------ | -------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | pem28kje      | Apply appkey                                                                                              |
| messaging_product | String | Yes      | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795            |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx"
}
```

### Response results

| Parameters | Type          | Description                    |
| ---------- | ------------- | ------------------------------ |
| `data`     | Array[Object] | Contains: data set information |

#### data Array[Object]

| Parameters | Type   | Description   |
| ---------- | ------ | ------------- |
| id         | String | Data set id   |
| name       | String | Data set name |

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "name": "capi_dataset",
        "id": "263073281065xxx"
      }
    ]
  },
  "message": "Request successful"
}
```

#### Response example SUCCESS [Dataset not created]

```json
{
  "code": 0,
  "data": {
    "data": []
  },
  "message": "Request successful"
}
```

#### Response example FAIL

```json
{
  "code": 9002,
  "data": null,
  "message": "Phone number error"
}
```

## Report data set events

Use this endpoint to report dataset events.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/eventsByPhone`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type          | Required | Example value | Description                                                                                               |
| ----------------- | ------------- | -------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String        | Yes      | pem28kje      | Apply appkey                                                                                              |
| messaging_product | String        | Yes      | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String        | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795            |
| data              | Array[Object] | Yes      |               | Custom event content                                                                                      |

#### data Array[Object]

| Parameter name    | Type          | Required | Example value      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------- | ------------- | -------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| event_name        | String        | Yes      | Purchase           | The name of a standard or custom event. Example valuesViewContent, Search, AddToCart, AddToWishlist, InitiateCheckout, AddPaymentInfo, Purchase, Lead, Other                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| event_time        | String        | Yes      | 1764125989         | A Unix timestamp in seconds that represents the actual time the event occurred, you must send the date in Greenwich Mean Time (GMT) time zone format.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| action_source     | String        | Yes      | business_messaging | This field allows you to specify where the conversion occurs. Knowing where the event occurred can help ensure your ads are delivered to the right audience. The values ​​you can send in the `action_source` field are: `email` — Conversions occur via email. `website` — The conversion is done on the website. `app` — The conversion is done on the mobile app. `phone_call` — Conversion is done via phone call. `chat` — Conversion is done via messaging app, SMS or online messaging. `physical_store` — Conversion is done face-to-face in a physical store. `system_generated` — Conversions occur automatically, such as when a subscription renewal is set to be paid automatically every month. `business_messaging` — Conversions are generated through direct ads on Messenger, Instagram or WhatsApp. `other` — Conversion is done by other means not listed in this article. |
| messaging_channel | Array[Object] | Yes      | whatsapp           | Fixed value whatsapp                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| user_data         | Object        | Yes      |                    | A mapping containing customer information data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| custom_data       | Object        | No       |                    | A mapping containing other enterprise data for the event.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

#### user_data Object

| Parameter name               | Type   | Required | Example value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ---------------------------- | ------ | -------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| whatsapp_business_account_id | String | Yes      |               | wabaId                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ctwa_clid                    | String | Yes      |               | Meta Number generated for WhatsApp direct ads. Click to WhatsApp ad click ID. The WhatsApp direct ad click ID (ctwa_clid) is a personal identifier that is unique for each click. This identification will be provided to the merchant when a user enters a conversation initiated from a direct-to-WhatsApp ad. This identifier needs to be sent back to Meta via the report event API call. The ctwa_clid field can be obtained from the reference object under the message webhook. |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "data": [
    {
      "event_name": "Purchase",
      "event_time": 1764125989,
      "action_source": "business_messaging",
      "messaging_channel": "whatsapp",
      "user_data": {
        "whatsapp_business_account_id": "xxx",
        "ctwa_clid": "DDDAfeg_NKU066K1Vaq0ymlzZyQB89i1g7z5i1MxOQmLcUC1DH_aBdTDItHj_fYNC_YyKKVph_S2c6dDsEC5PpMGB9XBaJn_xhmfobFaprPcP6O3xTXn8r-hs0h09erpF3XMWY3III8-g"
      },
      "custom_data": {
        "currency": "USD",
        "value": 123
      }
    }
  ]
}
```

### Response results

| Parameters | Type    | Description      |
| ---------- | ------- | ---------------- |
| code       | Integer |                  |
| message    | String  |                  |
| `data`     | Object  | Return structure |

#### Response example SUCCESS [Event reported successfully]

```json
{
  "code": 0,
  "data": {
    "events_received": 1.0,
    "messages": [],
    "fbtrace_id": "AJoWFO4juxSZdyGt3z1SdjC"
  },
  "message": "Request successful"
}
```

#### Response example SUCCESS [It is invalid if the data set is not set to report the event]

```json
{
  "code": 0,
  "data": {},
  "message": "Request successful"
}
```

#### Response example FAIL [ctwa_clid is invalid]

```json
{
  "code": 0,
  "data": {
    "error": {
      "error_user_title": "Messaging Event Invalid Ctwa Clid",
      "code": 100.0,
      "error_subcode": 2804087.0,
      "message": "Invalid parameter",
      "type": "OAuthException",
      "is_transient": false,
      "fbtrace_id": "ALcL1CqdOavWvME2aZqT7qo",
      "error_user_msg": "The ctwa_clid parameter is invalid, please provide a valid value for the ctwa_clid parameter in user data."
    }
  },
  "message": "Request successful"
}
```

#### Response example FAIL [whatsapp_business_account_id is invalid]

```json
{
  "code": 0,
  "data": {
    "error": {
      "error_user_title": "Invalid WhatsApp Business Account ID",
      "code": 100.0,
      "error_subcode": 2804115.0,
      "message": "Invalid parameter",
      "type": "OAuthException",
      "is_transient": false,
      "fbtrace_id": "AN5FCwDtHuWzo06WCXXYnrG",
      "error_user_msg": "The whatsapp_business_account_id parameter provided for your Purchase events with business_messaging action source from whatsapp channel is invalid. Provide a valid value for the whatsapp_business_account_id parameter in user data."
    }
  },
  "message": "Request successful"
}
```

#### Response example FAIL [whatsapp_business_account_id and ctwa do not match]

```json
{
  "code": 0,
  "data": {
    "error": {
      "error_user_title": "Messaging Event Mismatching WhatsApp Business Account ID And Ctwa Clid",
      "code": 100.0,
      "error_subcode": 2804117.0,
      "message": "Invalid parameter",
      "type": "OAuthException",
      "is_transient": false,
      "fbtrace_id": "AXtJFVozJGZ71OHxlgBvnw9",
      "error_user_msg": "For CTWA events, the 'ctwa_clid' parameter should be generated using the Page associated with the 'whatsapp_business_account_id' parameter. Provide a matching 'whatsapp_business_account_id' and 'ctwa_clid' pair in user data."
    }
  },
  "message": "Request successful"
}
```
