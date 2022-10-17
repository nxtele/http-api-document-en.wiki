# Getting media files
Get files already uploaded

- URL：`https://api2.nxcloud.com/api/wa/getMedia`
- Method：`POST`
- Content-Type：`applicatin/json`
- Basic Auth：`Yes`

## API Auth
please refer to：[API signatures](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## Request Parameters
### header

| **name** | **type** | **required** | **example**               | **memo**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | Yes           | fme2na3kdi3ki                    | Nxcloud WA app id                                                |
| ts           | String       | Yes           | 1655710885431                    | Current Timestamp, must within 60 seconds of standard time |
| bizType      | String       | Yes           | 2                                | Please set to `2`                      |
| action       | String       | Yes           | getMedia                               | Please set to `getMedia`                     |
| sign         | String       | Yes           | 6e9506557d1f289501d333ee2c365826 | [API signatures](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics) |

### body

name | type | required | example | memo
-- | -- | -- | -- | --
business_phone | String | Yes | 86158xxxx1795 | Merchant mobile phone number with country code. Such as 86158xxxx1795
messaging_product | String | Yes | whatsapp | The channel for sending messages, when applied to the sending of WhatsApp messages, the value must be "whatsapp"
Media-ID | String | Yes | fd81acff-eea8-4d9d-acc9-6c62904d6615 | Media file ID

## Request example
body（application/json） parameters：
```json
{
    "business_phone": "86158xxxx1795",
    "Media-ID": "fd81acff-eea8-4d9d-acc9-6c62904d6615",
    "messaging_product": "whatsapp"
}
```

## response parameter

parameter | type | illustrate
-- | -- | --
code | Integer | result code
data | JsonObject | result encoding
message | String | Description of request result

- data object parameter：

parameter  | type  | illustrate
-- | -- | --
mime_type | String | file type
file_name | String | file name
url | String | File download address


## Response example
### Successful example
```json
{
    "code": 0,
    "data": {
        "mime_type": "image/webp",
        "file_name": "c5e744fab2a3b69941ed3c64",
        "url": "https://goss.oss-cn-hongkong.aliyuncs.com/1b0a4c77-c5e7-44fa-b2a3-b69941ed3c64?Expires=1663747602&OSSAccessKeyId=LTAI5tBrjWM5EyDe6MA5uc7z&Signature=EW1KaByzd3rybo2swNSEKkpF5Lk%3D"
    },
    "message": "Success"
}
```

### Example of failure
```json
{
    "code": -1,
    "message": "Failed",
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

