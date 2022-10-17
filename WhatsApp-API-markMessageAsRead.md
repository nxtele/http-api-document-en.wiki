# Mark inbound message as read
Mark inbound messages from WhatsApp merchant numbers as read via API
- URL：`https://api2.nxcloud.com/api/wa/markMessageAsRead`
- Method：`POST`
- Content-Type：`applicatin/json`
- Authentication required：`yes`

## Authentication mechanism
For authentication rules, please refer to the address:[API接口调用约定](https://github.com/nxtele/http-api-document-en/wiki/API-auth-basics)

## request parameters
### header parameter：

| **parameter name** | **type** | **required** | **example value**               | **illustrate**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | Yes           | fme2na3kdi3ki                    | User ID                                                 |
| ts           | String       | Yes           | 1655710885431                    | The timestamp of the current request (unit is milliseconds), the Niuxin server allows the client to request a maximum time error of 60 seconds |
| bizType      | String       | Yes           | 2                                | WhatsApp business type, fixed value "2"                     |
| action       | String       | Yes           | read                               | WhatsApp business operation, take the fixed value "read"                   |
| sign         | String       | Yes           | 6e9506557d1f289501d333ee2c365826 | API input parameter signature，[signature algorithm](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
business_phone | String | 是 | 86158xxxx1795 | 商户手机号码，需要带国码。如86158xxxx1795
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
message_id | String | 是 | gBGHhhdgYFCBnwIJRtOSxJNsbq7p | 入站消息ID
status | String | 是 | read | 固定值为read

## 请求示例
body（application/json） 参数：
```json
{
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "message_id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
    "status": "read"
}
```

## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | JsonObject | 请求结果
message | String | 请求结果说明

- data object参数：null

## 响应示例
### 成功示例
```json
{
    "code": 0,
    "data": null,
    "message": "请求成功"
}
```

### 失败示例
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

