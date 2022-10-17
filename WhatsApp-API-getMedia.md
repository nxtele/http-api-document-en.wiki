# Getting media files
Get files already uploaded

- URL：`https://api2.nxcloud.com/api/wa/getMedia`
- Method：`POST`
- Content-Type：`applicatin/json`
- Basic Auth：`Yes`

## API Auth
please refer to：[API signatures](https://github.com/nxtele/http-api-document/wiki/API-auth-basics)

## Request Parameters
### header

| **name** | **type** | **required** | **example**               | **memo**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | Y           | fme2na3kdi3ki                    | Nxcloud WA app id                                                |
| ts           | String       | Y           | 1655710885431                    | Current Timestamp, must within 60 seconds of standard time |
| bizType      | String       | Y           | 2                                | Please set to `2`                      |
| action       | String       | Y           | getMedia                               | Please set to `getMedia`                     |
| sign         | String       | Y           | 6e9506557d1f289501d333ee2c365826 | [API signatures](https://github.com/nxtele/http-api-document/wiki/API-auth-basics) |

### body

name | type | required | example | memo
-- | -- | -- | -- | --
business_phone | String | Y | 86158xxxx1795 | 商户手机号码，需要带国码。如86158xxxx1795
messaging_product | String | Y | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
Media-ID | String | Y | fd81acff-eea8-4d9d-acc9-6c62904d6615 | 媒体文件ID

## 请求示例
body（application/json） 参数：
```json
{
    "business_phone": "86158xxxx1795",
    "Media-ID": "fd81acff-eea8-4d9d-acc9-6c62904d6615",
    "messaging_product": "whatsapp"
}
```

## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | JsonObject | 请求结果
message | String | 请求结果说明

- data object参数：

参数名 | 类型 | 说明
-- | -- | --
mime_type | String | 文件类型
file_name | String | 文件名称
url | String | 文件下载地址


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
    "message": "success"
}
```

### Example of failure
```json
{
    "code": -1,
    "message": "failure",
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

