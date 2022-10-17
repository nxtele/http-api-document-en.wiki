# Mark inbound message as read
Mark inbound messages from WhatsApp merchant numbers as read via API
- URL：`https://api2.nxcloud.com/api/wa/markMessageAsRead`
- Method：`POST`
- Content-Type：`applicatin/json`
- Authentication required：`yes`

## Authentication mechanism
For authentication rules, please refer to the address:[API interface calling convention](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## request parameters
### header parameter：

| **parameter name** | **type** | **required** | **example value**               | **illustrate**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | Yes           | fme2na3kdi3ki                    | User ID                                                 |
| ts           | String       | Yes           | 1655710885431                    | The timestamp of the current request (unit is milliseconds), the Niuxin server allows the client to request a maximum time error of 60 seconds |
| bizType      | String       | Yes           | 2                                | WhatsApp business type, fixed value "2"                     |
| action       | String       | Yes           | read                               | WhatsApp business operation, take the fixed value "read"                   |
| sign         | String       | Yes           | 6e9506557d1f289501d333ee2c365826 | API input parameter signature，[signature algorithm](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

### body parameter：

parameter name | type | required | example value | illustrate
-- | -- | -- | -- | --
business_phone | String | Yes | 86158xxxx1795 | Merchant mobile phone number with country code. Such as 86158xxxx1795
messaging_product | String | Yes | whatsapp | The channel for sending messages, when applied to the sending of WhatsApp messages, the value must be "whatsapp"
message_id | String | Yes | gBGHhhdgYFCBnwIJRtOSxJNsbq7p | Inbound message ID
status | String | Yes | read | The fixed value is read

## Request example
body（application/json） parameters：
```json
{
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "message_id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
    "status": "read"
}
```

## response parameter

parameter name | type | illustrate
-- | -- | --
code | Integer | result encoding
data | JsonObject | request result
message | String | Description of request result

- data object parameter：null

## Response example
### Successful example
```json
{
    "code": 0,
    "data": null,
    "message": "请求成功"
}
```

### Example of failure
```json
{
    "code": -1,
    "message": "请求失败",
    "data": null
}
```

## Response code description

code | message | Solution
-- | -- | --
0 | request succeeded | 
-1 | Request failed | Please contact a technician to troubleshoot the problem
1000~100X | Authentication problem | For details, see the API Authentication section
9000 | 	parameter exception | Missing parameters, please check the required parameters
9001 |  System business error | Please contact a technician to troubleshoot the problem
9002 |  Merchant phone number is wrong | Please confirm if the merchant number is a whatsapp number
9006 | The whatsapp number is not bound to the app | Please contact the sales staff to handle the application and mobile phone number binding operation

