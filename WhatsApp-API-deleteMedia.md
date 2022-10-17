# delete media files
Delete file information that has been uploaded to WhatsApp via API
- URL：`https://api2.nxcloud.com/api/wa/deleteMedia`
- Method：`POST`
- Content-Type：`applicatin/json`
- Authentication required：`yes`

## Authentication mechanism
For authentication rules, please refer to the address：[API interface calling convention](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## request parameters
### header parameter：

| **parameter ** | **type** | **required** | **example value**               | **illustrate**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | User ID                                                 |
| ts           | String       | 是           | 1655710885431                    | The timestamp of the current request (unit is milliseconds), the Niuxin server allows the client to request a maximum time error of 60 seconds |
| bizType      | String       | 是           | 2                                | WhatsApp business type, fixed value "2"                      |
| action       | String       | 是           | deleteMedia                               | WhatsApp business operation, take the fixed value "deleteMedia"                    |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 |API input parameter signature,，[signature algorithm](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body parameter：

parameter  | type| required| example | illustrate
-- | -- | -- | -- | --
business_phone | String | Yes | 86158xxxx1795 | Merchant mobile phone number with country code. Such as 86158xxxx1795
messaging_product | String | Yes | whatsapp | 	The channel for sending messages, when applied to the sending of WhatsApp messages, the value must be "whatsapp"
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
code | Integer | result encoding
data | JsonObject | request result
message | String | Description of request result

- data object parameter：

parameter  | type | illustrate
-- | -- | --
success | boolean | success sign

## Response example
### Successful example
```json
{
    "code": 0,
    "data": {
        "success": true,
    },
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

## 响应码说明

code | message | 解决办法
-- | -- | --
0 | 请求成功 | 
-1 | 请求失败 | 请联系技术人员排除问题
1000~100X | 鉴权问题 | 详情查看API鉴权部分
9000 | 参数异常 | 参数遗漏，请检查必须的参数
9001 | 系统业务错误 | 请联系技术人员排除问题
9002 | 商户手机号错误 | 请确认商户号码是否属于whatsapp号码
9006 | 该whatsapp号码未绑定应用 | 请联系业务人员处理应用和手机号绑定操作

