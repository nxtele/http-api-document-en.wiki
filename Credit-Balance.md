
    
**Brief：** 

- Get your balance.

**Request URL：** 
- ` https://api2.nxcloud.com/api/common/getBalance `
  
**Http Method：**
- POST using http form, not json body

**Parameters：** 

|Name|Optional|Type|Memo|
|:----    |:---|:----- |-----   |
|appkey   |Not|string | sms appkey  |
|secretkey   |Not|string | sms secretkey  |


 **Example**

``` 
{"code": "0","balance": "3788.32", "credit_balance":"500"}
```

 **Explain** 

|Name|Type|Memo|
|:-----  |:-----|-----|
|code |string   |result code |
|balance |string   |balance |
|credit_balance |string   |credit |


 **Memo** 

- Error code

|code|Memo|
|:----- |-----|
|0 |Success  | 
