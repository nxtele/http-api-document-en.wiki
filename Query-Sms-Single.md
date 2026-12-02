# SMS record single query

**Brief：**

- Query single SMS via `messageid`

**Request：**

- URL：`http://api2.nxcloud.com/api/sms/get`
- Method：`POST`
- Content-Type：`application/x-www-form-urlencoded`

**Http Method：**

- POST using http form, please do not using json!!

**Parmaeters：**

| Name      | Required | Type   | Memo               |
| :-------- | :------- | :----- | ------------------ |
| appkey    | Y        | string | SMS app appkey     |
| secretkey | Y        | string | SMS app secretkey  |
| date      | Y        | string | Date in `yyyyMMdd` |
| messageid | Y        | string | `messageid`        |

**Request Example:**

```shell
curl --location --request POST 'http://api2.nxcloud.com/api/sms/ge' \
--data-urlencode 'appkey=asdf' \
--data-urlencode 'secretkey=xxx' \
--data-urlencode 'date=20230202' \
--data-urlencode 'messageid=qwer1234567890'
```

The Chinese source's request example uses `/ge`, while its documented endpoint above is `/get`.

**Response Example**

```
{
    "code": "0",
    "row": {
        "billing_size": 1,
        "date": "2021-06-28 09:00:00",
        "senderid": "666",
        "phone": "6288888888888",
        "dr_time": "2021-06-28 09:00:00",
        "billing_price": 0.0,
        "msgid": "xxxxxxxxxxxxxxxxxxxxxxxx",
        "billing_status": "UnBilled",
        "body": "hello, your code is 888888",
        "dr_status": "Success",
        "dr": "DELIVRD",
        "network": "PT TELEKOMUNIKASI SELULAR"
    }
}
```

**Reponse parameters**

| Name           | Type   | Memo                               |
| :------------- | :----- | ---------------------------------- |
| code           | string | reponse code                       |
| senderid       | string | senderid / sender / source address |
| body           | string | content                            |
| phone          | string | destionation phone number          |
| msgid          | string | message id                         |
| dr_status      | string | dr (Success,Fail)                  |
| billing_size   | number | billing isze                       |
| billing_price  | number | billing price for single size      |
| date           | string | sending date                       |
| dr_time        | string | dr time                            |
| billing_status | string | billing status (Billed, UnBilled)  |
| network        | string | operator info                      |
| dr             | string | dr text                            |

**Memo**

- Error code

| code | description                                               |
| :--- | --------------------------------------------------------- |
| 0    | success                                                   |
| 1    | params invalid                                            |
| 2    | keys invalid                                              |
| 3    | Only records from the most recent 31 days can be queried. |
