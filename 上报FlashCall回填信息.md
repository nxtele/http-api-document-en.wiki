**简要描述：**
- 上报 flash call 回填信息
- 强烈建议向牛信云，上报您的客户已经输入验证码、验证成功的事件。这可以提升我们的服务质量，帮助我们更好的监控服务异常。

**请求URL：**
- `http://api2.nxcloud.com/opt/call/convertion`

**请求方式：**
- GET
```
GET http://api2.nxcloud.com/otp/call/convertion?requestId=xxxxx&action=1
```
**请求参数：**

  |参数名|类型|说明|
  |:-----  |:-----|-----|
  |requestId |string   |发送flash call验证请求接口返回的 requestId |
  |action |int   |0 未回填； 1 已回填 |

**返回参数说明**  

`ok`，类型为 string