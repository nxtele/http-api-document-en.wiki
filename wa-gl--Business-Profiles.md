#Business Home Page

The **Business Homepage** for your business phone number will provide more information about your business, such as your business's business address, website, description, and more.
Query and update of number display name

## Function

This API contains 4 interfaces:

```
// Get the home page through API
/api/wa/getBusinessProfile

//Update homepage via API
/api/wa/updateBusinessProfile

// Get display name through API
/api/wa/getDisplayName

//Update display name via API
/api/wa/updateDisplayName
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

### Get the homepage via API

Request specific business homepage fields

### Interface

- URL: `https://api2.nxcloud.com/api/wa/getBusinessProfile`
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
  "business_phone": "852xxx"
}
```

### Response results

| Parameters          | Description              |
| ------------------- | ------------------------ |
| about               | About information        |
| address             | address information      |
| description         | Introduction information |
| email               | email                    |
| profile_picture_url | Home page picture        |
| vertical            | business type            |
| websites            | website information      |

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "about": "Hey there! I am using WhatsApp.",
        "address": "xxx",
        "description": "xxx",
        "email": "xxx",
        "profile_picture_url": "https://pps.whatsapp.net/xxx",
        "websites": ["https://www.xxx.com/"],
        "vertical": "PROF_SERVICES",
        "messaging_product": "whatsapp"
      }
    ]
  },
  "message": "Request successful"
}
```

### Update home page via API

Update specific business home page fields.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/updateBusinessProfile`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name         | Type               | Required      | Example value | Description                                                                                                                                                                  |
| ---------------------- | ------------------ | ------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appkey                 | String             | Yes           | pem28kje      | Apply appkey                                                                                                                                                                 |
| messaging_product      | String             | Yes           | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp"                                                                    |
| business_phone         | String             | Yes           | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795                                                                               |
| about                  | String             | Required/None |               | about information                                                                                                                                                            |
| address                | String             | Required/None |               | Address information                                                                                                                                                          |
| description            | String             | Required/None |               | Description information                                                                                                                                                      |
| email                  | String             | Required/None |               | email information                                                                                                                                                            |
| profile_picture_handle |                    | Required/None | 4:udid000xxx  | Home page picture information [Upload file template example to get header_handle value](https://github.com/nxtele/http-api-document-en/wiki/WhatsApp-API-uploadTemplateFile) |
| vertical               | String             | Required/None |               | Business type                                                                                                                                                                |
| websites               | _array of strings_ | required/none |               | URL information                                                                                                                                                              |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "address": "xxx"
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
    "success": true
  },
  "message": "Request successful"
}
```

### Get display name via API

Get the display name and display name status of the number

### Interface

- URL: `https://api2.nxcloud.com/api/wa/getDisplayName`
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
  "business_phone": "852xxx"
}
```

### Response results

| Parameters | Type        | Description      |
| ---------- | ----------- | ---------------- |
| code       | Integer     |                  |
| message    | String      |                  |
| `data`     | data Object | return structure |

#### data Object

| Parameters       | Type   | Description                                                                                                                                                                                         |
| ---------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name_status      | String | Approval status of display name                                                                                                                                                                     |
| verified_name    | String | The display name of the number. The value does not indicate whether the display name has been approved. It represents the display name string that needs to be verified when the conditions are met |
| new_name_status  | String | Approval status of the new display name                                                                                                                                                             |
| new_display_name | String | New display name                                                                                                                                                                                    |

- Once the updated display name is approved, the verified_name and name_status fields for the business phone number will be updated,
- to reflect the new display name and name status and will trigger the phone_number_name_update webhook.
- You must then re-register the phone number. Re-registration before approval is invalid.

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "name_status": "APPROVED",
    "verified_name": "NXCLOUD",
    "new_name_status": "PENDING_REVIEW",
    "id": "661162737077678",
    "new_display_name": "NXAI WEB"
  },
  "message": "success"
}
```

### Update display name via API

- You can change your display name 10 times every 30 days. Once your display name change is approved, you have 14 days to re-register the phone number.
- If the 14-day period expires without re-registration, your display name must be submitted for review again.

### Interface

- URL: `https://api2.nxcloud.com/api/wa/updateDisplayName`
- Method: `POST`
- Content-Type: `application/json`
- Authentication required: `Yes`

### body parameters:

| Parameter name    | Type   | Required | Example value | Description                                                                                               |
| ----------------- | ------ | -------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| appkey            | String | Yes      | pem28kje      | Apply appkey                                                                                              |
| messaging_product | String | Yes      | whatsapp      | The channel for sending messages. When applied to sending WhatsApp messages, the value must be "whatsapp" |
| business_phone    | String | Yes      | 86133xxx      | The merchant’s WhatsApp number, which needs to include the country code. Such as 86158xxxx1795            |
| new_display_name  | String | Yes      | NX            | New display name                                                                                          |

### Request example

```json
{
  "appkey": "xxx",
  "messaging_product": "whatsapp",
  "business_phone": "xxx",
  "new_display_name": "NXAI WEB"
}
```

### Response results

| Parameters | Type        | Description      |
| ---------- | ----------- | ---------------- |
| code       | Integer     |                  |
| message    | String      |                  |
| `data`     | data Object | return structure |

#### data Object

| Parameters | Type    | Description                                  |
| ---------- | ------- | -------------------------------------------- |
| success    | Boolean | true=request successful false=request failed |

- If the request is successful, the display name will enter the display name verification stage.
- To view verification status, request the new_display_name and new_name_status fields for your business phone number
- Once the updated display name is approved, the verified_name and name_status fields for the business phone number will be updated,
- to reflect the new display name and name status and will trigger the phone_number_name_update webhook.
- You must then re-register the phone number. Re-registration before approval is invalid.

#### Response example SUCCESS

```json
{
  "code": 0,
  "data": {
    "success": true
  },
  "message": "success"
}
```

### vertical supported values

```
ALCOHOL = Alcoholic Beverages
APPAREL = Clothing and Apparel
AUTO = Automotive
BEAUTY = Beauty, Spa and Salon
EDU = Education
ENTERTAIN = Entertainment
EVENT_PLAN = Event Planning and Service
FINANCE = Finance and Banking
GOVT = Public Service
GROCERY = Food and Grocery
HEALTH = Medical and Health
HOTEL = Hotel and Lodging
NONPROFIT = Non-profit
ONLINE_GAMBLING = Online Gambling & Gaming
OTC_DRUGS = Over-the-Counter Drugs
OTHER = Other
PHYSICAL_GAMBLING = Non-Online Gambling & Gaming (E.g. Brick and mortar)
PROF_SERVICES = Professional Services
RESTAURANT = Restaurant
RETAIL = Shopping and Retail
TRAVEL = Travel and Transportation
```
