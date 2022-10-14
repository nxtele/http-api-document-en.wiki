    
**简要描述：** 

- 通过DID号码进行短信下行

**请求URL：** 
- ` http://did.nxcloud.com/didsms/mtsend `
  
**请求方式：**
- POST ，以HTTP FORM 表单格式提交
- Content-Type：application/x-www-form-urlencoded
- 客户的短信上行推送地址同时会作为本接口的回执推送地址


**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|userName   |是|string |客户登录用户名  |
|passWord   |是|string |客户登录密码  |
|sender   |是|string |DID号码(国码+手机号，比如：8615088888888)  |
|phone   |是|string |短信被叫号码(国码+手机号，比如：8615088888888)目前仅支持单个手机号码下行  |
|content   |是|string |发送的短信内容  |


 **返回示例**

``` 
{"result":"请求成功","messageid":"20d6c660bd664c65bef20026564b0b79","code":"0"}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----|
|result |string   |请求结果说明 |
|messageid |string   |系统返回的短信ID |
|code |string   |结果编码 |

 **备注** 

-HTTP 错误代码

|code|说明|
|:----- |-----|
|0 |请求成功  | 
|1 |用户名或者密码不可用   |
|2 |参数错误或为空   |
|3 |余额不足   |
|4 |内容为空或包含非法关键词   |
|5 |内容过长   |
|6 |号码有误   |
|7 |DID号码不属于您的账号   |
|18 |DID号码为不为可用状态   |
|88 |请求失败   |
|99 |系统错误   |


